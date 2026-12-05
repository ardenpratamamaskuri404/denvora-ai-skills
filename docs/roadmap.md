# Roadmap & Versioning

**denvora-ai-skills** follows [Semantic Versioning (`MAJOR.MINOR.PATCH`)](https://semver.org/):

- **PATCH (`0.2.x`)**: Security patches, wording clarifications, bug fixes, and targeted doc updates.
- **MINOR (`0.x.0`)**: New rules, reference guides, supported agents, test cases, or distribution channels.
- **MAJOR (`1.0.0+`)**: Stable milestone releases with verified behavior benchmarks and long-term spec stability.

---

## Release History & Future Roadmap

| Version | Status | Focus & Key Deliverables |
|---|---|---|
| **[v0.1.0](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases/tag/v0.1.0)** | Released (2026-11-10) | Core `SKILL.md` with 9 Golden Rules, confidence labels (`[Certain]`/`[Likely]`/`[Unsure]`), task scaling, core reference guides (`workflow.md`, `verification-checklist.md`, `debugging-protocol.md`, `beginner-communication.md`, `security-checklist.md`), universal CLI install layout, and initial test suite. |
| **[v0.2.0](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases/tag/v0.2.0)** | Released (2026-11-11) | Golden Rules #10–13 (anti-mock, local source inspection, OS/shell matching, secret awareness), `stack-pitfalls.md`, reproducible `tests/fixtures/`, bilingual report format (EN/ID), monochrome workflow diagram, and strict Markdown-only CI validator. |
| **[v0.2.1](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases/tag/v0.2.1)** | Released (2026-11-13) | Spec-Driven `prd-blueprint.md`, `tool-orchestration.md`, hardened Secret & Privacy Shield (`[REDACTED_SECRET]`), Kiro IDE/CLI & Steering support, and cleaned workflow diagram. |
| **v0.3.0** | **In Progress** | • **Prompt Refiner & Focus Lock:** Clarifies messy/vague prompts into structured goals and enforces anti-drift slice discipline<br>• **Design & Architecture (`design-and-architecture.md`):** Anti-AI-slop UI/UX craft, WCAG accessibility, responsive layout & system flow design<br>• **Clean Code & Data Safety (`quality-and-data-safety.md`):** DRY/shallow nesting, 4 UI states, DB migration & atomic transaction safety, safe refactoring<br>• **OWASP Cybersecurity (`security-checklist.md`):** Secure-by-default IDOR, SQLi/XSS/SSRF, path traversal & auth hardening<br>• **Change & Audit Reports + Session Handoff:** Structured post-task audit reporting and cross-session continuity<br>• **Expanded 22-Case Benchmark Suite (`B3`, `E3`, `V3`, `V4`, `H3`, `H4`, `H5`)** & **GitHub Packages / Wiki** |
| **v0.4.0** | Planned | **Empirical Benchmarks & Modern Stack Expansion:**<br>• Recorded Before/After benchmark scores in [`tests/results/`](../tests/results/TEMPLATE.md) across Antigravity, Claude Code, Cursor, and Kiro<br>• Expanded `stack-pitfalls.md` (Go, Rust, Docker/Compose, Prisma/Drizzle, Supabase/Firebase)<br>• Interactive npm CLI setup helper (`@ardenpratamamaskuri404/denvora-ai-skills`) |
| **v0.5.0** | Planned | **Modular Focus Profiles & Global Community:**<br>• Opt-in specialized checklists (Frontend Accessibility & Responsive Craft, Backend API & Auth Hardening, Pre-PR Code Review Mode)<br>• Community prompt templates in additional languages (ES, JP, FR, etc.)<br>• Automated benchmark comparison helper script for contributors |
| **v1.0.0** | Public Milestone | **Production-Proven Universal Standard:**<br>• Empirically verified hallucination & false-claim reduction backed by published benchmark baselines<br>• Full cross-agent verification matrix across leading IDEs and CLIs<br>• Long-term spec stability & multi-channel automated release pipeline |

---

## How Releases Work

1. All improvements are developed on a dedicated feature branch (e.g., `feat/v0.3-roadmap-and-polish`).
2. `npm run validate` validates YAML frontmatter, Markdown-only purity inside `skills/`, word limits, and internal links.
3. Changes are merged into `main` via Pull Request with updated entries in [`CHANGELOG.md`](../CHANGELOG.md).
4. Pushing a matching release tag (e.g., `v0.3.0`) triggers GitHub Actions to publish `.skill` / `.zip` release artifacts and the GitHub Package automatically.

Want to propose what goes into the next version? [Open a feature idea](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/issues/new?template=idea.yml).
