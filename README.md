# acme-platform

[![ci](https://github.com/ffetih/acme-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/ffetih/acme-platform/actions/workflows/ci.yml)

The shared infrastructure of the **Acme** landscape (today one Kafka broker), and the map of
that landscape: what each repository is, how they connect, and how to start them all.

## The Acme landscape

**Acme** is a demo tenant of [identity-provider](https://github.com/ffetih/identity-provider), an
IAM provider rented to other companies. Acme sells software to its own customers (**DNN Foods**,
**NST Beverages**) and to their dealers all over Türkiye. A dealer's username says who it is:
`dnn-34-0012` is dealer 12 of DNN in province 34 (İstanbul). Every Acme app is a separate
repository, logs in through identity-provider, and talks to the others only through Kafka.

```
                      identity-provider    http://id.localtest.me:8080
                      Keycloak behind a facade, on k3d, delivered by Argo CD
                                │  one login for every app (tenant "acme")
       ┌────────────────────┬───┴────────────────┬────────────────────┐
  acme-portal          acme-ecommerce       acme-logistic        acme-reporting
  portal :8083         modulith :8085       shipment-service     Grafana :3300
  orders-api :8082     catalog · ordering   :8086                metrics-api :8084
                       · invoicing                 ▲
                            │ OrderPlaced           │ consumes
                            ▼ (outbox)              │
       ═══════════ acme-platform: Kafka   topic ecommerce.orders ═══════════   Kafbat UI :8089
```

| Repository | What it is | What it shows | CI |
|---|---|---|---|
| [identity-provider](https://github.com/ffetih/identity-provider) | IAM facade over Keycloak, multi-tenant | Tenant and Operator APIs, isolation between tenants, k3d with Argo CD (GitOps), metrics, logs and traces, a docs site | [![ci](https://github.com/ffetih/identity-provider/actions/workflows/ci.yml/badge.svg)](https://github.com/ffetih/identity-provider/actions/workflows/ci.yml) |
| [acme-portal](https://github.com/ffetih/acme-portal) | The first tenant app | OIDC login with a confidential client, a resource server, user admin through the Tenant API | [![ci](https://github.com/ffetih/acme-portal/actions/workflows/ci.yml/badge.svg)](https://github.com/ffetih/acme-portal/actions/workflows/ci.yml) |
| [acme-reporting](https://github.com/ffetih/acme-reporting) | Grafana for customers and dealers | SSO with Generic OAuth, an org per customer with Postgres row-level security, a dealer wall through token forwarding (metrics-api) | [![ci](https://github.com/ffetih/acme-reporting/actions/workflows/ci.yml/badge.svg)](https://github.com/ffetih/acme-reporting/actions/workflows/ci.yml) |
| [acme-ecommerce](https://github.com/ffetih/acme-ecommerce) | B2B ordering, a Spring Modulith | Checked module boundaries, the transactional outbox, Swagger UI with PKCE, events to Kafka | [![ci](https://github.com/ffetih/acme-ecommerce/actions/workflows/ci.yml/badge.svg)](https://github.com/ffetih/acme-ecommerce/actions/workflows/ci.yml) |
| [acme-logistic](https://github.com/ffetih/acme-logistic) | Logistics, microservices | An idempotent Kafka consumer, retries and a dead-letter topic, a database per service | [![ci](https://github.com/ffetih/acme-logistic/actions/workflows/ci.yml/badge.svg)](https://github.com/ffetih/acme-logistic/actions/workflows/ci.yml) |
| acme-platform (here) | Shared infrastructure | One Kafka for everyone, topic ownership, Kafbat UI | see above |

### One order, end to end

1. Dealer `dnn-34-0012` signs in to acme-ecommerce's Swagger UI: Authorization Code with PKCE,
   on identity-provider's login page for tenant acme.
2. `POST /v1/orders`: the order and its `OrderPlaced` event are stored in **one transaction**
   (the outbox, `event_publication`).
3. After the commit, the `invoicing` module issues the invoice, in-process.
4. The outbox publishes `OrderPlaced` to Kafka, topic `ecommerce.orders`, keyed by the order id.
   Kafka down? The order still succeeds; the event waits in the outbox and goes out later.
5. acme-logistic's shipment-service reads it, plans **one** shipment however often the event
   arrives, and promises delivery the next day in İstanbul, two days elsewhere.
6. *(next)* acme-reporting's loader turns orders and shipments into the dealer's Grafana figures.

### The same people everywhere

All apps share tenant `acme` and its users. Each app has its own roles, named
`<app>.<customer>`, so a dealer can be allowed to order without seeing reports:

| User | Roles | Can |
|---|---|---|
| `dnn-34-0012`, `dnn-06-0003` | `reporting.dnn`, `ecommerce.dnn` | see DNN's dealer dashboards, order from DNN's catalogue |
| `nst-35-0004`, `nst-01-0002` | `reporting.nst`, `ecommerce.nst` | the same for NST |
| `ops-editor` | `reporting.editor`, `ecommerce.dnn` | Acme staff: edit dashboards. Not a dealer, so ordering is a 403 even with the role |

The dealer always comes from the access token, never from the request.

### Start everything

In this order, each from its own directory (WSL):

| # | Repository | Command | Then |
|---|---|---|---|
| 1 | identity-provider | its k3d cluster ([deploy/README](https://github.com/ffetih/identity-provider/blob/main/deploy/README.md)) | http://id.localtest.me:8080 |
| 2 | acme-platform | `docker compose --profile ui up -d` | Kafka `localhost:9092`, Kafbat UI http://localhost:8089 |
| 3 | acme-ecommerce | `docker compose up -d && ./mvnw spring-boot:run` | http://localhost:8085/swagger-ui.html |
| 4 | acme-logistic | `docker compose up -d && ./mvnw -pl shipment-service spring-boot:run` | http://localhost:8086/actuator/health |
| 5 | acme-reporting | `docker compose up -d` | http://localhost:3300 |
| – | acme-portal | see its README | http://localhost:8083 |

Once per app, a setup script registers its client, roles and users through the Tenant API:
`acme-portal/setup.sh`, `acme-reporting/scripts/setup-sso.sh`,
`acme-ecommerce/scripts/setup-identity.sh`.

### Ports

| Port | What |
|---|---|
| 8080 | identity-provider (k3d Traefik) |
| 8082, 8083 | acme-portal: orders-api, portal |
| 3300, 8084 | acme-reporting: Grafana, metrics-api |
| 8085 | acme-ecommerce |
| 8086 | acme-logistic: shipment-service |
| 8089 | Kafbat UI |
| 9092 | Kafka (from the host) |
| 5433, 5434, 5435 | Postgres: reporting, ecommerce, shipment (one per app or service) |

### Next

* acme-logistic Sprint 2: dealers see their shipments in Swagger UI; `ShipmentPlanned` from
  shipment-service's own outbox.
* acme-reporting: a loader that builds the dealer figures from `ecommerce.orders` and the
  shipment events.
* Everything on k3d, with Kafka through the Strimzi operator, delivered by Argo CD.

## This repository

### What lives where

| Here (platform) | In each app |
|---|---|
| the broker, its listeners and settings | the topics it **owns**, created in code (`NewTopic`) |
| the network `acme` | its database (database per service) |
| tools: Kafbat UI | its consumer groups and dead-letter topics |

A topic belongs to the service that publishes to it: acme-ecommerce creates `ecommerce.orders`,
shipment-service creates `shipment-service.dlt`. The broker refuses to create topics on first use
(`auto.create.topics.enable=false`), so a typo in a topic name fails loudly instead of quietly
making a new topic.

### Run

```bash
docker compose up -d                  # Kafka on localhost:9092 (apps on the host), kafka:19092 (containers)
docker compose --profile ui up -d     # plus Kafbat UI on http://localhost:8089
docker compose ps                     # kafka … (healthy)
```

Start this before any Acme app. Then, in each app, `docker compose up -d` starts its database,
and `docker compose --profile app up -d` its containers, which join the network `acme`.

Guide: [docs/kafka.adoc](docs/kafka.adoc).
