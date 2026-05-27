# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`@mapbox/mapbox-error` — a small TypeScript library providing an `ErrorHTTP` class and two Express middlewares (`showError`, `notFound`) for error handling in Express apps. Published to npm as a CommonJS module.

## Commands

```sh
npm ci            # install deps
npm run build     # tsc -> ./dist
npm run lint      # eslint . --ext .ts
npm test          # runs lint (pretest), then vitest with coverage
```

Run a single test file: `npx vitest run test/error.test.ts`
Run tests by name: `npx vitest run -t "customErrorHTTP"`

`npm test` always runs lint first via the `pretest` hook — a lint failure aborts the test run.

## Architecture

Two modules, both re-exported from `src/index.ts`:

- **`src/error.ts`** — `ErrorHTTP` (extends `Error`, carries a `status`) and `customErrorHTTP(code, status?)`, a class factory returning subclasses of `ErrorHTTP` that also carry a `code`. Custom error constructors accept printf-style args and run them through `util.format`, so `new MyError('[%s] failed', name)` works.
- **`src/middleware.ts`** — `showError({ logger? })` returns a 4-arg Express error handler; `notFound()` returns a regular middleware that calls `next(new ErrorHTTP(404))`.

### `showError` behavior worth knowing

The middleware deliberately treats `>=500` and `<500` errors differently — this contract is the whole point of the library:

- `status >= 500`: logs the original error (with `url`/`method` attached) via the supplied logger or `console.error`, then **overwrites `err.message` to `'Internal Server Error'`** before responding. This is intentional — it hides stack/native errors from clients.
- `status < 500` AND `err instanceof ErrorHTTP`: destructures `status` off the error and sends the **remaining enumerable keys** as the JSONP body. This is how custom fields (e.g. `code` from `customErrorHTTP`) reach the client.
- Anything else (`status < 500` but not an `ErrorHTTP`): responds with `{ message }` only.

Responses use `res.jsonp(...)`, not `res.json(...)` — callback-query support is part of the public contract.

## Build target

`tsconfig.json` targets ES2021 + CommonJS deliberately. This was downgraded in 5.0.0 for compatibility with downstream consumers that don't handle ESM — don't bump `target`/`module` without checking with maintainers. See `CHANGELOG.md` and PR #26.
