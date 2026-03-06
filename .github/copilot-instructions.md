# Copilot instructions for API-framework-node

## Build, test, and lint commands

- Main npm scripts:
  - `pnpm start`
  - `pnpm client:get-product`
  - `pnpm format:check`
  - `pnpm format`
- Single-test execution is not available because no test framework is configured in this repository.

## High-level architecture

- `index.ts` is the bootstrap: it creates `Core`, registers global middleware (`logger`), initializes feature APIs, registers root routes, then calls `core.init()` to listen on port `3001`.
- `core/core.ts` owns the request pipeline:
  1. wraps Node `IncomingMessage`/`ServerResponse` into `customRequest` and `customResponse`
  2. runs global middlewares (`router.middlewares`)
  3. matches route via `router.find(method, pathname)`
  4. runs route-level middlewares
  5. executes the route handler
  6. maps `RouteError` to `application/problem+json`, everything else to `500`
- `core/router.ts` stores routes by HTTP method and supports both exact paths and basic parameterized routes (`/segment/:param`).
- `core/database.ts` extends `node:sqlite` `DatabaseSync`, sets SQLite pragmas at startup, and caches prepared statements in `query(sql)`.
- Feature APIs live under `api/*` and extend `Api` from `core/utils/abstract.ts`; each API module is responsible for DB bootstrap (`tables()`) and route registration (`routes()`).
- Current feature module: `api/products/index.ts`, which creates/seeds the `products` table and exposes `GET /products/:slug`.

## Key conventions in this codebase

- Keep `.ts` extensions in relative imports (for example `./core/core.ts`).
- Implement API modules as classes extending `Api`, and register them from `index.ts` with `new FeatureApi(core).init()`.
- Define handlers inside a `handlers` object as arrow functions and type-check with `satisfies Api['handlers']`; this pattern is used to preserve class `this` access (`this.db`, `this.router`).
- Use `RouteError` for expected HTTP failures so the centralized error mapping in `Core.handler` returns structured problem responses.
- Register middlewares as arrays (`router.use([middleware])`, `router.get(path, handler, [middleware])`) to match router signatures.
- Use `db.query(sql)` instead of `db.prepare(sql)` directly to benefit from statement caching.
- `README.md` is the source of truth for template onboarding and must keep the Origamid course attribution.
