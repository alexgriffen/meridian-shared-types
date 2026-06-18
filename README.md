# meridian-shared-types

> Part of the [Meridian](https://github.com/alexgriffen/meridian) billing & revenue platform — split out as its own repository.

Cross-service TypeScript types and Zod schemas. The shared contract every Meridian service builds against.

**Type:** package · **Owner:** @platform-api

## Depended on by

- [`meridian-billing-core`](https://github.com/alexgriffen/meridian-billing-core)
- [`meridian-db`](https://github.com/alexgriffen/meridian-db)
- [`meridian-billing-engine`](https://github.com/alexgriffen/meridian-billing-engine)
- [`meridian-webhook-dispatcher`](https://github.com/alexgriffen/meridian-webhook-dispatcher)
- [`meridian-api-gateway`](https://github.com/alexgriffen/meridian-api-gateway)

## Development

This repository is consumed as a git submodule of the [`meridian`](https://github.com/alexgriffen/meridian) umbrella repo,
which provides the pnpm workspace, Postgres, migrations, and docker-compose to run it end to end:

```bash
git clone --recurse-submodules https://github.com/alexgriffen/meridian
cd meridian && docker compose up --build
```
