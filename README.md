# Arcadia Editions - Orders Checkout Service (Java)

> [!IMPORTANT]
> **The application was not built from the new specs, and it stays at the tag `website-docs/2026-12`.** To work with it, take the specs at the tags of this table, not at `main`. The implementation that is adapted to the new specs is [arcadia-editions-modulith-service-kotlin](https://github.com/arcadia-editions/arcadia-editions-modulith-service-kotlin).

## Which specs it was built from

| Code | Models and contracts | APIs it consumes | Flow | Event models |
|---|---|---|---|---|
| [`website-docs/2026-12`](https://github.com/arcadia-editions/orders-checkout-service-java/tree/website-docs/2026-12) | `orders-checkout-api` [`release/service-all/v0.2.0`](https://github.com/arcadia-editions/orders-checkout-api/tree/release/service-all/v0.2.0) | `catalog-inventory-api` [`release/service-all/v0.2.0`](https://github.com/arcadia-editions/catalog-inventory-api/tree/release/service-all/v0.2.0) | `arcadia-editions-architecture` [`baseline/place-order-flow-5`](https://github.com/arcadia-editions/arcadia-editions-architecture/tree/baseline/place-order-flow-5) | none |

The orders checkout bounded context as a standalone Java + Spring Boot microservice: clean hexagonal layout, PostgreSQL, Kafka with Avro events (Spring Cloud Stream). Created from the ZenWave java archetype; the code is generated from the domain model and the API contracts in [orders-checkout-api](https://github.com/arcadia-editions/orders-checkout-api) with the ZenWave SDK.

> [!NOTE]
> The business behavior for `place-order-flow` is implemented (service methods and event listeners) using [zenwave-sdd](https://github.com/ZenWave360/zenwave-sdd). To run the whole flow end to end with the other microservices, see **[arcadia-editions-microservices-compose](https://github.com/arcadia-editions/arcadia-editions-microservices-compose)**. The same bounded contexts as a modulith: **[arcadia-editions-modulith-service-java](https://github.com/arcadia-editions/arcadia-editions-modulith-service-java)**.

1. [Getting Started](#getting-started)
2. [Prerequisites](#prerequisites)
3. [Technologies and Versions](#technologies-and-versions)
4. [Common Commands](#common-commands)
5. [Project Structure](#project-structure)
6. [Install the ZenWave tooling](#install-the-zenwave-tooling)
7. [Code Generation](#code-generation)
   1. [From the domain model: zenwave-scripts.zw](#from-the-domain-model-zenwave-scriptszw)
   2. [At build time: OpenAPI and AsyncAPI (Maven)](#at-build-time-openapi-and-asyncapi-maven)
8. [Testing](#testing)
9. [Code Formatting](#code-formatting)
10. [Spec-Driven Development with zenwave-sdd](#spec-driven-development-with-zenwave-sdd)

## Getting Started

```bash
docker-compose up -d     # local infrastructure (PostgreSQL, Kafka, Schema Registry)
mvn spring-boot:run
```

* SwaggerUI: http://localhost:8080/swagger-ui/index.html
* Actuator: http://localhost:8080/actuator

## Prerequisites

* Java 25+
* Maven 3.6+
* Docker / Docker Compose (local infrastructure and integration tests)
* Git and Git Bash (all commands below are Git Bash)
* JBang and the ZenWave CLI (`jbang zw`), see [Install the ZenWave tooling](#install-the-zenwave-tooling)
* IntelliJ IDEA (or VS Code) with the ZenWave plugin, for editing `.zdl` / `.zw` files and running the generators
* SDKMAN! (optional, recommended for Java and Maven)

## Technologies and Versions

Versions are managed in `pom.xml` (`<properties>` and the Spring Boot parent); this is a snapshot at generation time.

| Area | Technology | Version |
|---|---|---|
| Language | Java | 25 |
| Framework | Spring Boot | 4.2.x |
| Persistence | Spring Data JPA + PostgreSQL | (Boot managed) |
| Messaging | Spring Cloud Stream + Kafka, Avro + Schema Registry | 2026.0.x, Avro 1.11.x |
| Architecture | Clean hexagonal layout + ArchUnit | 1.5.x |
| Security | Spring Security | (Boot managed) |
| API docs | springdoc-openapi (SwaggerUI) | 3.2.x |
| Mapping / boilerplate | MapStruct, Lombok | 1.6.x |
| Code generation | ZenWave SDK, openapi-generator-maven-plugin | 2.8.x, 7.28.x |
| Testing | JUnit 5, Spring Boot Test, Testcontainers, ArchUnit, JaCoCo | |
| Formatting | Spotless + Palantir Java Format, spring-javaformat | |

## Common Commands

| Command | What it does |
|---|---|
| `docker-compose up -d` / `docker-compose down` | start / stop local infrastructure |
| `mvn spring-boot:run` | run the application (default profile, against docker-compose services) |
| `mvn clean compile` | compile, including OpenAPI / AsyncAPI code generation |
| `mvn -DskipTests clean test-compile` | regenerate API code and compile everything, no tests |
| `mvn test` | unit tests (`*Test`) |
| `mvn verify` | unit + integration tests (`*IT`, `*IntegrationTest`) and JaCoCo report |
| `mvn spotless:apply` | format the code |
| `jbang zw --help list` | list ZenWave SDK plugins |

## Project Structure

Files at the project root:

| Path | Purpose |
|---|---|
| models (not in this repo) | `domain-model.zdl`, `openapi.yml`, `asyncapi.yml`, `asyncapi-client.yml` and Avro schemas in [orders-checkout-api](https://github.com/arcadia-editions/orders-checkout-api), read from their raw GitHub URLs (branch `main`) |
| `zenwave-scripts.zw` | the ZenWave SDK plugins to run against the model, with their configuration |
| `pom.xml` | build, dependencies and the OpenAPI / AsyncAPI generators; base packages and contract URLs in `<properties>` |
| `docker-compose.yml` | local infrastructure (PostgreSQL, Kafka, Zookeeper, Schema Registry) |
| `src/main/java/<package>/config` | Spring configuration (security, async, database, web, exception translation...) |
| `src/main/resources/application*.yml` | application configuration (`application-default.yml` for local runs) |
| `src/test/resources/application-test.yml` | test configuration |
| `target/generated-sources/{openapi,zenwave}` | code generated on every build, never edited by hand |

The rest of the code is generated from the model with `CleanHexagonalProjectLayout` (base package `com.arcadiaeditions.orders.checkout`):

| Package | Contents |
|---|---|
| `core` | domain model, inbound/outbound ports, application services (`core.application`) |
| `adapters` | inbound adapters: Spring MVC controllers (`adapters.web`), event listeners |
| `infrastructure` | outbound adapters: JPA repositories (`infrastructure.jpa`) |
| `asyncapi.provider` | generated AsyncAPI SDK for `asyncapi.yml` (events this service publishes), outside the hexagon |
| `asyncapi.client` | generated AsyncAPI SDK for `asyncapi-client.yml` (events this service consumes), outside the hexagon |

Keep the `layout.*` values in `zenwave-scripts.zw` matching the `openApi*` / `asyncApi*` package properties in `pom.xml`.

## Install the ZenWave tooling

Follow **[ZenWave Getting Started](https://www.zenwave360.io/docs/getting-started/)**. It covers installing the ZenWave CLI with JBang and the IDE plugins for editing `.zdl` and `.zw` files and running the generators. Quick reference for the CLI:

```bash
jbang alias add --fresh --force --name=zw release@zenwave360/zenwave-sdk
jbang zw --help list
```

IntelliJ plugin: [ZenWave Domain Model Editor for ZDL](https://plugins.jetbrains.com/plugin/22858-zenwave-domain-model-editor-for-zdl).

## Code Generation

Code comes from two places: the ZenWave SDK, run from `zenwave-scripts.zw` when the domain model changes, and Maven plugins that run on every build for the API contracts.

### From the domain model: zenwave-scripts.zw

The OpenAPI / AsyncAPI contracts are produced in [orders-checkout-api](https://github.com/arcadia-editions/orders-checkout-api), not here. The plugins in `zenwave-scripts.zw`, in the order to run them:

| Plugin | Generates |
|---|---|
| `BackendApplicationDefaultPlugin` | domain entities, repositories, services and their implementations, DTOs, mappers, events, listeners, in-memory test configs and tests |
| `OpenAPIControllersPlugin` | Spring MVC controllers implementing the OpenAPI interfaces |
| `SpringWebTestClientPlugin` | API tests (per operation, and per business flow) |

**How to run them:** open `zenwave-scripts.zw` in the IDE with the ZenWave plugin and use the play button next to each plugin. Hovering the button shows the equivalent command line (`jbang zw -p <Plugin> --deps <...> key=value ...`), which you can copy and run from a terminal. `jbang zw` doesn't take a `.zw` file directly: each plugin block is one command.

After generating:

```bash
mvn -DskipTests clean test-compile    # also runs the Maven generators below
git add -A && git commit -m "feat: generate code from the orders-checkout models"
```

**Regenerating safely.** Some files are *generated once* and then belong to you: service implementations, event listeners and their MapStruct mappers, tests, `src/test/resources/data*` and `DockerComposeInitializer`. A normal run doesn't touch them. A run with `--force` / `-f` overwrites them, so check the command the IDE generates, and run `git diff` after every regeneration.

### At build time: OpenAPI and AsyncAPI (Maven)

These run in `generate-sources` on every `mvn compile`, from the contract URLs in `pom.xml`. Their output goes to `target/` and is never edited by hand.

**OpenAPI** (`openapi-generator-maven-plugin`, generator `spring`):
* reads `openapi.yml` from orders-checkout-api (`openapi.inputSpec`);
* generates the Spring MVC API interfaces and the `*DTO` models into `target/generated-sources/openapi` (`interfaceOnly`: the controllers from `OpenAPIControllersPlugin` implement them);
* packages are set by the `openApiApiPackage` / `openApiModelPackage` properties in `pom.xml`.

**AsyncAPI** (`zenwave-sdk-maven-plugin`, generator `AsyncAPIGenerator`), two executions, both with role `provider`:
* `generate-asyncapi`: `asyncapi.yml` (events this service publishes) into `asyncapi.provider`;
* `generate-asyncapi-client`: `asyncapi-client.yml` (events this service consumes, written from its point of view) into `asyncapi.client`;
* payloads are Avro; schemas referenced by name are listed, dependencies first, in `asyncapi.avro.imports` / `asyncapi.client.avro.imports`;
* output goes to `target/generated-sources/zenwave`. See the [AsyncAPI generator docs](https://www.zenwave360.io/zenwave-sdk/plugins/asyncapi-generator/).

To serve more API files in SwaggerUI, add them to `application.yml` (`springdoc.swagger-ui.urls`, URLs relative to `src/main/resources/public`).

## Testing

* JUnit 5 and Spring Boot Test
* `WebTestClient` API tests, generated by `SpringWebTestClientPlugin`
* In-memory implementations of repositories for fast unit tests (generated by ZenWave SDK)
* Testcontainers with docker-compose for integration tests
* ArchUnit for architecture rules (`ArchitectureTest`)
* JaCoCo coverage report on `mvn verify`

Naming: `*Test` runs with Surefire (`mvn test`); `*IT` and `*IntegrationTest` run with Failsafe (`mvn verify`).

Rules of thumb:

* Favor functional, vertical (acceptance) tests over unit tests where every dependency is mocked.
  * Use `@SpringBootTest` for the most important use cases.
  * Use the in-memory dependencies for all use cases.
* Adapters that connect to external resources **must** be tested against real infrastructure (Testcontainers), even if it doesn't add coverage.
* Mockito is a last resort; prefer in-memory repositories and WireMock.

## Code Formatting

[Spotless](https://github.com/diffplug/spotless) with Palantir Java Format:

```bash
mvn spotless:apply     # format
mvn spotless:check     # verify (e.g. in CI)
```

IDE plugins: [palantir-java-format for IntelliJ](https://plugins.jetbrains.com/plugin/13180-palantir-java-format) (enable it per project in `Settings → palantir-java-format Settings`) or the [Eclipse plugin](https://github.com/palantir/palantir-java-format/tree/develop/eclipse_plugin). Keep a consistent code style from the beginning of the project.

## Spec-Driven Development with zenwave-sdd

The generator creates the structure: entities, services, events, mappers and test skeletons, and leaves the behavior as `TODO`s. To complete it with AI coding agents (Claude Code, Codex, Grok...) and GitHub Spec Kit, follow **[zenwave-sdd](https://github.com/ZenWave360/zenwave-sdd)**: installing the skills, configuring the project overlay, and the full workflow in the [zenwave-sdd manual](https://github.com/ZenWave360/zenwave-sdd/blob/main/MANUAL.md). For a worked example, see [arcadia-editions-modulith-service-java](https://github.com/arcadia-editions/arcadia-editions-modulith-service-java).

The rule: **models own structure.** If a behavior needs a field, event, command or state that the ZDL doesn't have, fix the ZDL in [orders-checkout-api](https://github.com/arcadia-editions/orders-checkout-api) and regenerate. Never hand-add it to code.

Happy Coding!! 🚀🚀🚀
