# Workflow in detail

Read this when a task is more than a tiny fix. It expands each step of the Workflow in `SKILL.md` so every task moves from vague input to thorough, verified completion without losing direction.

---

## 0. Refine Prompt & Lock Focus (Anti-Drift)

Many users write fast, messy, typo-heavy, or half-formed instructions. Your job is to transform unclear intent into a rock-solid, unambiguous engineering plan **before touching files**.

### How Prompt Refinement Works

1. **Extract explicit & implicit needs:** Identify what the user explicitly asked for PLUS the unstated requirements needed for real-world quality (auth ownership checks, input validation, 4 UI states, clean error handling, responsive mobile layout).
2. **Resolve minor ambiguities with safe defaults:** Do not bother the user with 10 micro-questions about filenames, icons, or CSS class names. Pick sensible industry-standard defaults and state them clearly.
3. **Ask only true blocking questions (max 1–3):** Ask only when guessing wrong would cause major wasted work or data loss.
4. **Engage Focus Lock:** Pin the **Active Goal** and **Approved Slice List**. Before every edit, verify: *"Does this file and line serve the locked goal?"* Reject unrequested side quests, unrelated refactors, or feature creep.

### Example: Turning a Messy Prompt Into a Clear Plan

**Indonesian input:**
> *"bikin web toko online yg keren tp aman ada loginnya trus rapih cepet"*

**Refined output before coding:**
```text
Tujuan Terkunci: Membuat fondasi toko online sederhana yang aman, rapi, dan responsif.
Cakupan v1 (Slices):
1. Setup struktur project + halaman katalog produk (responsif, 4 status UI).
2. Autentikasi aman (register/login, password hash bcrypt/argon2, session HttpOnly).
3. Keranjang & checkout tervalidasi di server (harga diambil dari database, bukan input client).
4. Audit keamanan & verifikasi build/test akhir.

Asumsi Default: Menggunakan stack yang sudah terpasang (atau Next.js + SQLite jika folder kosong), desain minimalis bersih tanpa UI clutter.
Pertanyaan Kritis (jika folder kosong): Apakah ingin memakai Next.js atau Laravel?
```

---

## 1. Understand

- Restate the refined goal in plain language matching the user's language.
- Separate **Confirmed Requirements** from **Chosen Defaults/Assumptions**.
- If the request is broad or open-ended ("make my app better"), inspect the codebase first, then propose 2–3 concrete prioritized options with trade-offs and let the user choose.

| Blocking (ask first) | Not blocking (choose a sensible default and state it) |
|---|---|
| Which framework/language if the folder is completely empty | File names, helper names, or folder layout matching conventions |
| Deleting, resetting, or migrating existing user data | UI spacing scale, component layout details, neutral color palette |
| Paid third-party service vs free/local alternative | Pagination size (`limit = 20`) or standard date format |
| Upgrading a major dependency version | Standard HTTP status codes (`201`, `400`, `403`, `404`) |

---

## 2. Inspect

Before writing any code, gather real facts from the project:

- **Language & runtime:** Check `package.json`, `requirements.txt` / `pyproject.toml`, `composer.json`, `pubspec.yaml`, `go.mod`, or `Cargo.toml`.
- **Installed versions:** Installed versions dictate APIs (e.g., Next.js App Router async `cookies()` vs Pages Router, Tailwind v3 vs `@theme` v4, React 18 vs 19, Laravel 10 vs 11). See [stack-pitfalls.md](stack-pitfalls.md).
- **External tools & docs:** If codebase indexing or doc lookup tools are available, follow [tool-orchestration.md](tool-orchestration.md) to verify APIs without ever passing `.env` or secret strings.
- **Run, build, lint & test commands:** Read `scripts` in `package.json`, `Makefile`, CI workflows (`.github/workflows/`), or test directories.
- **Existing conventions:** Check existing module style (ESM vs CommonJS), TypeScript strictness, auth middleware, ORM patterns, and styling setup.

---

## 3. Plan

- Break the work into sequential, independently verifiable slices (`3–7` steps).
- Typical safe dependency order: **Data schema & validation → Core logic & auth guards → API/endpoints → UI states & interactions → Tests & audit**.
- For new apps, major modules, or large architectural changes, draft a complete **PRD Blueprint** using [prd-blueprint.md](prd-blueprint.md) and wait for explicit confirmation before modifying files.

---

## 4. Build One Complete Slice (Zero Half-Baked Code)

Every slice must be **complete and functional end to end** for its scope—never leave half-finished code behind:

- **No placeholders or shortcuts:** Never write `// TODO: implement later`, `// ... rest of code ...`, `pass`, `return [] // temporary mock`, or empty `onClick={() => {}}` stubs.
- **Full vertical wiring:** If a slice adds a form or button, wire its client validation, loading lock (`isSubmitting`), error display, API call, server validation, and state/storage update completely.
- **Clean code & data safety:** Enforce shallow nesting, DRY helpers, all 4 UI states, boundary checks, and atomic database transactions ([quality-and-data-safety.md](quality-and-data-safety.md)).
- **UI/UX & Security by default:** Follow visual hierarchy and accessibility rules ([design-and-architecture.md](design-and-architecture.md)) and OWASP coding guards ([security-checklist.md](security-checklist.md)).
- **Focus Lock check:** Touch **only** the files required for the locked slice. Do not reformat or reorganize unrelated files.

---

## 5. Verify the Slice

Run the strongest verification available **after every slice and after final cleanup edits**:

1. **Automated tests:** `npm test`, `pytest`, `php artisan test`, `flutter test`, `go test ./...`
2. **Type-check & build:** `npx tsc --noEmit`, `npm run build`, `cargo check`, `flutter analyze`
3. **Runtime execution:** Start the app/script/endpoint and observe real inputs, edge cases, and error responses
4. **Lint & static hygiene:** `npm run lint`, `ruff check .`, zero unused imports or `console.log` leftovers
5. **No-terminal fallback:** If commands cannot run in your environment, say so honestly, list exact verification commands, and state the expected success output.

If a change breaks existing tests or builds and cannot be fixed cleanly right away, **revert the broken edit** so the repository never ends in a broken state. See [verification-checklist.md](verification-checklist.md).

---

## 6. Repeat With Scope Discipline

Never start slice N+1 while slice N is failing, unverified, or contains leftover debug logs. Re-read your locked goal before starting the next slice so long tasks never lose direction.

---

## 7. Report & Audit

End every task with the structured **Change & Audit Report** from `SKILL.md`—or the **Detailed Change & Audit Report** from [verification-checklist.md](verification-checklist.md) for audits, refactors, and multi-file features. Report concrete evidence only (`npm run build passed with 0 errors`), never vague claims (`should work`).

---

## 8. Multi-Session Handoff (for long or multi-day projects)

When pausing mid-PRD or finishing a major milestone that continues in a later session, include a complete, self-contained **Session Handoff** block so the next session picks up with zero lost context:

```text
Session Handoff:
- Locked Goal:       <concise goal & active PRD reference>
- Completed Slices:  <verified working slices + exact files created/updated>
- Remaining Slices:  <exact next slice and pending acceptance criteria>
- Decisions & Stack: <framework versions, auth pattern, database/ORM defaults>
- Known Risks/Checks:<any unverified areas + exact command to run first>
```
