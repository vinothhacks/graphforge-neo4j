# Explore foreign-key hotspots in the PostgreSQL shop fixture

[![Start the seeded PostgreSQL shop fixture, initialize Neo4j, ingest code and schema, optionally link matching entities, then run the foreign-key hotspot query.](assets/workflow.png)](assets/workflow.svg)

Run from a candidate checkout with the PostgreSQL extra and the Neo4j driver. Start the local [seeded playground](../examples/README.md#the-playground-end-to-end), and configure Neo4j and the local shop connection from that guide. Keep connection URLs in the local environment.

```sh
docker compose -f examples/docker-compose.yml up -d --wait
graphforge init
graphforge git . --name graphforge
graphforge db --url "$SHOP_DB_URL"
graphforge verify
graphforge ui
```

`SHOP_DB_URL` is the connection URL for the disposable `shopdb` fixture. `graphforge link` can add SQL-dependency or entity links after ingest. To observe `MAPS_TO`, add a checkout with a JPA entity mapped to a seeded table such as `orders`. The shop seed alone is enough for the FK query.

Paste the first statement from [fk-hotspots.cypher](../examples/queries/fk-hotspots.cypher) into the dashboard’s Cypher console or Neo4j Browser. Inspect inbound foreign-key counts for `orders` (two), `customers` (one), and `products` (one). Click a table in the dashboard to inspect its adjacent relationships.

[Seeded schema](../examples/seed/01-shop-schema.sql) · [Dashboard verification](DASHBOARD_E2E.md)
