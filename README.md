# graphforge-neo4j

![A Git subgraph and a schema subgraph connect across optional entity-to-table edges.](docs/assets/banner.png)

[![CI on main](https://github.com/vinothhacks/graphforge-neo4j/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/vinothhacks/graphforge-neo4j/actions/workflows/ci.yml)
[![License MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub Release v0.2.0](https://img.shields.io/badge/GitHub%20Release-v0.2.0-5369b1.svg)](https://github.com/vinothhacks/graphforge-neo4j/releases/tag/v0.2.0)

graphforge-neo4j imports Git structure and history and relational database schemas into Neo4j. The `graphforge` CLI exposes the graph through a dashboard, Cypher, and an optional MCP server.

## Problem

Code, commit history, and database metadata are usually queried separately. A question about a table’s foreign keys and the files that map to it can span all three.

## Solution

Ingest Git and database schemas into Neo4j. File nodes join code structure to commit history, and optional linking connects code entities to matching schema objects.

## Key features

- **Git structure and history.** Ingest Java, Python, TypeScript/JavaScript, and Go structure alongside commits, authors, branches, and tags.
- **Database schema.** Introspect MySQL, PostgreSQL, and SQL Server tables, columns, indexes, views, routines, and foreign keys.
- **Optional linking.** Attach mapped entities and stored SQL dependencies to the schema graph.
- **Exploration.** Traverse the graph through Cypher, a browser dashboard, or read-only MCP tools.

## Architecture

[![Git and SQL catalogs build separate Neo4j subgraphs. Optional MAPS_TO relationships connect entities to tables. Cypher, the dashboard, and MCP read the graph.](docs/assets/architecture.png)](docs/assets/architecture.svg)

The Git subgraph shares `:File` nodes between historical and structural data. Native database introspection supplies tables, columns and relationships. The linker can add cross-subgraph edges when matching entities and tables exist.

[Architecture and Mermaid diagram](docs/architecture.md)

[Graph data model](#the-graph-model) · [Design notes](docs/DESIGN.md)

## Workflow

[![Start the seeded PostgreSQL shop fixture, initialize Neo4j, ingest code and schema, optionally link matching entities, then run the foreign-key hotspot query.](docs/assets/workflow.png)](docs/assets/workflow.svg)

1. Start the local playground and run `graphforge init`.
2. Use `graphforge git` for a checkout and `graphforge db` for the seeded shop database.
3. Optionally run `graphforge link` when there are matching entities or SQL dependencies.
4. Explore inbound foreign keys in the dashboard or with the bundled Cypher.

[Worked example](docs/examples.md)

## Installation

### Published package and candidate checkout

PyPI currently publishes **v0.2.0**. It lacks `graphforge doctor` and
`graphforge mcp install`. The onboarding steps below use the **unpublished
v0.3.0 candidate**, which you can install from a checkout of this branch.

```bash
python -m pip install graphforge-neo4j==0.2.0
```

The import package and CLI are both `graphforge` (only the PyPI distribution name is `graphforge-neo4j`).

**Database drivers are extras as of 0.3.** Every driver is imported lazily behind a guard, so bundling all three only meant that someone who wanted to graph a repository still had to build `pyodbc` — which needs a system ODBC driver and is the most likely of the three to fail. Pick the engine you use, or `[all]` for the previous behaviour. If you point `graphforge db` at an engine whose driver is missing, it tells you the exact command. `[gitlab]` adds GitLab group auto-discovery, the only feature that needs an HTTP client.

From the v0.3.0 candidate checkout, activate a Python virtual environment,
then run:

```bash
python -m pip install ".[mcp]"
cp .env.example .env                          # then set your Neo4j password in .env
```

Need a graph to write into? Set `NEO4J_PASSWORD` in your local `.env`, then run `docker compose up -d` to start Neo4j 5 at `bolt://127.0.0.1:7687`.

Requires **Python 3.10+** and the `git` CLI. SQL Server additionally needs a system ODBC driver installed.

### Configuration

Everything is read from the environment (optionally seeded from a local `.env`), and CLI flags override individual values. See [`.env.example`](.env.example) for the full list. Essentials:

```bash
NEO4J_URI=bolt://127.0.0.1:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=...
NEO4J_DATABASE=neo4j          # Community Edition supports only "neo4j"
GF_BATCH_SIZE=500             # statements per write transaction
GF_INCLUDE_LINES=false        # store per-line :Line nodes (heavy; opt-in)
```

For repeatable runs, describe your sources in gitignored config files — copy the `config/*.example.json` templates. Database passwords are pulled from environment variables named by each source's `passwordEnv`, never stored in the JSON.

**No secrets in the repo:** `.gitignore` blocks `.env` and `config/*.json`, and CI scans every PR for accidental tokens. Point graphforge at a **read-only** database account.

[MCP client setup](docs/CONNECT.md)

## Usage example

The PostgreSQL shop seed has foreign keys into `orders`, `customers` and `products`. Run the FK-hotspot Cypher after ingest to see which tables draw the most inbound foreign keys.

[Seeded shop example and expected query results](docs/examples.md).

### Quickstart

From the directory containing your `.env`, check the candidate install and
preview the MCP client entry before registering it:

```bash
graphforge doctor
graphforge mcp install --client cursor --dry-run
```

`doctor` checks the install, Neo4j connection and graph, and suggests fixes.
Start Neo4j and retry if it reports that the server is unreachable. The MCP
dry run prints the target path and proposed JSON without writing the config.
Use `--client claude-code` or `--client claude-desktop` for those clients.
When ready to write the entry, rerun without `--dry-run`. For guided setup,
run `graphforge quickstart`.

The individual steps, if you'd rather drive them yourself:

```bash
graphforge init                                   # create constraints + indexes

# ---- Git ----
graphforge git /path/to/repo --name my-service    # a local checkout
graphforge git https://github.com/octocat/Hello-World.git
graphforge git -c config/repositories.json        # many repos at once
graphforge git /path/to/repo --since-commit auto  # only what's new since the last run

# ---- Databases ----
# Set connection URLs in your local environment before running these examples.
graphforge db --url "$POSTGRES_ANALYTICS_URL"
graphforge db --url "$MYSQL_SHOP_URL"

# ...or omit the database and it graphs EVERY non-system database on the server:
graphforge db --url "$POSTGRES_SERVER_URL"

# ...or use explicit flags:
graphforge db --engine mssql --host 127.0.0.1 --port 1433 --user ro --password "$MSSQL_PASSWORD" --databases Sales

# ...opt in to lightweight size profiling (COUNT(*) per table):
graphforge db --url "$POSTGRES_ANALYTICS_URL" --sample-rows 100000

# ---- Connect the two (optional) ----
graphforge link                                   # MAPS_TO, BASED_ON, USES_TABLE, CROSS_DB_REFERENCE

# ---- Inspect ----
graphforge ui                                     # web dashboard at http://localhost:8000
graphforge status                                 # per-repository ingest status
graphforge verify                                 # node counts by label
graphforge search booking --kind all              # case-insensitive code / schema search

# ---- Serve to an MCP client ----
graphforge mcp                                    # stdio MCP server
```

### Try it with no database

Every ingest command has two offline modes, so you can see exactly what would be written before touching Neo4j:

```bash
graphforge git /path/to/repo --emit repo.cypher   # write a replayable .cypher script
graphforge git /path/to/repo --dry-run            # just count the operations
```

`--emit` runs the full pipeline (clone → scan → history → generate) and serializes the result as literal Cypher you can review or replay in the Neo4j Browser / cypher-shell. Neither mode needs a running database or the Neo4j driver.

## Results

The PostgreSQL seed has five tables and inbound foreign keys on `orders`, `customers`, and `products`. The FK-hotspot query ranks `orders` first in that seed. These are fixture-specific counts. [Seed schema](examples/seed/01-shop-schema.sql) · [FK-hotspot query](examples/queries/fk-hotspots.cypher)

[![Dashboard showing an ingested graph and relationships for the selected node](docs/img/dashboard.png)](docs/img/dashboard.png)

[Empty dashboard](docs/img/dashboard-empty.png) · [Showcase video](docs/showcase/graphforge-showcase.mp4) · [Dashboard verification](docs/DASHBOARD_E2E.md)

## Limitations

Graph ingestion indexes structure and schema. Optional sampling adds approximate counts and cardinalities. Run queries against the live database when you need row data. PyPI and GitHub Release are at `0.2.0`. The `0.3.0` candidate must be installed from source for its newer onboarding commands.

- All four language parsers are regex/line-based (fast, dependency-free, no AST). They capture declarations, imports, and annotations well; they are not compilers. Method-signature and generic-type resolution is best-effort.
- The SQL-text link passes match table names as whole tokens, not substrings — but they are still heuristic: a table name that also reads as an English word inside a comment will match. `--min-table-name-len` (default 4) filters the worst of it; `MAPS_TO` is exact.
- `find_dead_code` proves *absence of evidence*, never absence of use. Reflection, dependency injection, config-driven wiring, framework entry points and cross-repo callers are all invisible to it.
- `--sample-rows` issues one `COUNT(*)` per table (and `COUNT(DISTINCT …)` per column on small tables). It is opt-in for a reason — do not point it at a hot production replica without thinking.
- The graph indexes **schema and structure, not row data** — use your database for questions about actual records.
- The graph is a point-in-time snapshot; freshness depends on how often you re-ingest (see `--since-commit`).

## Documentation

- [Architecture](docs/architecture.md)
- [Worked shop example](docs/examples.md)
- [Client setup](docs/CONNECT.md)
- [MIT license](LICENSE)

### Commands

| Command | What it does |
|---------|--------------|
| `graphforge quickstart` | Guided first run: configure, connect, create the schema, ingest a repo and/or database, link them, and wire up an MCP client. `--yes` for a non-interactive run. |
| `graphforge doctor` | Check the install, the connection, and the graph, and print the exact command to fix whatever is wrong. Start here when something breaks. |
| `graphforge init` | Create the graph's constraints and indexes. |
| `graphforge git [PATHS/URLS…]` | Ingest repositories: code structure + commit history. |
| `graphforge db` | Ingest relational schemas (MySQL / PostgreSQL / SQL Server). |
| `graphforge vds` | Optional: import a VDS / query-service catalog (`vdsservicecatalog`, `querydetails`, `wherefieldconfig`) into `VDSService` / `VDSQuery` / `VDSWhereField` nodes. Flags: `--engine/--host/--port/--user/--password/--database/--driver` plus `--emit` / `--dry-run` / `--no-schema`. |
| `graphforge link` | Create code↔database edges over the loaded graph. |
| `graphforge status` | Show per-repository ingest status. |
| `graphforge verify` | Report node counts per label. |
| `graphforge search QUERY` | Case-insensitive search of File/Class/Method (`--kind code`, the default), Table/Column/StoredProcedure (`schema`), or both (`all`). Optional `--repo NAME`. |
| `graphforge ui` | Serve the local web dashboard (graph canvas, Cypher console, masked config + live load status). |
| `graphforge mcp` | Serve the graph over MCP (stdio). |
| `graphforge mcp install` | Register graphforge with Claude Code / Claude Desktop / Cursor. Resolves the console script from the running interpreter and points at your `.env`, so no password is ever written into a client config. `--dry-run` to preview, `--remove` to undo. |

Flags shared by the ingest commands (`init`, `git`, `db`, `vds`, `link`): `--emit FILE`, `--dry-run`, `--no-schema`, and Neo4j overrides `--neo4j-uri/-user/-password/-database`, plus `--env FILE` to load a specific `.env`. `--replace` is `git` and `db` only. Run any command with `--help` for its full list.

**`graphforge git`**

| Flag | What it does |
|------|--------------|
| `--name NAME` / `--branch BRANCH` | Name / branch for a single repo passed positionally. |
| `--since-commit SHA` | Incremental ingest: only commits after `SHA`. Pass `auto` to continue from `:Repository.lastCommit`. |
| `--since DAYS` | GitLab discovery: only repos active in the last N days. |
| `--lines` | Store per-line `:Line` nodes — heavy, opt-in. |
| `--no-structure` / `--no-history` | Ingest only one facet. |

**`graphforge db`**

| Flag | What it does |
|------|--------------|
| `--url URL` | `postgresql://…`, `mysql://…`, `mssql://…`. Omit the database name to graph every non-system database on the server. |
| `--engine/--host/--port/--user/--password/--databases` | The same thing spelled out. |
| `--schemas` | Comma-separated schema filter (PostgreSQL / SQL Server). |
| `--driver` | SQL Server ODBC driver name. |
| `--sample-rows N` | Opt-in profiling: `COUNT(*)` every table into `:Table.approxRows`, and for tables of at most N rows also `COUNT(DISTINCT col)` into `:Column.approxCardinality`. Default `0` = off. |

**`graphforge link`**

| Flag | What it does |
|------|--------------|
| `--maps-to` / `--based-on` / `--uses-table` / `--cross-db` | Run one pass instead of all four. |
| `--min-table-name-len N` | Ignore table names shorter than N characters in the SQL-text passes (default `4`) — `log`, `seq` and friends are aliases far too often to count as evidence. |

### Language coverage

Code structure (`:Class`, `:Method`, `IMPORTS` / `EXTENDS` / `IMPLEMENTS`) is extracted by four parsers, all regex/line-based so a file that does not compile still yields partial structure instead of aborting the scan:

| Language | Extensions | Notes |
|----------|-----------|-------|
| Java | `.java` | Annotations with arguments, framework stereotypes (`Entity` / `ManagedBean` / `EJBBean`), JPA `mappedTable`. Maven modules and dependencies come from `pom.xml`. |
| Python | `.py` | Classes with bases, `def` / `async def`, decorators (stored in the same `annotations` field as Java). `class X(Enum)` → enums, `Protocol` / `ABC` → interfaces. |
| TypeScript / JavaScript | `.ts` `.tsx` `.js` `.jsx` | Classes, `interface` / `type`, `enum`, imports and re-exports, decorators. |
| Go | `.go` | `type … struct` → classes, `type … interface` → interfaces, `const ( … iota )` → enums, funcs including methods with a receiver. |

Every parser returns the same dict shape, so `git.ingest` maps all four through one code path; `:Class.language` and `:Method.language` record which one produced a node. Beyond these four, the scanner still records `:File` nodes with a detected type for **41 extensions / 32 logical types** (Kotlin, Scala, Ruby, PHP, Rust, C/C++, C#, SQL, YAML, …) — files, hashes, line counts and history, just no class-level structure.

### The graph model

#### Git subgraph

```mermaid
graph LR
  Repo[Repository] -->|HAS_MODULE| Mod[Module]
  Repo -->|HAS_COMMIT| Commit
  Repo -->|HAS_BRANCH| Branch
  Repo -->|HAS_TAG| Tag
  Mod -->|HAS_PACKAGE| Pkg[Package]
  Mod -->|DEPENDS_ON| Dep[Dependency]
  Pkg -->|CONTAINS_FILE| File
  File -->|CONTAINS_CLASS| Class
  File -->|CONTAINS_METHOD| Method
  File -->|CONTAINS_LINE| Line
  Line -->|NEXT_LINE| Line
  Class -->|HAS_METHOD| Method
  Class -->|EXTENDS / IMPLEMENTS / IMPORTS| Class
  Author -->|AUTHORED| Commit
  Commit -->|PARENT| Commit
  Commit -->|CHANGED| File
  Branch -->|POINTS_TO| Commit
  Tag -->|TAGS| Commit
```

`:Commit -[:CHANGED]-> :File` and `:Package -[:CONTAINS_FILE]-> :File` share the same `:File` nodes — the spine linking history to structure. Java classes annotated `@Entity` / `@ManagedBean` / `@Stateless` also get a semantic label (e.g. `:Class:Entity`) and an entity records its `mappedTable`. Free functions that belong to no class (Go funcs, module-level Python `def`s) hang off the file via `CONTAINS_METHOD` instead of `HAS_METHOD`.

#### Database subgraph

```mermaid
graph LR
  DB[Database] -->|HAS_SCHEMA| S[Schema]
  S -->|HAS_TABLE| T[Table]
  S -->|HAS_VIEW| V[View]
  S -->|HAS_PROCEDURE| P[StoredProcedure]
  T -->|HAS_COLUMN| C[Column]
  T -->|HAS_INDEX| I[Index]
  C -->|FOREIGN_KEY| C2[Column]
  T -->|REFERENCES| T2[Table]
```

With `--sample-rows N`, tables additionally carry `approxRows` and columns of small-enough tables carry `approxCardinality` — enough to tell a lookup table from a fact table without reading any rows into the graph.

#### Optional code ↔ database links (`graphforge link`)

```mermaid
graph LR
  E["Class:Entity"] -->|MAPS_TO| T[Table]
  V[View] -->|BASED_ON| T
  P[StoredProcedure] -->|USES_TABLE| T
  V -->|CROSS_DB_REFERENCE| T2["Table (other DB)"]
```

`MAPS_TO` is an exact JPA table-name match. `BASED_ON` / `USES_TABLE` / `CROSS_DB_REFERENCE` match table names as **whole tokens** in stored view/procedure definitions, scoped by database: every SQL separator is replaced with a space and both sides padded, so `os` matches a standalone `os` but never the `os` inside `os_config` or `position`. It is plain Cypher — no APOC, and no regex-escaping of table names (which routinely contain `$`, `#` and other metacharacters). Names shorter than `--min-table-name-len` (default 4) are skipped entirely. Run all passes, or select with `--maps-to` / `--based-on` / `--uses-table` / `--cross-db`.

Every node is `MERGE`-keyed on a deterministic `id`, so **re-running an import updates nodes in place instead of duplicating them** — and it works on Neo4j Community Edition.

### Recipes

Copy-paste straight into the Neo4j Browser, `cypher-shell`, the built-in [dashboard](#dashboard) console, or the MCP `read_cypher` tool. Each one is also a standalone file under [`examples/queries/`](examples/queries/).

**Who knows this code?** — top authors by the number of distinct files they have touched. The fastest way to find a reviewer for an unfamiliar area. ([`top-authors-by-files.cypher`](examples/queries/top-authors-by-files.cypher))

```cypher
MATCH (a:Author)-[:AUTHORED]->(:Commit)-[:CHANGED]->(f:File)
RETURN a.name AS author, a.email AS email, count(DISTINCT f) AS files
ORDER BY files DESC LIMIT 20;
```

**What keeps changing?** — highest-churn files by total lines added + removed. Churn concentrated in a few files is where refactoring and test effort pay off first. ([`highest-churn-files.cypher`](examples/queries/highest-churn-files.cypher))

```cypher
MATCH (:Commit)-[ch:CHANGED]->(f:File)
RETURN f.repo AS repo, f.path AS path,
       sum(ch.insertions + ch.deletions) AS churn,
       count(*) AS commits
ORDER BY churn DESC LIMIT 20;
```

**Which tables is the schema built around?** — foreign-key hotspots: the tables the most other tables point at. These are the ones you cannot change cheaply. ([`fk-hotspots.cypher`](examples/queries/fk-hotspots.cypher))

```cypher
MATCH (t:Table)<-[:REFERENCES]-(other:Table)
RETURN t.database AS database, t.schema AS schema, t.name AS table,
       count(DISTINCT other) AS incomingTables,
       collect(DISTINCT other.name)[0..10] AS referencedBy
ORDER BY incomingTables DESC LIMIT 20;
```

**Where does the code meet the database?** — the entity→table map produced by `graphforge link`, with the file each entity lives in so you can jump straight to it. ([`entity-to-table-map.cypher`](examples/queries/entity-to-table-map.cypher))

```cypher
MATCH (e:Entity)-[:MAPS_TO]->(t:Table)
OPTIONAL MATCH (f:File)-[:CONTAINS_CLASS]->(e)
RETURN e.fqn AS entity, f.path AS file, t.database AS database, t.name AS table
ORDER BY table, entity;
```

**What can we probably delete?** — files nobody has committed to in a year that no other file in the repo imports. **Candidates, not proof** — reflection, DI and cross-repo callers are invisible here. ([`dead-code-candidates.cypher`](examples/queries/dead-code-candidates.cypher))

```cypher
MATCH (f:File) WHERE f.repo = $repo
OPTIONAL MATCH (c:Commit)-[:CHANGED]->(f)
WITH f, max(substring(coalesce(c.authoredAt, c.committedAt, ''), 0, 10)) AS lastChanged
WHERE lastChanged IS NULL OR lastChanged < '2025-01-01'
OPTIONAL MATCH (f)-[:CONTAINS_CLASS]->(cls:Class)
OPTIONAL MATCH (importer:File)-[:CONTAINS_CLASS]->(:Class)-[:IMPORTS]->(ref:Class)
  WHERE ref.fqn = cls.fqn AND importer.repo = f.repo AND importer <> f
WITH f, lastChanged, count(DISTINCT importer) AS importers
WHERE importers = 0
RETURN f.path AS path, lastChanged ORDER BY lastChanged, path LIMIT 50;
```

**What breaks if I change this column?** — one traversal over every FK, index, view and stored procedure that touches a column name, plus the JPA entities mapped to its table. ([`column-blast-radius.cypher`](examples/queries/column-blast-radius.cypher))

```cypher
MATCH (c:Column) WHERE toLower(c.name) = toLower($column)
OPTIONAL MATCH (c)-[:FOREIGN_KEY]-(fk:Column)
OPTIONAL MATCH (t:Table)-[:HAS_COLUMN]->(c)
OPTIONAL MATCH (t)-[:HAS_INDEX]->(ix:Index) WHERE c.name IN ix.columns
OPTIONAL MATCH (t)<-[:USES_TABLE|BASED_ON]-(user)
RETURN t.database AS database, t.name AS table, c.dataType AS dataType,
       collect(DISTINCT fk.table)     AS foreignKeyPartners,
       collect(DISTINCT ix.name)      AS indexes,
       collect(DISTINCT user.name)    AS viewsAndProcedures;
```

> The last two recipes are also available as MCP tools that add caveats and summaries for you: `find_dead_code` and `explain_impact`.

### Query it from an MCP client

Step-by-step wiring for Neo4j Browser, SQL Server, Cursor, and search is in
**[docs/CONNECT.md](docs/CONNECT.md)**. The short version:

```bash
graphforge mcp          # starts a read-only stdio MCP server
```

Merge [`examples/claude_desktop_config.json`](examples/claude_desktop_config.json) into Claude Desktop (or any `mcpServers` client), or copy [`examples/cursor_mcp.json`](examples/cursor_mcp.json) to `.cursor/mcp.json` (gitignored). Fill in the Neo4j password — the placeholder is `please-change-me`. **Twelve** tools are exposed, all read-only:

| Tool | Arguments | Purpose |
|------|-----------|---------|
| `get_schema` | `ttl`, `refresh` | Labels, relationship types, node counts per label. Cached for 60s by default; `refresh=true` forces a fresh read, `ttl=0` bypasses the cache. |
| `read_cypher` | `query`, `limit` | Run a **read-only** Cypher query. Writes, `LOAD CSV`, `USE`, `SHOW` and the other administration commands, multi-statement, unknown procedures, and namespaced plugin functions (`apoc.*`, `gds.*`) are rejected. Allowed procedures: `db.labels`, `db.relationshipTypes`, `db.propertyKeys`; Neo4j's own `date.*` / `duration.*` / `point.*`-style functions still run. |
| `search_nodes` | `label`, `prop`, `value`, `limit`, `offset` | Substring search on a property of a label. **Paged.** |
| `node_neighbors` | `node_id`, `limit` | The immediate neighbourhood of a node `id`. |
| `search_codebase` | `text`, `kind`, `repo`, `limit`, `offset` | Case-insensitive code and/or schema search. `kind` is `code` / `schema` / `all`. Optional `repo`. **Paged.** |
| `find_code` | `text`, `limit`, `offset` | File / Class / Method nodes whose name, fqn or path contains `text` (case-insensitive). **Paged.** |
| `find_table` | `text`, `limit`, `offset` | Table / Column nodes whose name contains `text`. **Paged.** |
| `find_procedure` | `text`, `limit` | Stored procedures by name or SQL body. |
| `impact_of_column` | `column` | Blast radius of a column: matching columns across schemas, FKs, indexes, and procedures/views that reference it. |
| `explain_impact` | `target`, `kind` | Impact report for a column *or* table, split into `direct` (breaks by definition) and `transitive` (references it, needs review), with a one-line `summary`. `kind` is `auto` / `column` / `table`. |
| `find_dead_code` | `repo`, `days`, `limit` | Files and classes with no commit in `days` days and no in-repo importer. **Candidates only** — the answer carries its own caveat. |
| `blast_radius_of_file` | `path` | What a change to `path` can reach: the classes it declares, their methods, and the files whose classes import them. |

**Pagination.** `search_nodes`, `search_codebase`, `find_code` and `find_table` return `{rows, total, limit, offset, hasMore}`. Keep asking with `offset = offset + limit` while `hasMore` is true, instead of blowing the context on one giant result.

**Caching.** `get_schema` is memoised process-wide per connection for 60 seconds, so an agent that reaches for the schema on every turn does not re-count the whole graph each time.

### Dashboard

The dashboard is **unauthenticated and for local use only**.
`graphforge ui` binds to `127.0.0.1` by default. Keep it on loopback and
avoid exposing it through a public bind address, reverse proxy, or tunnel.

```bash
graphforge ui        # then open http://127.0.0.1:8000
```

A **zero-dependency** local page — Python's stdlib HTTP server, one hand-written HTML file, no npm, no build step, and no CDN, so it works on an air-gapped box. It gives you:

- **Add data** — load a repository or a database schema from the page, watching the log as it runs. This is the one thing on the dashboard that writes; see the gating note below.
- **Graph canvas** — a live sample rendered in a `<canvas>`, with real node names rather than truncated ids. Drag a node, scroll to zoom, drag the background to pan, double-click to fit. Click any node for a side panel with its full id, degree, and neighbours grouped by relationship type.
- **Clickable legend** — every label with its count; click one to hide or show it on the canvas.
- **Cypher console** — run read-only queries in the browser, with query history. Writes are refused **server-side** (HTTP 400) before a connection is even opened, with the guard's own reason; the client is never trusted.
- **Label explorer** — click any label in the counts table for a modal of sample nodes and their properties.
- **Search** — find nodes by substring, across all labels or scoped to one.
- **Light / dark theme**, remembered across visits; the canvas palette re-tunes for each.
- **Keyboard shortcuts** — `r` refresh, `/` focus search, `Esc` close modal / clear results (`Ctrl`/`Cmd`+`Enter` runs the query from inside the Cypher box).
- The status view: your resolved configuration with **passwords masked**, Neo4j connection health, node counts by label, and per-repository / per-database load status.

Behind it are seven read-only JSON endpoints: `GET /api/status`, `/api/schema`, `/api/graph/sample`, `/api/search`, `/api/labels/<label>/sample`, `/api/node/<id>/neighbors`, and `POST /api/query`. Every one validates its input *before* opening a connection, so a rejected request provably never reaches the database.

**How "Add data" is gated.** Ingest endpoints require a loopback bind. Requests that start an ingest must carry a per-run token served in the page. Loopback requests also validate the `Host` and `Origin` headers. The dashboard exposes graph data to anyone who can reach it.

#### Screenshots

<img src="docs/img/dashboard.png" alt="graphforge dashboard: the graph canvas with a node selected, its neighbours grouped by relationship type in the detail panel, and node counts per label" width="900">

The first thing you see with an empty graph:

<img src="docs/img/dashboard-empty.png" alt="graphforge dashboard first run: an empty-graph panel explaining what graphforge does, with buttons to add a repository or a database" width="900">

### Re-ingesting & incremental updates

Re-running an ingest is safe and idempotent — `MERGE` updates existing nodes rather than duplicating them. To also remove things that disappeared upstream, add `--replace`, which deletes a repository's or database's existing subgraph before re-ingesting it:

```bash
graphforge git /path/to/repo --name my-service --replace
graphforge db  --engine mysql --databases shop --replace
```

**Incremental git ingest.** After every successful run graphforge stores the HEAD it reached on `:Repository.lastCommit`. Pass `--since-commit auto` to pick up from there and ingest only the commits — and re-scan only the files — that changed since:

```bash
graphforge git /path/to/repo --name my-service                      # first run: everything
graphforge git /path/to/repo --name my-service --since-commit auto  # nightly: only what's new
graphforge git /path/to/repo --name my-service --since-commit a1b2c3d   # or an explicit sha
```

It degrades safely: if nothing is stored yet, if the stored sha no longer exists in the repository (a force-push, a fresh clone), or if you are not in push mode, it logs why and falls back to a full ingest. Reading `lastCommit` needs a live connection, so `--since-commit auto` is a no-op under `--emit` / `--dry-run`.

For large GitLab groups, discover and ingest only recently-active repos:

```bash
export GITLAB_SERVER=... GITLAB_GROUP_ID=... GITLAB_TOKEN=...
graphforge git --since 20        # repos active in the last 20 days
```

### Examples

Everything under [`examples/`](examples/) is runnable:

| Path | What it is |
|------|-----------|
| [`examples/quickstart.md`](examples/quickstart.md) | The five-minute path from `pip install` to a queryable graph. |
| [`examples/queries/`](examples/queries/) | The six [recipes](#recipes) as standalone `.cypher` files, each with a header comment stating the question it answers. |
| [`examples/docker-compose.yml`](examples/docker-compose.yml) | A local playground: Neo4j 5 + PostgreSQL 16, with the Postgres side auto-seeded so `graphforge db` and `graphforge link` have something real to chew on. |
| [`examples/seed/01-shop-schema.sql`](examples/seed/01-shop-schema.sql) | The seed the playground loads: tables, foreign keys, a view and a function. |
| [`examples/claude_desktop_config.json`](examples/claude_desktop_config.json) | MCP client wiring — merge into Claude Desktop (or any stdio MCP client) and restart. |

See [`examples/README.md`](examples/README.md) for the full walkthrough. The root [`docker-compose.yml`](docker-compose.yml) is the minimal "just give me a Neo4j" stack; [`docker-compose.ci.yml`](docker-compose.ci.yml) is the throwaway stack CI drives through [`scripts/integration_test.sh`](scripts/integration_test.sh).

### Extending

**A new database engine** — subclass `graphforge.db.base.SchemaExtractor`, implement the dialect-specific `connect()` and `indexes_sql()` (tables/columns/views/procedures/foreign keys come free from ANSI `INFORMATION_SCHEMA`), and register it in `graphforge.db.get_extractor`.

**A new language parser** — add a module under `graphforge/git/parsers/` exposing `extract(lines) -> dict`, register it in `PARSERS` in `graphforge/git/scan.py`, and add the extension to `SUPPORTED_EXTENSIONS` in `graphforge/git/parsers/generic.py`. The four existing parsers (`java.py`, `python.py`, `typescript.py`, `golang.py`) all return the same dict shape and are the template to copy — a new one is roughly a file, a fixture, and a test.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`docs/DESIGN.md`](docs/DESIGN.md).

### Contributing

Issues and PRs welcome. Run the test suite and linter before submitting:

```bash
pip install -e ".[dev]"
pytest
ruff check src tests
```

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the full guidelines (including the no-secrets rule) and a **[good first issues](CONTRIBUTING.md#good-first-issues)** list. Design notes and the decision log live in [`docs/DESIGN.md`](docs/DESIGN.md); notable changes are recorded in [`CHANGELOG.md`](CHANGELOG.md).
