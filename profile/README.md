<div align="center">

<img src="assets/snodra.svg" alt="Snodra, a raven" width="132" />

# Snodra

**One messaging stack for services that speak events and gRPC.**

Commands, queries, events and sagas — routed by a stateless server, carried by Kafka or RabbitMQ
Streams, and stored in the databases you already run. No commercial messaging platform and no broker
in the request path.

[![Documentation](https://img.shields.io/badge/docs-snodra.damoreira.com-0B5FFF?logo=readthedocs&logoColor=white)](https://snodra.damoreira.com/docs/)
[![Server](https://img.shields.io/github/v/release/snodra/snodra-server?label=server&color=10B981)](https://github.com/snodra/snodra-server/releases)
[![Kotlin](https://img.shields.io/maven-central/v/com.damoreira.snodra/snodra-messaging?label=Kotlin&color=F43F7E)](https://central.sonatype.com/artifact/com.damoreira.snodra/snodra-messaging)
[![Rust](https://img.shields.io/crates/v/snodra-messaging?label=Rust&color=F74C00)](https://crates.io/crates/snodra-messaging)
[![Go](https://img.shields.io/github/v/tag/snodra/snodra-messaging-go?filter=v*&label=Go&color=00ADD8)](https://pkg.go.dev/github.com/snodra/snodra-messaging-go)
[![Python](https://img.shields.io/pypi/v/snodra-messaging?label=Python&color=3776AB)](https://pypi.org/project/snodra-messaging/)
[![TypeScript](https://img.shields.io/npm/v/snodra-messaging?label=TypeScript&color=3178C6)](https://www.npmjs.com/package/snodra-messaging)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/snodra/snodra-server/blob/main/LICENSE)

[Documentation](https://snodra.damoreira.com/docs/) ·
[Getting started](https://snodra.damoreira.com/docs/getting-started/) ·
[Core concepts](https://snodra.damoreira.com/docs/concepts/) ·
[Conformance](https://github.com/snodra/snodra-conformance)

</div>

---

## What is Snodra?

Snodra is a CQRS-style messaging stack for service fleets. A service sends a **command** or a
**query** and Snodra Server forwards it to a live handler of the type it targets; a service publishes
an **event** through its transactional outbox and every interested processor receives it. Services
can be written in different languages and still talk to each other: the wire protocol is the contract,
not the library.

```mermaid
flowchart LR
  S[sender] -->|command or query| HUB[Snodra Server]
  HUB -->|one live handler| H[handler]
  H -->|reply| S
  H -->|state + outbox| DB[(message store)]
  DB -->|relay| ES[(event store)]
  ES -->|event| P[event processors]
  P -->|commands| HUB
```

The server routes and holds nothing; events never pass through it. State and the outbox live in your
message store (MongoDB or SQL), events live in your event store (Kafka or RabbitMQ Streams), and the
libraries give every service the same delivery, retry and saga semantics.

## Why Snodra?

- **The broker is not in the request path.** Commands and queries are matched to a live handler and
  answered directly. Deadlines, retries, streaming queries and flow control are enforced by the router,
  once, instead of by every client.
- **Events without dual writes.** Every publish goes through the outbox of the message store in the
  same transaction as the state change. A relay publishes it; processors are idempotent by
  construction with processed-event markers in the same store.
- **Sagas built in.** Long-running processes with associations, deadlines and a relay that retries
  commands — no separate workflow engine to operate.
- **Your infrastructure, your choice.** Kafka (tested against Apache Kafka and Redpanda) or RabbitMQ Streams for
  events; MongoDB, PostgreSQL or MySQL for the outbox, markers, dead letters and saga state. One event store and one
  message store per service, selected by an add-on.
- **One protocol, many languages.** The Kotlin, Rust, Go, Python and TypeScript clients are interchangeable in
  front of the server and on the event store: commands and queries, events, processors and sagas, the same delivery,
  retry and saga semantics. The
  [conformance suite](https://github.com/snodra/snodra-conformance)
  proves it, check by check, against a real server and fake hubs.
- **Production pieces included.** Static token, OAuth2/OIDC JWT and mTLS authentication with per-service
  ACLs, multi-server routing without server-to-server traffic, OTLP metrics, health probes and a
  dashboard served from the same binary, with a live schema catalogue of the message contracts services declare.

## The suite

| Project | What it is | Stack | Get it |
|---|---|---|---|
| **[Snodra Server](https://github.com/snodra/snodra-server)** | The stateless gRPC router, dashboard and control plane | Rust, tonic | `docker run -p 7000:7000 -p 7001:7001 snodra/snodra-server:0.15.0` |
| **[snodra-messaging](https://github.com/snodra/snodra-messaging)** | Spring Boot starter: buses, handlers, outbox, sagas, testing kits | Kotlin, Spring Boot 4 | [`snodra-messaging`](https://central.sonatype.com/artifact/com.damoreira.snodra/snodra-messaging) |
| **[snodra-messaging-rs](https://github.com/snodra/snodra-messaging-rs)** | One builder for the hub client, event store, outbox and handlers, declaring message contracts to the server's schema catalogue | Rust | [`snodra-messaging`](https://crates.io/crates/snodra-messaging) |
| **[snodra-messaging-go](https://github.com/snodra/snodra-messaging-go)** | Go client: handlers, buses, outbox, sagas, testing kits, declaring message contracts to the server's schema catalogue | Go | [`snodra-messaging`](https://pkg.go.dev/github.com/snodra/snodra-messaging-go) |
| **[snodra-messaging-python](https://github.com/snodra/snodra-messaging-python)** | asyncio client: processors, control, dead letters, sagas, declaring message contracts to the server's schema catalogue | Python | [`snodra-messaging`](https://pypi.org/project/snodra-messaging/) |
| **[snodra-messaging-ts](https://github.com/snodra/snodra-messaging-ts)** | TypeScript client: handlers, buses, outbox, sagas, testing kits, with the four store add-ons, declaring message contracts to the server's schema catalogue | TypeScript, Node 24 | [`snodra-messaging`](https://www.npmjs.com/package/snodra-messaging) |
| **[snodra-event-browser](https://github.com/snodra/snodra-event-browser)** | Read-only event browser add-on for the dashboard | Rust | `docker run snodra/snodra-event-browser:0.5.0` |
| **[snodra-catalog](https://github.com/snodra/snodra-catalog)** | Schema catalogue add-on: contract history, compatibility policies, deprecation, retirement, accepting an intended breaking version, audit (administered from the server dashboard), a `check` command for CI and an `export` command that writes the live catalogue as JSON Schema files for client generators ([docs](https://snodra.damoreira.com/docs/tools/catalog/)) | Rust, PostgreSQL | [binaries](https://github.com/snodra/snodra-catalog/releases) |
| **[snodra-examples](https://github.com/snodra/snodra-examples)** | Five example services, one on each official library, in a local sandbox with two hubs, the event browser and catalogue add-ons, Kafka and a fake partner | Docker Compose | `make up` |
| **[snodra-conformance](https://github.com/snodra/snodra-conformance)** | The protocol conformance runner and reference service | Rust | `cargo run -p snodra-conformance` |
| **[snodra-site](https://github.com/snodra/snodra-site)** | The documentation portal behind `snodra.damoreira.com` | Astro Starlight | [snodra.damoreira.com](https://snodra.damoreira.com/docs/) |

## Quick start

Run the server. It keeps no state, so this is safe to start on any machine:

```sh
docker run --rm -p 7000:7000 -p 7001:7001 snodra/snodra-server:0.15.0
```

gRPC is on `7000` and the dashboard on <http://localhost:7001/ui/>. The server keeps a schema catalogue by default and
refuses a service that declares no contracts; every official library declares them (Kotlin from 0.8.0, Rust and Python
from 0.10.0, Go from 0.9.0; use the latest release of each), so there is nothing to switch off. A service on an earlier
release needs `-e SNODRA_SERVER_CATALOG=off` until you upgrade it. Services in different languages that serve one type
must declare the same checked-in schema for it ([Message contracts](https://snodra.damoreira.com/docs/library-authors/contracts/#services-in-different-languages)).
With no configuration the server
accepts anonymous clients; production settings, TLS and ACLs are in the
[server reference](https://snodra.damoreira.com/docs/server/).

Add the client that matches your service.

**Kotlin / Spring Boot**

```kotlin
dependencies {
    implementation("com.damoreira.snodra:snodra-messaging:0.15.+")
    implementation("com.damoreira.snodra:snodra-messaging-kafka:0.15.+")   // or -rabbitmq
    implementation("com.damoreira.snodra:snodra-messaging-mongo:0.15.+")   // or -jdbc
    testImplementation("com.damoreira.snodra:snodra-messaging-test:0.15.+")
}
```

**Rust**

```sh
cargo add snodra-messaging@0.18
cargo add snodra-messaging-kafka@0.18       # or snodra-messaging-rabbitmq
cargo add snodra-messaging-mongo@0.18       # or snodra-messaging-sqlx with a database feature
```

**Go**

```sh
go get github.com/snodra/snodra-messaging-go@v0.25.2
go get github.com/snodra/snodra-messaging-go/kafka@v0.25.2      # or /rabbitmq
go get github.com/snodra/snodra-messaging-go/mongo@v0.25.2      # or /sql
```

**Python**

```sh
pip install 'snodra-messaging~=0.23.2'
pip install 'snodra-messaging-kafka~=0.23.2'      # or snodra-messaging-rabbitmq
pip install 'snodra-messaging-mongo~=0.23.2'      # or snodra-messaging-sql
```

**TypeScript**

The TypeScript library is on npm, with commands and queries in every mode, events through the outbox, processors,
sagas, deadlines and idempotent external calls:

```sh
npm install snodra-messaging@0.6.1
npm install snodra-messaging-observability@0.6.1   # optional: OpenTelemetry

# one event store and one message store, chosen from:
npm install snodra-messaging-kafka@0.6.1      # Kafka event store
npm install snodra-messaging-rabbitmq@0.6.1   # RabbitMQ Streams event store
npm install snodra-messaging-sql@0.6.1        # PostgreSQL and MySQL message store
npm install snodra-messaging-mongo@0.6.1      # MongoDB message store
```

All six packages are at `0.6.1`; each add-on depends on `snodra-messaging@0.6.1`.

Then take the shortest path from a running server to a registered handler:
[Your first service](https://snodra.damoreira.com/docs/getting-started/first-service/). The
[installation guide](https://snodra.damoreira.com/docs/getting-started/installation/) has every artifact,
crate and database feature.

## One protocol, many languages

A Snodra service registers the command and query types it handles and opens one long-lived stream.
Any language can implement that protocol — the Kotlin, Rust, Go, Python and TypeScript libraries already
do: commands and queries through the hub, events through the outbox and the event stores, named processors
with their status, control, reset and replay, dead letters, and sagas, deadlines and idempotent external
calls. The
[conformance runner](https://github.com/snodra/snodra-conformance) proves the hub protocol against a real server
and fake hubs, with **PASS**, **FAIL**, **SKIPPED** and **NOT IMPLEMENTED** per check id; the
libraries' own event-store and message-store kits prove the stores, from the outbox and
processed-event markers through processors, control, reset/replay and dead letters to sagas, deadlines
and idempotent external calls (the TypeScript message stores pass all 30 checks on PostgreSQL,
MySQL and MongoDB), and the cross-language interop
harness continues one saga across languages on shared stores and reads one event store from every
language, the TypeScript probe included. A client that passes the checks of the level it claims is a first-class member of the suite,
whichever language it is written in.

## Documentation

| Section | What you will find |
|---|---|
| [Getting started](https://snodra.damoreira.com/docs/getting-started/) | Install the server and a client, then send a first command |
| [Core concepts](https://snodra.damoreira.com/docs/concepts/) | CQRS, commands, queries, events, sagas, processors and consistency |
| [Server](https://snodra.damoreira.com/docs/server/) | Routing, authentication, settings, dashboard, schema catalogue, topology, processor control, protocol |
| [Kotlin library](https://snodra.damoreira.com/docs/messaging/kotlin/) | Quick start, configuration, API, testing and modules |
| [Rust library](https://snodra.damoreira.com/docs/messaging/rust/) | Quick start, configuration, API, testing and add-ons |
| [Go library](https://snodra.damoreira.com/docs/messaging/go/) | Quick start, configuration, API, testing and add-ons |
| [Python library](https://snodra.damoreira.com/docs/messaging/python/) | Quick start, configuration, API, testing and add-ons |
| [TypeScript library](https://snodra.damoreira.com/docs/messaging/typescript/) | Quick start, configuration, API, testing and add-ons |
| [Add-ons](https://snodra.damoreira.com/docs/add-ons/) | Kafka, RabbitMQ Streams, MongoDB and SQL stores; the Kafka add-ons are [tested against Apache Kafka and Redpanda](https://snodra.damoreira.com/docs/add-ons/kafka-compatible-brokers/) |
| [Operations](https://snodra.damoreira.com/docs/operations/) | Upgrades, deployment and observability |
| [Examples](https://snodra.damoreira.com/docs/examples/) | A working multi-service system with the sandbox |
| [Integrations](https://snodra.damoreira.com/docs/integrations/) | Partner systems and external sources |

## Contributing

Issues and pull requests are welcome in every repository.

- **Documentation** lives in [snodra-site](https://github.com/snodra/snodra-site); read its
  [contribution guide](https://github.com/snodra/snodra-site/blob/main/CONTRIBUTING.md) before opening
  a pull request.
- **Code** follows the repository it belongs to: branch from `main`, use conventional commits, and let
  the CI (format, clippy, tests, proto sync) pass before review.
- **Licence.** Everything here is [Apache-2.0](https://github.com/snodra/snodra-server/blob/main/LICENSE);
  by contributing you agree that your contribution is licensed under the same terms.

<p align="center">
  <sub>Snodra — commands, queries, events and sagas, without the platform in the middle.</sub>
</p>
