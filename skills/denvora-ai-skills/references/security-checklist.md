# Cybersecurity & OWASP Security Audit Guide

Apply **Inline Security Guards** automatically whenever writing auth, endpoints, file uploads, database queries, or external requests—and execute the **Full Security Audit Protocol** only when the user explicitly requests a security review, codebase audit, or pre-launch check.

Report every real finding strictly from inspected source code and verified local tests. Never claim an app is "100% secure"—state only the exact controls verified.

## Operating Modes & Safe Verification Boundary

- **Inline Guards (default for coding tasks):** Apply Secret Shield and OWASP coding guards cleanly without rewriting unrelated files or running full-repo audit scans.
- **Full Audit Mode (when user asks for audit / pre-launch review):** Inspect every relevant trust boundary systematically and deliver a severity-ranked Audit Report.
- **Source-First Evidence Rule:** Every confirmed finding must trace a real path: `Untrusted Principal/Input → Trust Boundary Crossed → Unsanitized Operation → Concrete Impact → Smallest Safe Fix`. Speculation without a concrete code path belongs under **Not verified**, never as a confirmed vulnerability.
- **Safe Local-Only Verification:** Never probe live deployed endpoints, external third-party APIs, or production databases to test exploits. Reproduce and verify fixes strictly against isolated local fixtures with dummy credentials.

---

## 1. Secret & Privacy Shield (AI & Tool Safety)

- [ ] **No secret forwarding:** Secrets, API keys, tokens, and `.env` files are never passed into external tools, web searches, or protocol extensions.
- [ ] **Automatic redaction:** Any credentials encountered in logs, stack traces, or pasted snippets are masked immediately as `[REDACTED_SECRET]`.
- [ ] **No environment dump:** Never execute `printenv`, `env`, `process.env` dumps, or paste secret file contents into chat or committed files.
- [ ] **Local privacy boundary:** Proprietary source config and credentials stay strictly on the user's machine.

---

## 2. Secure-by-Default Coding Guards (Concrete Vulnerable vs. Secure Patterns)

### A. Broken Access Control / IDOR (OWASP A01)
Never trust client-supplied user IDs, roles, or prices (`req.body.userId`, `req.body.role`, `req.body.price`). Always resolve identity from the verified server session/JWT and enforce ownership at the query level:

```js
// VULNERABLE (IDOR): anyone logged in can delete another user's order
await db.orders.delete({ where: { id: req.params.id } });

// SECURE: verify session identity AND ownership in the query
const deleted = await db.orders.deleteMany({
  where: { id: req.params.id, userId: req.session.userId },
});
if (deleted.count === 0) return res.status(404).json({ error: "Order not found" });
```

### B. Mass Assignment Protection
Never pass raw `req.body` directly into ORM `.create()` or `.update()`. Explicitly pick validated allowlisted fields:

```js
// VULNERABLE: attacker sends { email: "...", role: "admin" }
await User.create(req.body);

// SECURE: explicit allowlist from validated schema
const { name, email } = parsedSchema.data;
await User.create({ name, email, role: "member" });
```

### C. SQL, Command Injection & Path Traversal (OWASP A03)
- **Parameterized queries only:** Always use placeholders (`$1`, `?`) or ORM query builders. Never build SQL strings with template literals (`SELECT * FROM users WHERE name = '${input}'`).
- **No unsanitized shell commands:** Avoid `exec("cmd " + input)`. Use safe argument arrays (`execFile("convert", [safePath])`, `shell: false`) or built-in libraries.
- **No `eval()` / `new Function()` / raw HTML injection:** Escape output cleanly; avoid `dangerouslySetInnerHTML`, `{!! !!}`, or `v-html` on user-controlled strings (sanitize strictly with `DOMPurify` if rich HTML is explicitly required).
- **Path Traversal Prevention (`../`):** Always resolve user file paths and enforce prefix containment inside the intended upload directory:
  ```js
  const safeRoot = path.resolve(UPLOAD_DIR);
  const target = path.resolve(safeRoot, path.basename(userFileName));
  if (!target.startsWith(safeRoot + path.sep)) throw new Error("Forbidden path");
  ```

### D. Authentication, Sessions, CSRF & SSRF (OWASP A07 / A10)
- **Password hashing:** Always use `argon2` or `bcrypt` (cost `>= 10–12`), never plaintext, `MD5`, or unsalted `SHA256`.
- **Tokens & Cookies:** Session cookies must use `HttpOnly`, `Secure` (in prod HTTPS), and `SameSite=Lax|Strict`. Signing secrets must be `>= 32` random bytes from `.env` with bounded token TTL (`expiresIn`).
- **Timing-Safe Comparisons:** Compare webhook HMAC signatures or reset tokens with `crypto.timingSafeEqual`, never `===`.
- **SSRF Defense:** If the backend fetches user-provided URLs (avatars, webhooks, previews), allow only `https:`/`http:` and resolve DNS to block private/loopback IP ranges (`127.0.0.1`, `localhost`, `169.254.169.254`, `10.0.0.0/8`, `192.168.0.0/16`).

### E. Supply Chain & Dependency Hygiene
- Verify every package name on the real registry before adding it (prevents AI-hallucinated *slopsquatting* / typosquatting malware).
- Reject unverified `curl ... | bash` remote execution scripts.

---

## 3. Pre-Launch Security Audit Checklist

### Secrets in Code & Git
- [ ] Zero hardcoded API keys, passwords, JWT secrets, or connection strings in source files
- [ ] `.env` is ignored in `.gitignore` and `.env.example` holds placeholder names only
- [ ] Zero secrets in git history (if leaked previously, instruct user to **rotate the key immediately**)
- [ ] Public client bundles (`NEXT_PUBLIC_`, `VITE_`) expose zero secret keys

### Headers, Configuration & Abuse Protection
- [ ] Production debug flags disabled (`APP_DEBUG=false`, `DEBUG=False`, `NODE_ENV=production`)
- [ ] Strict CORS allowlist (never `origin: "*"` together with `credentials: true`)
- [ ] Security headers active: `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` (or `CSP frame-ancestors`), `Referrer-Policy: strict-origin-when-cross-origin`, `Strict-Transport-Security`
- [ ] Error handlers strip stack traces, SQL messages, and filesystem paths from public responses
- [ ] Rate limiting applied on login, OTP, password reset, registration, and paid/AI API routes
- [ ] Dependency audit run (`npm audit`, `pip-audit`, `composer audit`) and exact vulnerabilities reported

---

## 4. Cybersecurity Audit Report Format (When Auditing Code)

When performing a security audit, rank every real finding by severity (`Critical` / `High` / `Medium` / `Low`) with verified `file:line` references—never fabricate uninspected issues:

```text
Security Audit Summary
- Scope Audited: <exact files/directories inspected>
- Findings:
  1. [HIGH] Broken Access Control (IDOR) — src/routes/orders.js:28
     - Principal & Boundary: Authenticated customer calling DELETE /api/orders/:id crosses into other tenants' rows.
     - Issue: Deletes order by req.params.id without verifying req.session.userId ownership.
     - Impact: Any logged-in user can delete another customer's orders.
     - Fix: Filter query by { id: req.params.id, userId: req.session.userId } and verify session first.
- Passed Controls: <checked items with file paths>
- Not Verified / Environment: <hosting TLS, cloud firewall, DB backup checks + commands>
```
