# graphforge-neo4j architecture

[![Git and SQL catalogs build separate Neo4j subgraphs. Optional MAPS_TO relationships connect entities to tables. Cypher, the dashboard, and MCP read the graph.](assets/architecture.png)](assets/architecture.svg)

The Git subgraph shares `:File` nodes between historical and structural data. Native database introspection supplies tables, columns and relationships. The linker can add cross-subgraph edges when matching entities and tables exist.

```mermaid
flowchart TD
    G[Git checkout] -->|graphforge git| C[Structure and history]
    C --> F[Shared File nodes]
    D[Relational catalog] -->|graphforge db| T[Tables, columns, and foreign keys]
    C -.->|match mapped entities| L[graphforge link]
    L -.->|optional MAPS_TO| T
    F --> N[(Neo4j)]
    T --> N
    N -->|read| I[Cypher, dashboard, or MCP]
```

Git ingestion shares `:File` nodes across parsed entities and commits. Database introspection stores schema relationships such as `HAS_COLUMN` and `FK_TO`. `graphforge link` optionally adds mapping and SQL-dependency relationships (`MAPS_TO`, `BASED_ON`, `USES_TABLE`, `CROSS_DB_REFERENCE`). Matching entity names or table declarations are needed for entity-to-table links.

Explore the same Neo4j data through the dashboard and read-only MCP queries. Configure Neo4j auth locally, keep database credentials outside version control, and use the seeded playground for the first ingest.

- [Graph model](../README.md#the-graph-model)
- [Design](DESIGN.md)
- [Feature audit](FEATURE_AUDIT.md)
- [Shop walkthrough](examples.md)
