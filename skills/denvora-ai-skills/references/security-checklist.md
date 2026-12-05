# Cybersecurity & Pre-Launch Security Checklist

Apply the **Secure-by-Default Coding Guards** whenever writing backend endpoints, auth, file uploads, or external integrations—and run the full **Pre-Launch Audit Checklist** before deployment.

Report each item honestly as done, not applicable, or needs work. Never claim an app is "100% secure"; state exactly which controls were verified.

---

## 1. Secret & Privacy Shield (AI & Tool Safety)

- [ ] **No secret forwarding:** Secrets, API keys, tokens, and `.env` files are never passed to external tools, search queries, or protocol extensions.
- [ ] **Automatic redaction:** Any credentials appearing in logs or error traces are masked immediately as `[REDACTED_SECRET]`.
- [ ] **No environment dump:** No commands or scripts execute `printenv`, `process.env`, or dump system variables into chat or files.
- [ ] **Local privacy boundary:** All proprietary user data and credentials remain strictly on the local machine.

---

## 2. Secure-by-Default Coding Guards (OWASP Top 10)

### Access Control (Anti-IDOR & Privilege Escalation)
- [ ] Derive `userId` and roles strictly from verified server-side sessions or signed tokens—**never** trust `req.body.userId`, `req.query.role`, or client-sent prices/totals.
- [ ] Every protected read, update, and delete checks **both** authentication (logged in) **and** resource ownership (`record.userId === session.userId` or verified admin role).

### Injection & Path Traversal Prevention
- [ ] Database queries use parameterized statements or safe ORM bindings—never raw SQL/NoSQL string concatenation.
- [ ] Never pass unsanitized user input to shell execution (`exec`, `spawn` with `shell: true`), `eval()`, `new Function()`, or dynamic `require()`.
- [ ] File uploads/downloads validate extension/MIME type + size limits and resolve paths safely (`path.resolve` boundary check) to prevent `../` path traversal.
- [ ] User-generated HTML/text is escaped cleanly (avoid `dangerouslySetInnerHTML`, `{!! !!}`, `v-html` without strict sanitization).

### Authentication, Sessions & SSRF
- [ ] Passwords use strong slow hashes (`argon2` or `bcrypt`), never plain text or fast hashes (`MD5`/`SHA256`).
- [ ] JWT/session secrets are strong (`>= 32` random bytes from env), tokens have bounded expiration, cookies set `HttpOnly`, `Secure`, and `SameSite`.
- [ ] Webhook signatures or sensitive token checks use constant-time comparison (`crypto.timingSafeEqual`).
- [ ] Server-side URL fetchers reject private/loopback IP ranges (`127.0.0.1`, `localhost`, `169.254.169.254`, `10.0.0.0/8`) to prevent SSRF.

### Supply-Chain & Dependency Defense
- [ ] Every added package name is verified on its official registry (prevents AI typosquatting / slopsquatting attacks).
- [ ] Unverified remote shell scripts (`curl ... | bash`) are never executed.

---

## 3. Pre-Launch Security Audit Checklist

### Secrets in Code & Repository
- [ ] No API keys, passwords, tokens, or database URLs are hard-coded in source files
- [ ] Secrets live in `.env` and `.env` is listed in `.gitignore`
- [ ] A `.env.example` exists with placeholder values only
- [ ] No secrets in git history (if one was committed, tell the user to **rotate the key**; deleting it later is not enough)
- [ ] Frontend bundle (`NEXT_PUBLIC_` / `VITE_`) contains zero private server secrets

### Configuration, Headers & Cost Protection
- [ ] Debug mode is off in production (`APP_DEBUG=false`, `DEBUG=False`, `NODE_ENV=production`)
- [ ] CORS allows only trusted origins, never `*` with `credentials: true`
- [ ] Security headers enabled (`Content-Security-Policy`, `X-Frame-Options` / `frame-ancestors`, `X-Content-Type-Options: nosniff`, `Strict-Transport-Security` via HTTPS)
- [ ] Error responses to users never leak stack traces, SQL errors, or internal paths
- [ ] Auth endpoints (login, OTP, password reset) and paid APIs (AI, email, SMS) have rate limiting
- [ ] Dependency security audit executed (`npm audit`, `pip-audit`, `composer audit`) and findings reported honestly

If you cannot verify an item (such as cloud firewall or production DNS settings), list it under **Not verified** with exact instructions for the user.
