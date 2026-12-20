# acme-platform

Shared infrastructure for the Acme demo landscape around
[identity-provider](https://github.com/ffetih/identity-provider): today one Kafka broker for every
Acme app.

```
                         acme-platform  (this repo)
                         ┌──────────────────────────────────┐
                         │ kafka (KRaft)    kafka-ui (:8089) │   network "acme"
                         └──────────────▲───────────────────┘
          ecommerce.orders │            │ ecommerce.orders
 acme-ecommerce ───────────┘            └──────────── acme-logistic (shipment-service)
 (modulith, own Postgres)                              (microservices, own Postgres each)
```

## What lives where

| Here (platform) | In each app |
|---|---|
| the broker, its listeners and settings | the topics it **owns**, created in code (`NewTopic`) |
| the network `acme` | its database (database per service) |
| tools: Kafbat UI | its consumer groups and dead-letter topics |

A topic belongs to the service that publishes to it: acme-ecommerce creates `ecommerce.orders`,
shipment-service creates `shipment-service.dlt`. The broker refuses to create topics on first use
(`auto.create.topics.enable=false`), so a typo in a topic name fails loudly instead of quietly
making a new topic.

## Run

```bash
docker compose up -d                  # Kafka on localhost:9092 (apps on the host), kafka:19092 (containers)
docker compose --profile ui up -d     # plus Kafbat UI on http://localhost:8089
docker compose ps                     # kafka … (healthy)
```

Start this before any Acme app. Then, in each app, `docker compose up -d` starts its database,
and `docker compose --profile app up -d` its containers, which join the network `acme`.

Guide: [docs/kafka.adoc](docs/kafka.adoc).
