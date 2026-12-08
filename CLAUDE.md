# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A learning project: an e-commerce backend made of Spring Boot 4.1.2 / Java 21 microservices (`auth`, `customer`,
`product`, `inventory`, `order`, plus the on-demand seeder `generate-master-data`). They all share one PostgreSQL 18
instance, and each service has its own database. There is **no parent POM and no shared library**: every service
folder is a separate Maven project with its own `mvnw`. Packages are `com.mc.oletrex.<service>`.

Ports: order 8081, product 8082, inventory 8083, master-data 8084, customer 8085, auth 8086, postgres 5432.

## Commands

Run Maven from inside a service folder, never from the repo root:

```bash
cd order && ./mvnw test                                        # all tests of one service
cd order && ./mvnw test -Dtest=OrderControllerSecurityTest     # one test class
cd order && ./mvnw test -Dtest='OrderControllerSecurityTest#adminCannotCreateOrder'   # one method
cd order && ./mvnw spring-boot:run                             # run locally (needs postgres up)
cd order && ./mvnw -DskipTests package                         # build the jar
```

The `*ApplicationTests.contextLoads` tests are full `@SpringBootTest`s and need PostgreSQL on localhost:5432
(`docker compose up -d postgres`). Every other test is a `@WebMvcTest` slice or a plain Mockito test and runs
without a database. There is no linter or formatter set up.

Docker (from the repo root):

```bash
docker compose up -d --build                                   # whole stack
docker compose up -d postgres                                  # DB only, for running services from the IDE
docker compose up -d --build order                             # rebuild one service after a change
docker compose --profile seed up -d --build generate-master-data   # seed locations/products/inventory/300 customers
docker compose logs -f order
```

The Compose project name is pinned to `learn-microservices` (volume `learn-microservices_postgres-data`).
`docker/postgres/init.sql` runs only on an empty volume, so on an existing database a new service's database
has to be created by hand (see `.env.example`).

## Architecture

### Authentication: RS256 JWT, verified locally
- `auth` is the only token issuer. `token/SigningKeys` loads the newest RSA key from `auth_db`, or generates and
  stores one, so tokens stay valid across restarts. `token/JwtIssuer` signs tokens, and `JwksController`
  publishes the public key at `/.well-known/jwks.json`.
- Every service is an OAuth2 resource server with the same set of classes, **copied into each service**:
  `security/SecurityConfig`, `security/JwtRolesConverter` (maps the `roles` claim to `ROLE_*` authorities;
  the principal name is `sub`) and `security/ProblemDetailAuthHandlers` (401/403 as ProblemDetail). The
  `JwtDecoder` is lazy: it fetches the JWKS on the first request, so a service starts even when `auth` is
  down. Tokens are checked for the `security.jwt.issuer` (env `AUTH_ISSUER`) and the RS256 algorithm.
- **A change to one service's copy usually needs the same change in all the others.** Check every service.
- Authorization rules live in each `SecurityConfig` (URL matchers). The full permission table is in
  `README.md` and in `docs/superpowers/specs/2026-11-26-customer-and-auth-design.md`.
- Claims: `roles` (`USER` | `ADMIN` | `SERVICE`), and `customerId` on USER tokens. `order` and `customer` read
  the customer **only** from the token (`security/CurrentUser`), never from the request body. A USER asking
  for another customer's order gets **404**, not 403.

### Service-to-service calls
- A caller gets a SERVICE token with `POST /api/auth/token` (client id + secret, e.g. `order-service` /
  `ORDER_SERVICE_SECRET`). `client/ServiceTokenProvider` caches it and refreshes it 60 s before it expires;
  `client/ServiceTokenInterceptor` adds it to outgoing `RestClient` calls. This lives in `order` and
  `inventory`. `auth` also calls `customer` as `auth-service`.
- Some endpoints accept only one named service, through `serviceNamed("<client-id>")` in `SecurityConfig`:
  `POST /api/inventory/deductions` is for `order-service` only; `POST`/`DELETE /api/customers` are for
  `auth-service` only.
- `generate-master-data` doesn't use service tokens. It logs in as the bootstrap admin (`AdminTokenProvider`)
  and seeds the data through the public APIs, not straight into the databases.

### Key flows
- **Registration** (`auth/service/impl/AccountServiceImpl`) touches two databases without a distributed
  transaction. It creates a disabled account, then the customer (via the `customer` service), then links them
  and enables the account. Each failure is undone by hand: the customer is deleted or the account removed. The
  rare case where the undo also fails is covered at the top of `.env.example`.
- **Order placement** (`order/service/impl/OrderServiceImpl.createOrder`) deliberately runs with
  `Propagation.NOT_SUPPORTED`. It saves a `PLACED` order, takes prices from `product` (the client never sends a
  price), asks `inventory` to deduct stock, and then saves the order as `CONFIRMED`, or as `CANCELLED` with a
  `statusReason`. The response is 201 when confirmed, 422 when a business rule rejects the order, and 503 when a
  downstream service is unreachable.
- **Stock deduction** (`inventory`) runs in one transaction. `lockAllBySkuCodeIn` takes the rows with
  `PESSIMISTIC_WRITE` in (SKU, location) order to avoid deadlocks, and the whole order must be filled from a
  **single location** (`NoSingleLocationException` otherwise).
- **Admin bootstrap**: `auth/service/AdminBootstrap` creates `ADMIN_EMAIL` on first start. Changing
  `ADMIN_PASSWORD` later does nothing unless `ADMIN_RESET_PASSWORD=true`. `DefaultSecretsCheck` logs a warning
  for every secret still at its dev default.

### Conventions used across the services
- Layout in each service: `controller` / `service` (interface) + `service/impl` / `repository` / `model`
  (JPA entities, Lombok) / `dto` (Java records with Bean Validation) / `exception`
  (`GlobalExceptionHandler` → `ProblemDetail`) / `client` (outbound `RestClient`s) / `config` (OpenAPI).
- List endpoints use **cursor pagination**: `?limit=` (1–100, default 20) and `&cursor=`, returning
  `CursorPage(items, nextCursor, hasMore)`. The cursor encodes the last row seen (`IdCursor`; `ProductCursor` in product), and one extra
  row is fetched to work out `hasMore`.
- The schema comes from Hibernate `ddl-auto=update`; there is no Flyway or Liquibase. Column changes on existing
  tables may need a manual reset, documented in `.env.example`.
- `spring.jpa.open-in-view=false`: load relations inside the service transaction (see `getOrders`, which uses
  2 queries per page).
- Settings come from `application.properties` as `${ENV_VAR:localhost-default}`. Compose overrides them with
  container host names. A new setting needs adding in three places: `application.properties`,
  `docker-compose.yml` and `.env.example`.
- Security tests: `@WebMvcTest(Controller.class)` with
  `@Import({SecurityConfig.class, JwtRolesConverter.class, ProblemDetailAuthHandlers.class})`, the service
  mocked with `@MockitoBean`, and tokens from the test-side `security/TestTokens` helper
  (`TestTokens.user(42)`, `.admin()`, `.service()`). No running `auth` is needed.

## Repo conventions

- **`scrap/` is gitignored.** Put every learning or explanatory artifact there: diagrams (.drawio), concept
  visualization HTML, `.md` explainers and comparisons. `docs/` is only for real project docs: the design spec
  and implementation plan under `docs/superpowers/`.
- When you add or change an endpoint, update `hoppscotch/oletrex-collection.json`. Its requests run top to
  bottom as a flow and pass tokens along through variables.
- `.env.example` is the source of truth for configuration and holds the deployment runbook. Keep it in step
  with `docker-compose.yml`.
