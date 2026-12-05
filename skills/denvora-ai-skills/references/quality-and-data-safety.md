# Clean Code, UI Completeness & Data Safety

Read this when writing non-trivial application code, building UI views, refactoring shared modules, or changing database schemas, migrations, or API contracts.

---

## 1. Clean Code & Maintainability Standards

Keep generated code clean, readable, and effortless for a maintainer to review:

1. **Single-purpose functions & shallow nesting:** Keep functions small and focused. Use early returns (`if (!user) return null;`) instead of deeply nested `if/else` pyramids.
2. **DRY without over-abstraction:** Never copy-paste the same validation, formatting, or query block across files—extract one clear helper. At the same time, avoid needless abstractions that obscure simple code.
3. **Predictable naming & project conventions:** Follow the repository's existing folder naming, module format (ESM vs CommonJS), TypeScript strictness, and error patterns.
4. **Explicit error handling:** Never swallow errors with empty `catch {}` blocks. Handle failures cleanly with meaningful fallback behavior and non-sensitive messages.
5. **Zero dead clutter:** Remove unused imports, dead variables, commented-out code blocks, and temporary debug prints before finishing.

---

## 2. The 4 UI States Rule

Never build only the happy path ("Success") when data comes from an API, database, or async call. Check all four states:

| State | What the user must see | Common failure to avoid |
|---|---|---|
| **Loading** | Spinner, skeleton, or `"Loading..."` indicator | Blank white screen or crash while data is still `null` |
| **Empty** | Helpful message + action button (e.g., `"No items yet. Add one."`) | Broken table or confusing blank area |
| **Error** | Plain-language message + retry option | Silent failure or exposing raw stack trace |
| **Success** | Actual data rendered cleanly | Crashing on optional/missing fields (`user?.name`) |

Also guard interactive actions:
- **Disable submit buttons while saving** (`isSubmitting`) so a double-click cannot create duplicate records or double payments.
- **Keep form inputs visible on error** so the user does not lose everything they typed.

---

## 3. Edge Cases & Regression-First Bug Fixes

Before finishing any feature or bug fix, check boundary inputs:
- `null`, `undefined`, empty string `""`, or whitespace-only `"   "`
- Empty array `[]` or zero `0` (remember `0` is falsy in JavaScript: check `count !== undefined`, not `if (count)`)
- Negative numbers, duplicate items, and very long strings

When fixing a bug:
1. If automated tests exist in the project, **write or add a failing regression test first** that reproduces the bug (or define an exact check command).
2. Fix the root cause cleanly.
3. Confirm both the new regression test AND existing tests pass so the bug cannot silently return later.

---

## 4. Database, Migration & Transaction Safety

Database mistakes are far harder to undo than UI typos:

1. **Never edit an already-applied migration file.** Always generate a **new** migration for schema changes so team and production databases stay in sync.
2. **Warn before irreversible schema changes:** Dropping columns/tables, renaming columns without backfill, or adding `NOT NULL` constraints without defaults can fail or delete user data. Ask and explain the impact first.
3. **Wrap multi-step writes in a transaction:** If two operations must succeed together (e.g., creating an order AND deducting product stock, or transferring balance), use an atomic database transaction (`prisma.$transaction`, `DB::transaction`, SQL `BEGIN ... COMMIT`). Never leave half-written data on error.
4. **Always paginate list queries:** Never query an unbounded `SELECT *` / `findMany()` for user-facing lists without a limit or pagination default (e.g., `limit = 20`).

---

## 5. Safe Refactoring & API Compatibility

When improving, renaming, or reorganizing code:

1. **Check all callers before changing signatures:** Search the codebase for every import and call site of a function, component, or endpoint before renaming it or altering its parameters.
2. **Preserve external API contracts:** Do not silently rename JSON response keys, URL paths, or database field names that an existing frontend or client expects—unless the user asked for that breaking change and all consumers are updated together.
3. **Keep refactors scoped:** Clean up only the code relevant to the current task. Do not combine behavior changes and giant stylistic rewrites in a single untested edit.
4. **Verify nothing broke:** Run type-check, tests, and build immediately after refactoring.
