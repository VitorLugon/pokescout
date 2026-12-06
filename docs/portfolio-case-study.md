# PokéScout portfolio case study

## Project overview

PokéScout demonstrates public tournament ingestion, source provenance, and mobile historical scouting.

## Problem addressed

A tournament participant may appear in multiple publications. Results, divisions and historical decklists also vary by source.

## Implemented solution

A read-only Fastify API and mobile React interface expose tournament lookup, historical archetypes, and source comparison. Bounded ingestion tools persist results and evidence from Limitless Labs and the main site.

## Technology stack

TypeScript, React, Vite, Fastify, Zod, Prisma, PostgreSQL, pnpm and Playwright.

## Architecture

CLI-driven ingestion is separate from the read path. Source adapters normalize records while preserving original publication metadata. See the [implementation diagram](../README.md#portfolio-architecture).

## Key engineering decisions

Keep potentially overlapping source records inspectable. Prefer documented provenance, validated filters, and explicit unknown values over automatic identity merges.

## Technical challenges

Reconcile inconsistent published identifiers and coverage while preserving historical context, review evidence, and accurate denominators.

## Verified results

PORT-01 recorded 69 offline and 36 fixture browser tests passing. PORT-02 recorded 43 integration tests passing on isolated PostgreSQL. A November import report records 8,392 new source rows across 12 event/division records. The totals count published rows and can include overlaps.

## Testing and reliability

Fixture-backed parser and API tests, Playwright viewport coverage, and a database suite exercise separate layers. Demo screenshots use deterministic API fixtures with a live front end.

## Screenshots

Screenshots show the running React app with synthetic responses from existing Playwright fixtures. Historical rows and comparisons are illustrative.

- [Mobile player search with synthetic matches](portfolio-assets/mobile-search.png)

- [Historical results for a synthetic player](portfolio-assets/player-history.png)

- [Historical archetype filters on mobile](portfolio-assets/archetype-filters.png)

- [Candidate identity comparison with fixture data](portfolio-assets/identity-comparison.png)

- [Two published source representations in the duplicate evidence view](portfolio-assets/overlapping-provenance.png)

## Known limitations

Imported coverage depends on the source and selections. Decklists can be missing, public source records can overlap, and published archetypes describe historical entries.

## Future improvements

Make the database test target explicit throughout setup and cleanup, review fixture minimization, and verify a hosted demo independently.
