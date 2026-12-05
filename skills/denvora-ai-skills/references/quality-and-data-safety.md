# Clean Code, UI Completeness & Data Safety

Read this whenever writing production logic, building UI views, refactoring shared code, or touching database schemas, migrations, or API endpoints. **Never deliver half-finished stubs or untested happy-path-only code.**

---

## 1. Clean Code & Maintainability Standards

### A. Single-Purpose Functions & Shallow Nesting (Guard Clauses)
Deeply nested `if/else` blocks hide bugs and make maintenance painful. Validate edge cases early and return:

```js
// Bad: deep nesting, mixed validation & side effects
function processOrder(order, user) {
  if (user) {
    if (order && order.items.length > 0) {
      if (order.total > 0) {
        return saveOrder(order, user);
      } else {
        throw new Error("Invalid total");
      }
    }
  }
  return null;
}

// Good: explicit guard clauses, shallow nesting, clear failure paths
function processOrder(order, user) {
  if (!user) throw new UnauthorizedError("Authentication required");
  if (!order?.items?.length) throw new ValidationError("Order has no items");
  if (order.total <= 0) throw new ValidationError("Order total must be positive");

  return saveOrder(order, user);
}
```

### B. Zero Duplicate Logic (DRY Without Over-Engineering)
- If two routes or components share validation, error formatting, date/currency math, or auth checks, extract **one well-named shared helper** instead of copy-pasting blocks.
- Keep refactors readable—never create 5 layers of abstract factories for a 20-line helper.

### C. Explicit Error Handling (Never Swallow Failures)
- **Never** leave empty `catch (err) {}` blocks or blanket `catch` blocks that return `{ ok: true }` on failure.
- Catch specific errors, log actionable non-secret context on the server (`[REDACTED_SECRET]` on sensitive strings), and return safe, descriptive user errors (`400`/`404`/`500`) without leaking stack traces or SQL internals.

### D. Zero Half-Baked Placeholders or Dead Clutter
Before marking any slice ready:
- Zero `// TODO`, `// implement later`, `... existing code ...`, `pass`, or empty `onClick={() => {}}`.
- Zero commented-out old code blocks, unused imports, unused variables, or `console.log` debug leftovers.

---

## 2. The 4 UI States Rule + Form Guardrails

Every view rendering fetched or stored data MUST explicitly handle **all 4 states**—never crash when `data` is `null` or `[]`:

```tsx
if (isLoading) return <LoadingSkeleton label="Loading orders..." />;
if (error) return <ErrorState message={error.message} onRetry={refetch} />;
if (!orders || orders.length === 0) {
  return <EmptyState title="No orders yet" action={<CreateOrderButton />} />;
}
return <OrdersList orders={orders} />;
```

### Mandatory Form & Action Safety
1. **Lock submit buttons while saving:** Track `isSubmitting` (`disabled={isSubmitting}`), show `"Saving..."`, and prevent duplicate records caused by double-clicks.
2. **Preserve input on error:** If the server rejects a form submission, keep everything the user already typed and show field-specific error feedback.
3. **Optimistic updates only with rollback:** If updating UI optimistically before the server responds, always roll back cleanly if the request fails.

---

## 3. Edge Cases & Regression-First Bug Fixes

Before finishing any feature or bugfix, explicitly test/verify these boundary inputs:
- `null`, `undefined`, empty string `""`, whitespace-only `"   "`
- Empty arrays `[]`, zero `0` (`check count !== undefined`, never `if (count)` when `0` is valid!), negative numbers (`qty: -5`)
- Unicode/special characters, duplicate IDs, oversized strings, expired tokens, network timeouts

### Regression-First Bugfix Discipline
1. **Write or define the failing reproduction first:** If the repo has automated tests, write a failing unit/integration test matching the exact bug before editing production code (or define the exact command/input that reproduces it).
2. **Fix the root cause cleanly** (never patch around symptoms with `try/catch`).
3. **Run BOTH the new regression test and the entire existing test suite** after cleanup to confirm nothing regressed.

---

## 4. Database, Migration & Concurrency Safety

1. **Never edit an already-applied migration file.** Always create a **new** incremental migration file so local, staging, and production migration tables never go out of sync.
2. **Safe schema changes (Expand → Backfill → Switch → Contract):**
   - Never run destructive column renames/drops (`ALTER TABLE ... DROP COLUMN`) without asking first and verifying zero code still reads that column.
   - When adding a `NOT NULL` column to an existing table, always provide a safe `DEFAULT` or backfill nullable rows in a separate step before adding `NOT NULL`.
3. **Atomic transactions for multi-step writes (Anti Race Condition):**
   Never deduct stock or move money in separate unguarded queries (`check -> sleep -> update`). Always execute inside a database transaction with conditional/locked checks:
   ```sql
   -- Prevent double-spend / negative stock under concurrent requests:
   BEGIN;
   UPDATE products
   SET stock = stock - $qty
   WHERE id = $product_id AND stock >= $qty;
   -- Verify 1 row affected before inserting order; otherwise ROLLBACK!
   INSERT INTO orders (...) VALUES (...);
   COMMIT;
   ```
4. **Eliminate N+1 queries & unbounded reads:**
   - Never fetch a list of 100 items and run a separate query inside a `for` loop (`JOIN` or batch `WHERE id IN (...)` instead).
   - Always apply pagination/limits (`LIMIT 20` or cursor pagination) on user-facing lists.

---

## 5. Safe Refactoring & API Compatibility Protocol

1. **Trace all callers first:** Search the entire codebase (`import`, `require`, dynamic references, tests, routes) before renaming or altering any function, component prop, or endpoint.
2. **Update every consumer atomically:** Update the definition, every caller, and every test together in the same verified slice.
3. **Preserve API JSON & route contracts:** Do not silently rename JSON keys (`user_name` → `userName`), change date formats, or alter status codes consumed by clients unless requested and coordinated with all callers.
4. **Re-verify immediately:** Run type-check (`tsc --noEmit`), tests, and production build after the refactor completes.
