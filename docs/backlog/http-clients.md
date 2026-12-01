# HTTP clients for synchronous calls

Record of the Catalog Inventory client (built by T-29 of the place-order-flow board).

## Why

`place-order-flow.zfl` has steps where this service calls Catalog Inventory synchronously (`call ...`), and it waits
for the result:

- `startOrderCheckout` calls `reserveStock` (`POST /inventory/reservations/reserve`): `StockReservedResult` or `StockUnavailableResult`.
- `confirmOrder` calls `confirmStockReservation` (`POST /inventory/reservations/confirm`): `StockReservationConfirmedResult` or `StockReservationNotHeldResult`.

The contract is
[`catalog-inventory-api/openapi.yml`](https://github.com/arcadia-editions/catalog-inventory-api/blob/main/openapi.yml).

**Done (T-29).**

## What was built

1. **Generated client interface.** A second `openapi-generator-maven-plugin` execution in `pom.xml`
   (`generate-catalog-inventory-client`) reads `openapi.yml` from the released catalog-inventory API jar
   (`catalog-inventory-api.version`, 0.2.0; plugin dependency, on the classpath), never `refs/heads/main`.
   `spring-http-interface`, `FILTER=operationId:reserveStock|confirmStockReservation`, `modelNameSuffix` `DTO`.
   Package: `${basePackage}.clients.inventory`. Generated into `target/`: never edit.

2. **`config.CatalogInventoryClientConfiguration`** binds `arcadia.clients.catalog-inventory.*` and builds a
   `RestClient` (basic auth) proxied as the generated `InventoryApi`.

3. **Adapter.** `infrastructure.inventory.InventoryClientRestAdapter` implements the outbound port
   `core.outbound.inventory.InventoryClient` over `InventoryApi`, mapping DTOs with MapStruct (`InventoryClientMapper`).
   Each outcome the flow names maps to the port's result; other HTTP errors are technical failures (exception).

4. **Tests.** `InventoryClientRestAdapterTest` (MockRestServiceServer). Core tests use the in-memory `InventoryClientStub`.

## Runtime

| Property | Env var | Local default | docker-compose |
|---|---|---|---|
| `arcadia.clients.catalog-inventory.base-url` | `CATALOG_INVENTORY_URL` | `http://localhost:8102/api` | `http://catalog-inventory-service:8102/api` |
| `arcadia.clients.catalog-inventory.username` / `password` | `CATALOG_INVENTORY_USERNAME` / `CATALOG_INVENTORY_PASSWORD` | `admin` / `password` | same |

Ports of every service: `arcadia-editions-microservices-compose/README.md`.
