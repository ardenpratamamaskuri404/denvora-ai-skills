# Stack version pitfalls

Load this reference when working on a project that uses one of these stacks. Check the installed version first, then find the matching section.

## Next.js

| Installed version | Watch out for |
|---|---|
| 13.4+ (App Router default) | `app/` uses React Server Components by default. `"use client"` required for hooks, state, and browser APIs. |
| < 13.4 (Pages Router) | `pages/` directory, `getServerSideProps` / `getStaticProps`, no server components. |
| 15+ | `next.config.ts` supported. `headers()`, `cookies()`, `params`, and `searchParams` are async (`Promise`-based) and must be `await`ed. Turbopack is the default dev bundler — some Webpack plugins won't work. |

## Tailwind CSS

| Installed version | Watch out for |
|---|---|
| v3.x | Config in `tailwind.config.js` / `.ts`. `content` array required. Color palette in `theme.extend.colors`. |
| v4.x | Config moved to CSS with `@theme` directive. No `tailwind.config.js` by default. `@tailwind` directives replaced by `@import "tailwindcss"`. PostCSS plugin name changed to `@tailwindcss/postcss`. |

## React

| Installed version | Watch out for |
|---|---|
| 17 | Introduced the optional `react-jsx` transform, though older setups still require `import React`. No `useId` or `useTransition`. `ReactDOM.render()` is the entry point. |
| 18 | `createRoot()` replaces `ReactDOM.render()`. Strict Mode double-renders in dev. `useId`, `useTransition`, `useDeferredValue` added. |
| 19 | `use()` hook for promises/context. `ref` is a regular prop (no `forwardRef` needed). `<form>` actions and `useFormStatus` / `useActionState` added. `forwardRef` is deprecated. |

## Laravel

| Installed version | Watch out for |
|---|---|
| 9 | Requires PHP 8.0+. Vite not default (uses Mix). Route model binding in `RouteServiceProvider`. |
| 10 | Requires PHP 8.1+. Vite is default. `Process` facade added. `$casts` is a property on models. |
| 11+ | Requires PHP 8.2+. Slim skeleton — no `app/Http/Kernel.php` or `RouteServiceProvider`. Routing/middleware live in `bootstrap/app.php`. `$casts` changed to a `casts()` method on new models. Health endpoint at `/up`. |

## Python

| Detail | Watch out for |
|---|---|
| `python` vs `python3` | On many Linux/macOS systems, `python` is Python 2 or missing. Always use `python3` and `pip3`, or check `python --version` first. |
| Virtual environments | Use `python3 -m venv .venv` (not `virtualenv`). Activate: `source .venv/bin/activate` (Unix) or `.venv\Scripts\Activate.ps1` (Windows PowerShell). |
| Type hints | `list[str]`, `dict[str, int]` built-in generics require Python 3.9+. Use `from __future__ import annotations` or `typing.List` for 3.7/3.8. `X | Y` union syntax requires 3.10+. |

## Flutter / Dart

| Installed version | Watch out for |
|---|---|
| Dart 2.x / Flutter 2.x | Sound null safety added mid-cycle — older packages may not support it. `dart pub` replaces `pub`. |
| Dart 3.x / Flutter 3.x | Null safety is enforced — no opt-out. Class modifiers (`sealed`, `final`, `interface`) added. Records and patterns syntax. `switch` expressions. Dart 3 requires Flutter 3.10+. |

## Go

| Detail | Watch out for |
|---|---|
| `go.mod` & Go version | Loop variable capture changed in Go 1.22 (per-iteration scope). Standard `net/http` `ServeMux` gained method + wildcard patterns (`GET /items/{id}`) in Go 1.22+. |
| Error handling | Always check returned `error` values (`if err != nil`); never discard errors with `_` on I/O, DB, or auth calls. |
| Dependency checks | Check `go.mod` and run `go vet ./...` / `go test ./...` before claiming changes work. |

## Rust

| Detail | Watch out for |
|---|---|
| `Cargo.toml` edition | Editions `2021` vs `2024` differ in lints, `gen`/reserved keywords, and `unsafe` block rules. Check `edition` in `Cargo.toml` first. |
| Async runtime | `tokio` vs `async-std` APIs are not interchangeable; check `Cargo.toml` features (e.g., `features = ["full"]` or specific flags). |
| Error paths | Avoid `.unwrap()` / `.expect()` in request handlers or production paths where user input can panic; propagate with `?` and typed errors. |

## Docker / Compose

| Detail | Watch out for |
|---|---|
| `docker compose` vs `docker-compose` | Modern Docker CLI uses `docker compose` (v2 plugin, no hyphen). Older guides use `docker-compose` (v1). The top-level `version:` key is obsolete in Compose v2. |
| Secrets & `.dockerignore` | Never `COPY . .` without a `.dockerignore` excluding `.env`, `.git`, and `node_modules`. Never bake secret keys into `ENV`/`ARG` build layers. |
| Healthchecks & volumes | `depends_on` waits for container start, not DB readiness — use `condition: service_healthy` with a `healthcheck`. |

## Prisma / Drizzle

| Detail | Watch out for |
|---|---|
| Prisma v5/v6 vs v7 | Generator/client import paths and config files (`prisma.config.ts` vs `schema.prisma` URL fields) changed across majors — inspect installed `@prisma/client` and `prisma` version in `package.json` first. |
| Migrations | Use `prisma migrate dev` locally and `prisma migrate deploy` in production; **never** run `prisma migrate reset` on existing data without explicit user consent. |
| Drizzle ORM | Dialect imports differ (`drizzle-orm/pg-core`, `mysql-core`, `sqlite-core`). Check `drizzle.config.ts` and installed `drizzle-orm` / `drizzle-kit` versions before writing schema or push/generate commands. |

## Supabase / Firebase

| Detail | Watch out for |
|---|---|
| Row-Level Security (RLS) / Rules | Never ship Supabase tables with RLS disabled or Firebase Firestore/Storage rules left in open test mode (`allow read, write: if true`). |
| Public vs service keys | Supabase `anon`/publishable keys and Firebase client config are browser-visible; **never** expose `service_role` keys or Firebase Admin credentials in `NEXT_PUBLIC_` / `VITE_` variables or client bundles. |
| Auth checks | On Supabase server handlers, verify the user with `auth.getUser()` rather than trusting unverified session cookies alone. |

## General

| Situation | What to do |
|---|---|
| Not sure which version is installed | Run `node -v`, `npx next --version`, `php artisan --version`, `python3 --version`, `flutter --version`, or check `package.json` / lockfile. |
| Docs say one thing, installed version does another | Trust the installed version. Read `node_modules/<pkg>/README.md`, `.d.ts` files, or `vendor/<pkg>` source. |
| Upgrading across major versions | Read the official migration guide before changing code. Check for breaking changes in the changelog. |
