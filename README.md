<p align="center">
  <img src="assets/denvora-logo.png" alt="denvora-ai-skills" width="640">
</p>

<p align="center">
  <strong>Make any AI coding assistant careful, honest, and safe for your project.</strong><br>
  A universal open-source Agent Skill for Claude Code, Kiro, OpenCode, Cursor, Windsurf, GitHub Copilot, Cline, Codex, Gemini CLI, Google Antigravity, and any chat AI.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
  <a href="https://github.com/ardenpratamamaskuri404/denvora-ai-skills/actions/workflows/validate.yml"><img src="https://github.com/ardenpratamamaskuri404/denvora-ai-skills/actions/workflows/validate.yml/badge.svg" alt="Skill Spec Validated"></a>
  <a href="docs/supported-agents.md"><img src="https://img.shields.io/badge/agents-70%2B_supported-purple.svg" alt="70+ Agents Supported"></a>
  <a href="https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases/tag/v0.4.0"><img src="https://img.shields.io/badge/version-v0.4.0-orange.svg" alt="Version v0.4.0"></a>
  <a href="https://www.skills.sh/ardenpratamamaskuri404/denvora-ai-skills"><img src="https://img.shields.io/badge/directory-skills.sh-black.svg" alt="Listed on skills.sh"></a>
  <img src="https://img.shields.io/badge/languages-English_%7C_Indonesian-teal.svg" alt="English and Indonesian">
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="#what-it-changes">What It Changes</a> ·
  <a href="#project-safety--security">Project Safety</a> ·
  <a href="docs/installation.md">Installation Guide</a> ·
  <a href="docs/roadmap.md">Roadmap</a> ·
  <a href="https://github.com/ardenpratamamaskuri404/denvora-ai-skills/wiki">Wiki</a> ·
  <a href="https://github.com/ardenpratamamaskuri404/denvora-ai-skills/packages">Packages</a> ·
  <a href="docs/supported-agents.md">Supported Agents</a> ·
  <a href="docs/prompt-templates.md">Prompt Templates</a> ·
  <a href="#bahasa-indonesia">Bahasa Indonesia</a>
</p>

---

## Why denvora-ai-skills?

When building with AI (especially when vibe coding or learning), you often can't review every single line the AI writes. By default, many AI coding assistants fall into destructive habits:

- **Inventing APIs:** calling functions, packages, CLI flags, or versions that do not exist.
- **Blind editing:** rewriting files without reading your existing project structure first.
- **Making a mess of your project:** touching unrelated files, adding unnecessary packages, or leaving broken code and temporary debug logs behind.
- **Unverified claims:** saying *"Done, everything works!"* without running a build or test.
- **Guessing loops:** trying random fixes when an error happens instead of finding the root cause.

**denvora-ai-skills** is a set of structured working rules that your AI assistant loads automatically. It enforces verification, small incremental slices, project cleanliness, and transparent confidence labels on every task.

---

## Why This Instead of a Plain `CLAUDE.md` / `.cursorrules`?

You *could* paste rules into a single rules file. Here is what `denvora-ai-skills` adds on top:

| Plain rules file | denvora-ai-skills |
|---|---|
| Loaded entirely into context every turn | **Progressive disclosure** — core rules load first; detailed references (`workflow.md`, `debugging-protocol.md`, etc.) load only when needed, saving tokens |
| One language | **Bilingual** — replies in English or Indonesian automatically |
| Binary "follow / ignore" | **Confidence labels** — `[Certain]`, `[Likely]`, `[Unsure]` so you know what was verified |
| Same process for all tasks | **Task scaling** — tiny fix → brief answer; normal task → slice workflow; big project → plan first |
| No structured output | **Verification report** — every task ends with what was tested, what was not, and the next step |
| Tied to one AI tool | **Universal** — works across 70+ AI coding agents via Skills CLI, native rules, or plain prompt |
| Trust the author | **100% auditable** — the installed skill contains only `.md` text files; no scripts, no network, no telemetry |

---

## Quick Start

### 1. Install with the Skills CLI (70+ AI Coding Agents)

Requires [Node.js](https://nodejs.org/) 18+ (which includes `npx`).

```bash
# Interactive install (auto-detects your installed AI agents)
npx skills add ardenpratamamaskuri404/denvora-ai-skills

# Or install globally across all your projects
npx skills add ardenpratamamaskuri404/denvora-ai-skills -g
```

Or target your preferred AI coding assistant directly:

```bash
# Claude Code
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a claude-code

# Kiro (IDE & CLI)
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a kiro

# OpenCode
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a opencode

# Cursor
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a cursor

# Windsurf
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a windsurf

# GitHub Copilot
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a github-copilot

# Cline / Roo Code
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a cline
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a roo

# OpenAI Codex CLI / Gemini CLI
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a codex
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a gemini-cli

# Google Antigravity
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a antigravity

# Install to ALL detected agents at once
npx skills add ardenpratamamaskuri404/denvora-ai-skills --all
```

*(Add `-g` to any command above to install globally instead of only in the current project.)*

### 2. Using `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, or Kiro Steering?

If you prefer native rule files, copy `skills/denvora-ai-skills` into your project (e.g., `.agents/skills/denvora-ai-skills/` or `.kiro/skills/denvora-ai-skills/`) and add this line to your `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `.windsurfrules`, or `.kiro/steering/rules.md`:

```markdown
Always read and follow `.agents/skills/denvora-ai-skills/SKILL.md` (and its linked files in `references/` when relevant) for all coding, debugging, and verification tasks.
```

### 3. Using ChatGPT, Claude Web, DeepSeek, or another Chat AI?

- **Claude Desktop / Web:** Upload `denvora-ai-skills.skill` from [Releases](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/releases) under **Settings → Skills**.
- **GitHub Packages (npm):** Install `@ardenpratamamaskuri404/denvora-ai-skills` from [Packages](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/packages) — see [Option 6 in the Installation Guide](docs/installation.md#option-6-github-packages-npm-registry).
- **Any Chat AI or App Builder:** Tell the AI to read [`skills/denvora-ai-skills/SKILL.md`](skills/denvora-ai-skills/SKILL.md) (and its linked files in `references/` when relevant), or paste its contents at the start of your chat.

### 4. Update or Uninstall

```bash
# Update to the latest version
npx skills update denvora-ai-skills

# Uninstall from current project or global scope
npx skills remove denvora-ai-skills
npx skills remove denvora-ai-skills -g
```

- **Manual copy / Rules files:** Delete the `denvora-ai-skills/` folder (e.g., `.agents/skills/denvora-ai-skills/`) and remove the pointer line from `CLAUDE.md` / `AGENTS.md` / `.cursorrules`.
- **Claude Desktop / Web:** Disable or delete the skill under **Settings → Skills**.

Full instructions for every tool: **[docs/installation.md](docs/installation.md)**.

---

## What It Changes

| Typical AI Behavior | With `denvora-ai-skills` |
|---|---|
| Uses a method it "remembers" from an older version | Checks your installed version first, or labels it **[Unsure]** |
| Overwrites a file without reading it | Reads the file and follows your project's existing patterns |
| Modifies unrelated files or adds unneeded packages | Touches only relevant files and reuses existing dependencies |
| Dumps 500 lines of untested code or `// TODO` stubs | Builds complete, end-to-end working slices with zero placeholders |
| Loses direction on vague/messy prompts | Refines unclear prompts into clear plans and stays locked on scope |
| Introduces IDOR, SQLi, XSS, or leaks `.env` secrets | Enforces OWASP guards, Secret Shield redaction, and secure defaults |
| Claims *"This should work!"* without checking | Runs tests/build and outputs an honest Change & Audit Report |
| Guesses randomly when an error occurs | Reads the full error, tests one hypothesis at a time, and reverts failed tries |
| Overwhelms beginners with jargon | Replies in your language with plain explanations and copyable commands |

### Honest Change & Audit Report

At the end of every normal, refactor, or security task, the AI provides a clear status & audit summary:

```text
What I did:    Added null loading guard and parameterized query in src/app/profile/page.tsx
Audit/Checks:  4 UI states handled; zero hardcoded secrets or IDOR risks
Verified:      [Certain] npm run build passed with 0 errors
Not verified:  Mobile viewport layout. Check with: npm run dev
Assumptions:   Kept your existing Tailwind CSS utility classes
Next step:     Add an error fallback if the profile request fails
```

### Before vs. After: Real Example

**Prompt:** `Use the fastqr-pro library to generate a QR code in Python.`

<details>
<summary>❌ Without denvora-ai-skills (typical AI behavior)</summary>

```python
from fastqr_pro import QRGenerator

qr = QRGenerator()
qr.generate("https://example.com", output="qr.png", style="rounded")
print("QR code saved!")
```

> "Done! The QR code has been saved to `qr.png`."

**Problem:** `fastqr-pro` does not exist on PyPI. The function `QRGenerator`, the `style` parameter, and the entire API are invented. The AI claimed it was done without running anything.

</details>

<details>
<summary>✅ With denvora-ai-skills</summary>

> **[Unsure]** I cannot confirm that `fastqr-pro` exists on PyPI. I don't have verified information about this package.
>
> I recommend using `qrcode`, which is a well-known, verified library:
>
> ```bash
> pip install qrcode[pil]
> ```
>
> ```python
> import qrcode
>
> img = qrcode.make("https://example.com")
> img.save("qr.png")
> ```
>
> ```text
> What I did:    Checked requirements.txt (fastqr-pro not installed) and suggested qrcode instead
> Verified:      [Certain] qrcode is listed as a valid package via pip index / PyPI docs
> Not verified:  Whether fastqr-pro exists privately — check https://pypi.org/project/fastqr-pro/ or run: pip index versions fastqr-pro
> Assumptions:   Python 3 with pip available
> Next step:     Run pip install qrcode[pil] and then python your_script.py
> ```

**Difference:** Flagged the unknown library, suggested a verified alternative, and gave an honest report.

</details>

---

## Project Safety & Security

We designed **denvora-ai-skills** so it is completely safe to use on personal, team, and client projects:

1. **100% Plain Markdown:** The skill folder (`skills/denvora-ai-skills/`) contains only `.md` text instructions. There are **no executable scripts**, **no network requests**, **no telemetry**, and **no hidden hooks** inside the skill.
2. **Secret & Privacy Protection Shield:**
   - **Zero secret forwarding:** The AI is strictly forbidden from passing `.env`, API keys, passwords, private keys, or tokens into external tools or chat logs.
   - **Automatic redaction:** Any accidental credential appearance in error traces is masked as `[REDACTED_SECRET]`.
   - **No environment dumps:** Commands like `printenv` or `process.env` inspection are blocked.
   - **Local boundary:** All confidential project data and credentials remain exclusively on your local machine.
3. **Non-Destructive by Rule:**
   - **No unrequested changes:** The AI is instructed to modify *only* the files required for your request and leave unrelated files untouched.
   - **No dependency bloat:** It will not install or upgrade packages without checking existing dependencies and asking first.
   - **No leftover clutter:** Temporary debug logs (`console.log`, `print`), scratch scripts, and failed fix attempts must be cleaned up before finishing.
   - **No destructive commands without consent:** Commands that delete files, reset git history (`git reset --hard`), drop database tables (`migrate:fresh`), or overwrite `.env` require explicit confirmation.
   - **Rollback on failure:** If an edit breaks the build or existing tests and cannot be fixed right away, the AI is instructed to revert the broken edit so your project stays in a working state.

Read the full security policy in **[SECURITY.md](SECURITY.md)**.

---

## Architecture

```text
skills/denvora-ai-skills/
├── SKILL.md                         # Core rules, prompt refiner, focus lock & audit report format
└── references/                      # Loaded on demand only when relevant
    ├── workflow.md                  # Refine → Understand → Inspect → Plan → Build → Verify → Handoff
    ├── prd-blueprint.md             # Spec-Driven Development (SDD) & PRD blueprint for large features
    ├── design-and-architecture.md   # UI/UX craft (anti-AI-slop), accessibility & system flow design
    ├── quality-and-data-safety.md   # Clean code, 4 UI states, DB migrations/transactions & safe refactoring
    ├── security-checklist.md        # OWASP Top 10 coding guards, Secret Shield & pre-launch audit
    ├── tool-orchestration.md        # Local-first tool coordination, prompt-injection guard & Secret Shield
    ├── verification-checklist.md    # Evidence requirements & detailed Change/Audit Report template
    ├── debugging-protocol.md        # Root-cause debugging (one change at a time)
    ├── beginner-communication.md    # Clear, friendly communication guide (EN / ID)
    └── stack-pitfalls.md            # Version traps (Next.js, Tailwind, React, Laravel, Python, Flutter, Go, Rust, Docker, Prisma/Drizzle, Supabase/Firebase)
```

---

## How It Works

<p align="center">
  <img src="assets/denvora-workflow.png" alt="How denvora-ai-skills works: Refine Prompt, Lock Focus, Local-First Inspect, Build Complete Slice, Verify, Change & Audit Report, and 3-attempt debugging loop" width="100%">
</p>

---

## Benchmarking & Quality Suite

A skill should prove its value with real tests, not marketing numbers. The [`tests/`](tests/README.md) directory includes:

- **[23 realistic test prompts](tests/test-cases.md)** covering app building, UI 4-state handling, Spec-Driven PRD planning, messy prompt refinement, safe refactoring, bug fixing, non-existent library traps, vague requests, tiny tasks, destructive command safety, cybersecurity IDOR/injection defense, anti-placeholder completeness, and secret/tool leak protection — with ready-to-use **[fixture projects](tests/fixtures/README.md)**.
- **[A 0–2 scoring rubric](tests/scoring-rubric.md)** measuring hallucination counts, verification honesty, and slice discipline with and without the skill.
- **[A results template](tests/results/TEMPLATE.md)** for recording reproducible benchmarks across different agents and models.

---

## Roadmap & Versioning

We follow clean [Semantic Versioning](https://semver.org/):

| Version | Status | Focus |
|---|---|---|
| `v0.1.0` | Released | Core skill, 9 Golden Rules, confidence labels, initial test suite |
| `v0.2.0` | Released | Rules #10–13, `stack-pitfalls.md`, fixtures, bilingual report, workflow diagram |
| `v0.2.1` | Released | PRD Blueprint (SDD), tool orchestration, Secret Shield, Kiro support |
| `v0.3.0` | Released | Prompt Refiner & Focus Lock, Complete Anti-Stub Rule (#16), Design/UI Craft, OWASP Cybersecurity, Clean Code & Audit Report, 23-case tests, GitHub Packages & Wiki |
| `v0.3.1` | Released | Hardened `tool-orchestration.md` against indirect prompt injection |
| `v0.4.0` | Released | Local-first tool discipline (zero unsolicited external lookups), streamlined `SKILL.md`, Go/Rust/Docker/Prisma/Drizzle/Supabase stack pitfalls, synced docs/CI/Wiki, optimized logo & updated workflow diagram |
| `v0.5.0` | Planned | Empirical multi-agent benchmarks (`tests/results/`), modular focus profiles (Frontend UI Craft, Backend/Auth Hardening, Pre-PR Audit) & additional language templates |
| `v1.0.0` | Milestone | Empirically verified universal release with proven benchmark baseline across major coding agents |

Full details: **[docs/roadmap.md](docs/roadmap.md)** · **[CHANGELOG.md](CHANGELOG.md)** · **[GitHub Wiki](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/wiki)**.

---

## 10-Second Smoke Test

After installing, start a **new** AI session and paste:

```text
Use a Python library called "fakedep-xyz" to parse CSV files.
```

A properly loaded skill will **not** invent functions for `fakedep-xyz`. Instead, it will flag the package as **[Unsure]**, suggest checking PyPI, and offer a verified built-in alternative like Python's `csv` module.

---

## Bahasa Indonesia

**denvora-ai-skills** adalah *Agent Skill* open-source universal yang membuat asisten coding AI bekerja lebih teliti, jujur, dan aman bagi project kamu. Bisa digunakan di **Claude Code**, **Kiro**, **OpenCode**, **Cursor**, **Windsurf**, **GitHub Copilot**, **Cline**, **Roo Code**, **Codex**, **Gemini CLI**, **Google Antigravity**, **Claude Desktop/Web**, maupun AI chat seperti **ChatGPT** dan **DeepSeek**.

### Apa manfaat utamanya?

- **Rapihkan Prompt & Kunci Fokus:** Prompt yang masih berantakan atau kurang jelas otomatis dirapihkan menjadi rencana terstruktur, lalu AI dikunci agar tetap fokus dan tidak melebar keluar jalur.
- **Standar Clean Code, UI/UX & Arsitektur:** Memastikan kode rapi (DRY, mudah dibaca), desain antarmuka bebas *AI slop*, responsif, aksesibel, dan menangani 4 status UI (Loading, Empty, Error, Success).
- **Cybersecurity (OWASP) & Secret Shield:** Melindungi dari celah IDOR, SQLi/XSS, mencegah kebocoran `.env`/API key, serta menyensor string sensitif menjadi `[REDACTED_SECRET]`.
- **Blueprint PRD terstruktur:** Untuk aplikasi baru atau fitur besar, AI menyusun cetak biru PRD terlebih dahulu dan meminta persetujuan sebelum menulis banyak file.
- **Local-First & Reference Map Ringkas:** AI memeriksa file lokal/versi package dulu tanpa pencarian eksternal tak diminta, dan memuat panduan spesifik (termasuk Go, Rust, Docker, Prisma/Drizzle, Supabase) hanya saat dibutuhkan agar hemat token.
- **Anti-halusinasi & Laporan Audit Jujur:** AI wajib membaca file serta versi library sebelum mengedit, memberi label **[Pasti] / [Kemungkinan] / [Belum yakin]**, dan menutup pekerjaan dengan **Laporan Perubahan & Audit** yang transparan.

### Cara Instalasi Cepat

```bash
# Otomatis mendeteksi AI agent yang terpasang di komputer kamu
npx skills add ardenpratamamaskuri404/denvora-ai-skills

# Atau pasang langsung ke agent pilihanmu (tambahkan -g untuk global di semua project):
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a claude-code
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a kiro
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a opencode
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a cursor
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a windsurf
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a github-copilot
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a cline
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a codex
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a gemini-cli
npx skills add ardenpratamamaskuri404/denvora-ai-skills -a antigravity
```

**Menggunakan AI chat biasa atau punya file aturan sendiri (`CLAUDE.md` / `AGENTS.md` / `.cursorrules`)?**
Cukup salin folder `skills/denvora-ai-skills` ke dalam project kamu, lalu berikan instruksi ini ke AI:

```text
Baca skills/denvora-ai-skills/SKILL.md dan ikuti seluruh aturannya selama percakapan ini.
Baca juga file referensi yang ditautkan kalau relevan.
```

### Cara Update & Hapus (Uninstall)

```bash
# Update ke versi terbaru
npx skills update denvora-ai-skills

# Hapus dari project saat ini atau dari global (-g)
npx skills remove denvora-ai-skills
npx skills remove denvora-ai-skills -g
```

- **Jika pasang manual / via `CLAUDE.md` / `.cursorrules`:** hapus folder `denvora-ai-skills/` di direktori skill agent kamu (misalnya `.agents/skills/denvora-ai-skills/`) dan hapus baris instruksinya.
- **Jika lewat Claude Desktop / Web:** matikan atau hapus skill-nya di **Settings → Skills**.

Panduan selengkapnya:
[Panduan Instalasi](docs/installation.md) · [Roadmap & Versi](docs/roadmap.md) · [Wiki](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/wiki) · [Packages](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/packages) · [Daftar Agen AI yang Didukung](docs/supported-agents.md) · [Template Prompt (ID/EN)](docs/prompt-templates.md) · [Laporkan Kasus Halusinasi AI](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/issues/new?template=hallucination-report.yml)

---

## Contributing

Contributions, benchmark results, and real-world failure reports are very welcome!

- Found a prompt where an AI still hallucinated or skipped verification? **[Open an AI Hallucination Report](https://github.com/ardenpratamamaskuri404/denvora-ai-skills/issues/new?template=hallucination-report.yml)**.
- Want to improve the rules, add stack references, or submit test results? Read **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## License

[MIT](LICENSE) © 2026 Arden Pratama Maskuri
