# PokéScout

PokéScout helps competitive Pokémon TCG players research an opponent's public tournament history before a match. It brings together public results from Limitless TCG's Labs and main sites and keeps the evidence visible when records may overlap.

## Implemented

- Bounded CLI imports preserve source identifiers, URLs, retrieval timestamps and coverage metadata in PostgreSQL. The workflow supports previews, cached HTML and bounded decklist reconciliation.
- Player search normalizes case, spacing and accents. Conservative identity review surfaces candidates with supporting evidence. Matching names alone do not trigger a merge.
- A read-only Fastify API serves player search, tournament history, decklists, historical archetype summaries and identity comparison evidence. A mobile-friendly React interface exposes these workflows.
- Source adapters handle data collection. Application services handle reconciliation and querying. The API serves persisted data through Prisma.

## Data coverage

The [7 November 2026 import report](docs/recent-tournaments-2026-11.md) records **8,392 new source results** across 12 tournament/division records for Nice, Puebla and Gdańsk. That update added 7,271 Labs standings rows and 1,121 selected main-site results to the local database. Earlier imports are outside these figures.

One tournament appearance can have multiple source records. Candidate links and combined history groups reflect evidence of overlap, and the system does not assert a confirmed participation count. Some sources publish full standings and others publish selected results. Decklist coverage varies by source and import budget. The application reports historical archetypes. Current-deck predictions and authentication are outside the implemented scope.

## Stack and local setup

Node.js 22.20+, pnpm 11.25, TypeScript, Fastify, React, Vite, Prisma and PostgreSQL. Start Docker Desktop's Linux engine, then run these commands from the repository root:

```bash
pnpm install
cp .env.example .env
# Set matching local credentials in POSTGRES_PASSWORD and DATABASE_URL.
pnpm db:up
pnpm db:migrate
pnpm api:start
```

In a second terminal run `pnpm web:dev` and open `http://127.0.0.1:5173`. The local API defaults to port 3001 and PostgreSQL to 55432. A fresh database has no tournament history. The [operations guide](docs/operations.md) explains the opt-in imports and offline ingestion proof.

## Quality and status

`pnpm test` covers fixture parsers, identity matching, application services and API contracts. Run `pnpm typecheck` and `pnpm web:build` for the TypeScript and frontend checks. `pnpm test:web` runs fixture-backed Playwright tests with a local browser. `pnpm test:db` requires a dedicated test database configuration.

The historical scouting workflow covers desktop and mobile web. Coverage reflects available public sources and the local import selection. Verify hosted data and routing before presenting a live demo.

- [Operations and milestone walkthrough](docs/operations.md)
- [Architecture](docs/architecture.md), [domain model](docs/domain-model.md) and [data sources](docs/data-sources.md)
- [Catalog coverage and import procedure](docs/catalog-expansion.md) and [combined history](docs/combined-history.md)

## Portfolio evidence

PORT-01 recorded 69 offline and 36 fixture browser tests passing. PORT-02 recorded 43 integration tests passing on isolated PostgreSQL. A November import report records 8,392 new source rows across 12 event/division records. The totals count published rows and can include overlaps.

Imported coverage depends on the source and selections. Decklists can be missing, public source records can overlap, and published archetypes describe historical entries.

[Read the case study and screenshot inventory](docs/portfolio-case-study.md).

![Mobile player search with synthetic matches](docs/portfolio-assets/mobile-search.png)

## Portfolio architecture

```mermaid
flowchart LR
  Sources[Limitless Labs and main site] --> Adapters[Bounded source adapters and cache]
  Adapters --> CLI[Ingestion and reconciliation CLI]
  CLI --> DB[(PostgreSQL via Prisma)]
  UI[React and Vite mobile UI] --> API[Read-only Fastify API and Zod]
  API --> Query[History, evidence and scouting services]
  Query --> DB
  Fixtures[Sanitized parser and synthetic UI fixtures] --> Checks[Offline, browser and isolated database checks]
  Checks --> Adapters
  Checks --> UI
```
