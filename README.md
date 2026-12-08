# Oletrex-ecommerce

A learning project: an e-commerce backend built as Spring Boot microservices. Each service owns its own
PostgreSQL database and checks JWTs itself. The whole stack runs with Docker Compose.

- **Java 21**, **Spring Boot 4.1.2**, Spring Security (OAuth2 resource server), Spring Data JPA
- **PostgreSQL 18**, one database for each service
- **RS256 JWTs**: `auth` signs tokens and publishes its public key (JWKS); every other service checks tokens locally
- **springdoc OpenAPI** / Swagger UI on every service; errors come back as RFC 9457 `ProblemDetail`
- Per-container CPU and memory limits, sized for a 4-core / 8 GB machine

## Architecture

```
                         ┌──────────────┐
           login/register│     auth     │ JWKS (public key)
  client ───────────────▶│    :8086     │◀──────────── every service checks tokens locally
     │                   └──────┬───────┘
     │ Bearer JWT               │ create/delete customer (service token)
     │                          ▼
     │                   ┌──────────────┐
     ├──────────────────▶│   customer   │
     │                   │    :8085     │
     │                   └──────────────┘
     │                   ┌──────────────┐   price lookup   ┌──────────────┐
     ├──────────────────▶│    order     │─────────────────▶│   product    │
     │                   │    :8081     │                  │    :8082     │
     │                   └──────┬───────┘                  └──────▲───────┘
     │                          │ stock deduction                 │ SKU check
     │                          ▼                                 │
     │                   ┌──────────────┐                         │
     └──────────────────▶│  inventory   │─────────────────────────┘
                         │    :8083     │
                         └──────────────┘
      generate-master-data :8084 (on demand): seeds everything through the APIs above
```

Every service runs on one PostgreSQL instance and has its own database
(`auth_db`, `customer_db`, `product_db`, `inventory_db`, `order_db`).

## Services

| Service | Port | Base path | What it does |
|---|---|---|---|
| [`auth`](auth) | 8086 | `/api/auth`, `/api/auth/users` | Registration, login, JWT issuing, `/.well-known/jwks.json`, service tokens, admin user management (role, enable/disable). Creates the first admin on startup. |
| [`customer`](customer) | 8085 | `/api/customers` | One profile per user: name, email, phone, one delivery address. Users read and update their own profile at `/me`. |
| [`product`](product) | 8082 | `/api/products` | Product catalogue keyed by `skuCode`, with details, attributes and images. |
| [`inventory`](inventory) | 8083 | `/api/inventory`, `/api/locations` | Stock for each warehouse or store location, plus the stock-deduction endpoint used by `order`. |
| [`order`](order) | 8081 | `/api/orders` | Places orders with shipping and billing addresses. Prices come from `product`; stock is deducted in `inventory`. |
| [`generate-master-data`](generate-master-data) | 8084 | `/api/master-data` | Started on demand. Loads the CSVs in `src/main/resources/master-data` (locations, products, inventory and 300 customers) through the other services' APIs. |

List endpoints use cursor pagination: `?limit=20&cursor=<nextCursor>`, with a maximum `limit` of 100.

## Security model

Roles: **`USER`** (a registered customer), **`ADMIN`** (a business admin) and **`SERVICE`** (another service).

- Registering an account also creates its customer profile. If either step fails, `auth` undoes the other
  one. In the rare case that the undo fails too, the account is left disabled; `.env.example` explains how to
  clean it up.
- A token carries the user's role and, for a `USER`, their `customerId`. `order` takes the customer from the
  token, never from the request body.
- To call another service, `order`, `inventory` and `auth` first get a short-lived service token. `order`
  and `inventory` get it from `POST /api/auth/token` with their secret. Some endpoints accept only one named
  caller, for example `POST /api/inventory/deductions` accepts only `order-service`.

| Endpoint | USER | ADMIN | SERVICE |
|---|---|---|---|
| `POST /api/auth/register`, `/login`, `/token`, `GET /.well-known/jwks.json` | public | public | public |
| `/api/auth/users/**` | ❌ | ✅ | ❌ |
| `GET/PUT /api/customers/me` | ✅ own | ❌ | ❌ |
| `GET /api/customers`, `/api/customers/{id}` | ❌ | ✅ | ❌ |
| `POST /api/customers`, `DELETE /api/customers/{id}` | ❌ | ❌ | `auth-service` only |
| `GET /api/products/**` | ✅ | ✅ | ✅ |
| `POST/PUT/DELETE /api/products/**` | ❌ | ✅ | ❌ |
| `/api/inventory/**`, `/api/locations/**` | ❌ | ✅ | ❌ |
| `POST /api/inventory/deductions` | ❌ | ❌ | `order-service` only |
| `POST /api/orders` | ✅ | ❌ | ❌ |
| `GET /api/orders`, `/api/orders/{orderNumber}` | ✅ own only | ✅ all | ❌ |
| `DELETE /api/orders/{orderNumber}` | ❌ | ✅ | ❌ |
| `/api/master-data/**` | ❌ | ✅ | ❌ |

A user who asks for someone else's order gets **404**, not 403, so they can't probe for order numbers.
Customers can't be deleted through the API (except by `auth` while rolling back a failed registration),
because orders refer to them.

## Getting started

### Prerequisites

- Docker with Compose v2
- JDK 21, only if you want to run or test services outside Docker (each service has its own Maven wrapper)

### Run the whole stack

```bash
cp .env.example .env          # optional locally; required (with real secrets) on a server
docker compose up -d --build
docker compose ps             # wait until the services are healthy (they can take up to ~90 s)
```

### Seed test data (optional)

```bash
docker compose --profile seed up -d --build generate-master-data
```

This loads locations, products and inventory and registers 300 customers
(`customer001@example.com` … `customer300@example.com`). All of them share the password in
`MASTERDATA_CUSTOMER_PASSWORD`. The container stays up afterwards, so an admin can run seeding again with
`POST http://localhost:8084/api/master-data/populate`.

### Try it

```bash
# Log in as the bootstrap admin (dev defaults from .env.example)
ADMIN=$(curl -s localhost:8086/api/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"admin@oletrex.local","password":"Admin123!"}' | jq -r .accessToken)

# Register a customer; the response carries a USER token
TOKEN=$(curl -s localhost:8086/api/auth/register -H 'Content-Type: application/json' -d '{
  "email":"jane@example.com","password":"Secret123!","name":"Jane Doe","phone":"+1 555 0100",
  "deliveryAddress":{"line1":"1 Main St","city":"Springfield","postalCode":"12345","country":"US"}
}' | jq -r .accessToken)

# Browse products and place an order (needs seeded data)
curl -s localhost:8082/api/products?limit=5 -H "Authorization: Bearer $TOKEN" | jq
curl -s localhost:8081/api/orders -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{
  "shippingAddress":{"line1":"1 Main St","city":"Springfield","postalCode":"12345","country":"US"},
  "billingAddress": {"line1":"1 Main St","city":"Springfield","postalCode":"12345","country":"US"},
  "lineItems":[{"skuCode":"LAP-00001","quantity":1}]
}' | jq

# See all orders as admin
curl -s localhost:8081/api/orders -H "Authorization: Bearer $ADMIN" | jq
```

For the full flow, import [`hoppscotch/oletrex-collection.json`](hoppscotch/oletrex-collection.json) into
[Hoppscotch](https://hoppscotch.io). Its requests run top to bottom and save the tokens they get as
variables.

### API docs

Each service serves Swagger UI at `http://localhost:<port>/swagger-ui.html` and the OpenAPI document at
`/v3/api-docs`. Health checks are at `/actuator/health`.

### Run a service from the IDE

Start only the database with `docker compose up -d postgres`, then run any service's `*Application` class
or `./mvnw spring-boot:run` in its folder. The defaults in each `application.properties` point at
`localhost`. Start `auth` first, because the other services fetch its JWKS.

### Tests

```bash
cd order && ./mvnw test       # likewise for auth, customer, product, inventory, generate-master-data
```

The tests focus on security: who may call which endpoint, ownership rules, service-token handling,
registration rollback and token issuing.

## Configuration

Compose reads every setting from `.env`. Each variable has a dev default, so a fresh clone runs without a
`.env` file. [`.env.example`](.env.example) documents every variable, including:

| Group | Variables |
|---|---|
| Database | `POSTGRES_USER`, `POSTGRES_PASSWORD` |
| Auth | `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ADMIN_RESET_PASSWORD`, `ORDER_SERVICE_SECRET`, `INVENTORY_SERVICE_SECRET`, `JWT_TTL` (default `1h`), `AUTH_ISSUER` |
| Seeding | `MASTERDATA_CUSTOMER_PASSWORD` |
| Ports | `POSTGRES_PORT`, `AUTH_PORT`, `CUSTOMER_PORT`, `PRODUCT_PORT`, `INVENTORY_PORT`, `ORDER_PORT`, `MASTERDATA_PORT` |
| Limits | `<SERVICE>_CPUS`, `<SERVICE>_MEMORY` (the JVM heap is 75% of the memory limit) |

> **Change every secret before deploying anywhere reachable.** `auth` logs a warning for each secret still
> at its dev default. The admin password is stored on first start; to apply a new `ADMIN_PASSWORD` later,
> start once with `ADMIN_RESET_PASSWORD=true`.

## Deploying to a server

The step-by-step runbook is at the top of [`.env.example`](.env.example). In short:

1. Set strong secrets in `.env` **before** the first `up` (don't use the `$` character).
2. On a database that already exists, create `customer_db` and `auth_db` by hand. `init.sql` runs only on an
   empty volume.
3. `docker compose up -d --build`.
4. Don't seed a public server unless `MASTERDATA_CUSTOMER_PASSWORD` is strong.

Schemas are managed by Hibernate (`ddl-auto=update`); there are no migration tools.

## Common commands

```bash
docker compose up -d --build          # start or rebuild everything
docker compose up -d postgres         # database only
docker compose logs -f order          # follow one service's logs
docker stats                          # live CPU / memory use against the limits
docker compose down                   # stop (add -v to also wipe the database)
```

The Compose project name is fixed as `learn-microservices`, so the network and the `postgres-data` volume
keep their names even if you rename the checkout folder.

## Repository layout

```
auth/  customer/  product/  inventory/  order/  generate-master-data/   one Maven project per service
docker/postgres/init.sql      creates one database per service on first start
docker-compose.yml            the whole stack, with resource limits
.env.example                  every setting + deployment runbook
hoppscotch/                   API collection
docs/                         design spec, implementation plan, diagrams
```

## Known limits

Not built yet: refresh tokens, logout or token revocation, password reset, email verification, signing-key
rotation, an API gateway and CORS for a browser frontend. See the design spec in
[`docs/superpowers/specs`](docs/superpowers/specs) for the reasons behind these choices.

## License

[Apache License 2.0](LICENSE)
