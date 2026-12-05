# Verification & Audit Checklist

Use this checklist before claiming ANY task is "done", "fixed", "refactored", or "audited". Never cut corners with a vague summary when complete detail and verification evidence are needed.

---

## 1. The Evidence Rule

A claim is **[Certain]** (or **[Pasti]**) ONLY when backed by direct evidence observed in this session:
- You ran a command after your final edit and inspected its real exit code & output, OR
- You directly read the exact source file, lockfile, or official documentation proving it.

Otherwise, mark the claim strictly as **[Likely]** (**[Kemungkinan]**) or **[Unsure]** (**[Belum yakin]**).

---

## 2. Pre-Completion Verification Checklist

### Implementation & Clean Code
- [ ] Every requirement from the refined prompt / locked PRD goal is implemented end to end (zero half-baked slices)
- [ ] Zero `// TODO`, `// implement later`, `... existing code ...`, stub functions, or dummy placeholder arrays pretending to be persistence
- [ ] Code lives in the right files matching existing conventions (ESM vs CJS, TS strictness, directory patterns)
- [ ] Unrelated files were **not** modified, renamed, or reformatted
- [ ] Temporary debug logs (`console.log`, `print`, `dd`), scratch files, and `.bak` files are completely removed

### Quality, UI, Data & Security
- [ ] Every imported package exists in dependencies (`package.json`, `requirements.txt`, `composer.json`, etc.) and every called API exists in the installed version
- [ ] Interactive UI views handle **Loading, Empty, Error, and Success** states plus submit button locking (`isSubmitting`)
- [ ] Database changes use new migrations + atomic transactions where multi-step consistency matters
- [ ] OWASP security guards verified: auth & ownership checks (anti-IDOR), parameterized queries, input validation, zero leaked secrets or `process.env` dumps

### Execution Verification
- [ ] Zero silent hardcoded mocks, skipped tests (`.skip`/`xit`), or weakened assertions hiding failures
- [ ] The strongest check available ran **after the final cleanup edit** (tests, type-check, build, runtime smoke test, lint) and passed
- [ ] Static build passing is **not** conflated with runtime/UI behavior passing

---

## 3. When Commands Cannot Run

In chat-only environments without terminal execution:
1. State explicitly: `I could not run terminal commands in this environment.`
2. Provide the exact copy-paste command(s) matching the user's OS/shell (PowerShell vs bash/zsh).
3. Describe the exact success output to look for and what to share if it fails.

---

## 4. Common Verification Commands by Stack

Always inspect `package.json`, `Makefile`, or CI workflows first for project-specific scripts:

| Stack | Run | Test | Build / Static check |
|---|---|---|---|
| Node / React / Next.js | `npm run dev` | `npm test` | `npm run build`, `npx tsc --noEmit`, `npm run lint` |
| Python / FastAPI / Django | `python main.py` / `uvicorn app.main:app --reload` | `pytest` | `python -m py_compile <file>.py`, `ruff check .` |
| Laravel / PHP | `php artisan serve` | `php artisan test` | `php -l <file>.php` |
| Flutter / Dart | `flutter run` | `flutter test` | `flutter analyze` |
| Go | `go run .` | `go test ./...` | `go vet ./...`, `go build ./...` |

---

## 5. Phrases Forbidden Without Observed Proof

Never write: *"should work"*, *"this will fix it"*, *"everything is done"*, *"fully tested"*, or *"100% secure"* unless proven by command output inspected after your final edit.

---

## 6. Detailed Change & Audit Report (For Audits, Refactors, or Multi-File Features)

When delivering non-trivial features, refactors, security audits, or whenever the user asks for full detail, always provide this complete structured report instead of a superficial summary:

### English Format
```markdown
## Change & Audit Report

### 1. Clarified Goal & Locked Scope
- **Active Goal:** <refined goal + chosen sensible defaults>
- **Scope Discipline:** <confirm untouched files remained clean; zero unrequested side edits>

### 2. File-by-File Changes
| File | Change Type | What Changed & Why |
|---|---|---|
| `src/...` | Created / Modified | <exact symbols modified and concrete behavior added> |

### 3. Quality, Design & Security Audit
| Area | Status | Concrete Check / Evidence |
|---|---|---|
| Clean Code & Completeness | `[PASS / N/A]` | Zero `TODO`s/stubs; shallow guards; DRY helpers verified |
| UI/UX & 4 UI States | `[PASS / N/A]` | Loading, empty, error, success & mobile layout checked |
| Data & Migration Safety | `[PASS / N/A]` | Parameterized queries, atomic transactions, paginated reads |
| Cybersecurity & Secret Shield | `[PASS / RISK]` | Auth/ownership checks verified; zero secrets echoed (`[REDACTED_SECRET]`) |

### 4. Verification Evidence
- **[Certain]** `<command ran after final edit>` → `<observed exit code and output summary>`
- **Not verified:** `<exact untested runtime/viewport/integration path>` → check with: `<exact command>`

### 5. Assumptions, Risks & Next Step
- **Assumptions:** <defaults chosen>
- **Next step:** <one concrete actionable next step>
```

### Format Bahasa Indonesia
```markdown
## Laporan Perubahan & Audit Lengkap

### 1. Tujuan Terkunci & Scope
- **Tujuan Aktif:** <tujuan hasil perapihan prompt + asumsi default>
- **Disiplin Scope:** <pastikan file di luar tugas tetap utuh; nol perubahan tak diminta>

### 2. Daftar Perubahan per File
| File | Aksi | Ringkasan Perubahan & Alasannya |
|---|---|---|
| `src/...` | Baru / Diubah | <fungsi/komponen yang diubah beserta perilaku konkretnya> |

### 3. Audit Kualitas, Desain & Keamanan
| Aspek | Status | Bukti Pemeriksaan Konkret |
|---|---|---|
| Clean Code & Kelengkapan | `[PASS / N/A]` | Nol `TODO`/placeholder; fungsi ringkas & rapi; nol dead code |
| UI/UX & 4 Status UI | `[PASS / N/A]` | Loading, empty, error, success & responsif mobile dicek |
| Keamanan Data & DB | `[PASS / N/A]` | Query terparameterisasi, transaksi atomik, paginasi aktif |
| Cybersecurity & Secret Shield | `[PASS / RISK]` | Cek kepemilikan/anti-IDOR aman; nol `.env`/kunci bocor |

### 4. Bukti Verifikasi Nyata
- **[Pasti]** `<perintah yang dijalankan setelah edit terakhir>` → `<kode keluar & ringkasan hasil asli>`
- **Belum dicek:** `<bagian yang belum bisa dites>` → cek dengan: `<perintah spesifik>`

### 5. Asumsi, Risiko & Langkah Selanjutnya
- **Asumsi:** <default yang dipilih>
- **Langkah berikutnya:** <satu langkah jelas selanjutnya>
```
