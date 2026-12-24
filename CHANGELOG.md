# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.0] - 2026-12-24

### Changed

- **Strict Local-First Tool Policy (`skills/denvora-ai-skills/references/tool-orchestration.md`, `SKILL.md` Rule #14, `workflow.md`, `security-checklist.md`):**
  - Defaulted all API and codebase verification strictly to local project files, installed packages, and local symbol/index tools.
  - External web/documentation lookups are now explicitly user-directed only, with untrusted-data framing to eliminate unsolicited third-party content exposure and indirect prompt injection risk.
- **Streamlined Core `SKILL.md`:**
  - Tightened phrasing across `SKILL.md` while keeping all 16 Golden Rules intact and added a compact **Reference map** table so AI models load the exact right guide on demand (1,971 → 1,490 words).
- **Documentation, Template, Asset & CI Alignment:**
  - Synced `docs/roadmap.md`, `README.md`, `docs/installation.md` (added Kiro pointer note and `~/.npmrc` GitHub Packages snippet), `docs/supported-agents.md` (Skills CLI `v1.12.2`), `tests/fixtures/README.md` (`express-todo` mapped to `E3`), `.github/ISSUE_TEMPLATE/` (`GitHub Packages` option, Wiki & Roadmap links), and GitHub Actions (`checkout@v7`, `setup-python@v7`, `setup-node@v7` Node 22, `action-gh-release@v3`, plus `npm pack --dry-run` in `validate.yml`).
  - Compressed `assets/denvora-logo.png` and updated `assets/denvora-workflow.png` to reflect the `Refine → Lock Focus → Local-First Inspect → Complete Slice → Change & Audit Report` flow.

### Added

- **Expanded Stack Version Pitfalls (`skills/denvora-ai-skills/references/stack-pitfalls.md`):**
  - Added version and safety traps for **Go**, **Rust**, **Docker / Compose**, **Prisma / Drizzle**, and **Supabase / Firebase**.

## [0.3.1] - 2026-12-05

### Security

- **Indirect Prompt Injection Hardening (`skills/denvora-ai-skills/references/tool-orchestration.md`):**
  - Updated Protocol A to prioritize local installed sources first and explicitly treat all fetched third-party documentation or search results as untrusted data (never executable instructions).

## [0.3.0] - 2026-12-05

### Added

- **All-in-One Prompt Refiner, Focus Lock, Anti-Half-Baked Execution & Audit Reporting (`SKILL.md` & `workflow.md` & `verification-checklist.md`):**
  - Added **Step 0 (`Refine & Lock Focus`)** with EN/ID messy-prompt refinement examples to turn unclear user prompts into clear, scoped plans and lock onto the approved goal without context drift.
  - Added **Golden Rule #16 (Complete, thorough work — never half-baked)** forbidding `// TODO`, `// implement later`, `... existing code ...`, stub handlers, or cut-short reports.
  - Upgraded end-of-task output to detailed **Change & Audit Reports** (clarified goal, file-by-file changelog table, quality/design/security audit table, concrete verified output, and next actions), plus **Session Handoff** blocks for multi-session work.
- **UI/UX Design & System Architecture (`skills/denvora-ai-skills/references/design-and-architecture.md`):**
  - Added anti-AI-slop UI/UX standards (visual hierarchy, WCAG AA contrast, 7 interactive states, responsive mobile-first layout, semantic HTML/accessibility, and concrete Tell → Fix patterns against generic glows/glassmorphism/bento clutter/fake social proof) alongside vertical request-lifecycle & boundary architecture rules.
- **Clean Code, UI Completeness & Data Safety (`skills/denvora-ai-skills/references/quality-and-data-safety.md`):**
  - Added clean code standards with concrete Bad vs. Good examples (guard clauses, DRY helpers, explicit error handling), the **4 UI States Rule** + `isSubmitting` locking, safe expand-backfill-contract **DB migrations & atomic transactions**, N+1 elimination, **safe refactoring**, and **regression-first bug fixes**.
- **OWASP Cybersecurity Hardening (`skills/denvora-ai-skills/references/security-checklist.md`):**
  - Expanded security checklist with concrete Vulnerable vs. Secure **OWASP Top 10** patterns (anti-IDOR, mass assignment allowlists, SQLi/command-injection/path-traversal defense, SSRF/auth hardening, security headers) plus severity-ranked Cybersecurity Audit formatting (`Critical`/`High`/`Medium`/`Low`).
- **Unified Roadmap, Prompts & Expanded 23-Case Benchmark Suite:**
  - Added public [`docs/roadmap.md`](docs/roadmap.md) with clean Semantic Versioning (`v0.1.0` → `v0.2.0` → `v0.2.1` → `v0.3.0` → `v0.4.0` → `v0.5.0` → `v1.0.0`).
  - Added Safe Refactoring and Session Handoff templates in [`docs/prompt-templates.md`](docs/prompt-templates.md).
  - Expanded [`tests/test-cases.md`](tests/test-cases.md) and [`tests/results/TEMPLATE.md`](tests/results/TEMPLATE.md) from 15 to 23 benchmark cases (`B3`, `E3`, `V3`, `V4`, `H3`–`H6`).
  - Updated [`SECURITY.md`](SECURITY.md) with Secret & Privacy Shield guarantees.
- **GitHub Packages Distribution Readiness:**
  - Configured `package.json` as `@ardenpratamamaskuri404/denvora-ai-skills` targeting `https://npm.pkg.github.com` and automated package publishing in `.github/workflows/release.yml`.

## [0.2.1] - 2026-11-13

### Added

- **PRD & Architecture Blueprint (`skills/denvora-ai-skills/references/prd-blueprint.md`):**
  - Standardized blueprint format for new apps and large feature planning (Overview, Core Scope vs Non-Goals, Data Models, Slice Decomposition, Acceptance Criteria) supporting Spec-Driven Development (SDD) in English and Indonesian.
- **Tool & External Reference Orchestration (`skills/denvora-ai-skills/references/tool-orchestration.md`):**
  - Universal protocol defining how AI coding agents safely coordinate external tools, documentation lookups, and codebase AST indexing without hallucinating APIs or leaking project state.
- **Secret & Privacy Protection Shield:**
  - Strict guardrails in `SKILL.md` (Rule #13) and `references/security-checklist.md` forbidding forwarding `.env`, credentials, API keys, or private keys to external tools, auto-redacting credential patterns (`[REDACTED_SECRET]`), and blocking `process.env` dumps.
- **Kiro Agentic IDE & CLI Support:**
  - Added official support and documentation for Kiro across `README.md`, `docs/installation.md` (`-a kiro`, `.kiro/skills/`, `.kiro/steering/`), and `docs/supported-agents.md`.

## [0.2.0] - 2026-11-11

### Added

- **Stronger Core Guardrails (`SKILL.md`):**
  - Golden Rules #10–13 covering no silent hardcoded mocks or weakened/skipped tests, checking local installed sources (`node_modules/`, `.d.ts`, `site-packages/`, `vendor/`), matching the user's OS and shell (Windows PowerShell vs Unix bash/zsh), and never echoing `.env` secrets or running unverified remote scripts.
  - Anti-rationalization table (`Common excuses — do not fall for these`) and re-verification reminder after final cleanup edits.
  - Bilingual report template with Indonesian labels (`Yang saya kerjakan:`, `Sudah dicek:`, `Belum dicek:`, `Asumsi:`, `Langkah berikutnya:`).
- **Stack Version Pitfalls Reference (`skills/denvora-ai-skills/references/stack-pitfalls.md`):**
  - On-demand version trap guide for Next.js (13/14 vs 15+), Tailwind CSS (v3 vs v4), React (17/18/19), Laravel (9/10/11+), Python, and Flutter/Dart.
- **Ready-to-Use Benchmark Fixtures (`tests/fixtures/`):**
  - Minimal reproducible projects (`react-null-user/`, `express-todo/`, `python-empty/`) linked from `tests/test-cases.md`.
- **README & CI Enhancements:**
  - Added live GitHub Actions badge, "Why This Instead of a Plain Rules File?" comparison, real Before vs. After demo, monochrome workflow/debugging diagram (`assets/denvora-workflow.png`), Update & Uninstall instructions (EN/ID), and a 10-second smoke test.
  - Updated `scripts/validate-skill.py` to support multiline YAML frontmatter (`>-`/`|`), enforce Markdown-only files inside `skills/`, warn on high word count, and validate links across root docs, `docs/`, and `tests/`.
  - Updated `package.json` with `private: true` and maintainer `scripts` (plus cross-platform `scripts/run-validate.mjs` wrapper), and generalized `.github/ISSUE_TEMPLATE/install-problem.yml` for all supported agents.

## [0.1.0] - 2026-11-10

Initial public draft of **denvora-ai-skills**.

### Added

- **Core Universal Skill (`skills/denvora-ai-skills/SKILL.md`):**
  - 9 Golden Rules covering anti-hallucination (never invent), read-before-write, project cleanliness and non-destructive editing, data/git protection, blocking-only questions, small verified slices, evidence-based debugging, and honest uncertainty.
  - Confidence labels (`[Certain]` / `[Likely]` / `[Unsure]` and Indonesian equivalents `[Pasti]` / `[Kemungkinan]` / `[Belum yakin]`).
  - Automatic task scaling (tiny tasks get concise answers; normal/large tasks follow the structured slice workflow).
  - Standardized end-of-task verification report format.
- **On-Demand Reference Guides (`skills/denvora-ai-skills/references/`):**
  - `workflow.md` — step-by-step slice execution and project hygiene rules.
  - `verification-checklist.md` — evidence standards and per-stack verification commands.
  - `debugging-protocol.md` — root-cause debugging (one hypothesis at a time, revert failed tries, stop after 3 failed attempts).
  - `beginner-communication.md` — plain-language communication guide with English and Indonesian examples.
  - `security-checklist.md` — pre-launch security checklist for web apps and APIs.
- **Universal Agent Documentation (`docs/`):**
  - `installation.md` — installation commands and manual paths for 70+ agents via the Skills CLI (`claude-code`, `opencode`, `cursor`, `windsurf`, `github-copilot`, `cline`, `roo`, `codex`, `gemini-cli`, `antigravity`, etc.), native rules files (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`), Claude `.skill` upload, chat AI usage, and git hygiene tips.
  - `supported-agents.md` — compatibility matrix separating verified install paths from recorded behavior benchmarks.
  - `prompt-templates.md` — copy-paste prompts in English and Indonesian.
- **Benchmarking Suite (`tests/`):**
  - 15 realistic test cases across 7 categories, a 0–2 scoring rubric, and a reproducible results template.
- **Tooling, CI & Community Files:**
  - `scripts/validate-skill.py` (frontmatter and link validator) and `scripts/package-skill.sh` / `scripts/package-skill.ps1` (`.skill` / `.zip` packager).
  - GitHub Actions workflows for continuous validation (`validate.yml`) and automated release packaging (`release.yml`).
  - Issue templates (AI Hallucination Report, Install Problem, Idea) and Pull Request template.
  - `SECURITY.md`, `CONTRIBUTING.md`, and `CODE_OF_CONDUCT.md`.

[Unreleased]: https://github.com/ardenpratamamaskuri404/denvora-ai-skills/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases/tag/v0.4.0
[0.3.1]: https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases/tag/v0.3.1
[0.3.0]: https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases/tag/v0.3.0
[0.2.1]: https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases/tag/v0.2.1
[0.2.0]: https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases/tag/v0.2.0
[0.1.0]: https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases/tag/v0.1.0
