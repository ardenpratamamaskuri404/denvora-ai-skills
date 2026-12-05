# UI/UX Design & System Architecture Guide

Read this whenever designing screens, components, user journeys, database/API architectures, or refactoring layouts—so output looks intentional, production-grade, and completely free of generic "AI slop".

---

## 1. System Flow & Architecture Design

Before writing multi-file features, map how data, validation, and control flow from user to storage and back:

### Standard Vertical Request Lifecycle
```text
User Action (UI Form / View)
  └─> Client UX Guard (isSubmitting lock, basic UX validation, preserve input on error)
       └─> HTTP / Action Boundary (Auth check, rate limit, strict schema validation)
            └─> Domain / Service Layer (Ownership/IDOR guard, pure business logic, pricing lookup)
                 └─> Data / Transaction Layer (Parameterized query, atomic transaction, pagination)
                      └─> Structured Response (Consistent JSON contract -> Loading / Empty / Error / Success)
```

### Architecture Separation Rules
1. **Strict responsibility boundaries:**
   - **UI / Components:** Render state, bind accessible events, and display validation/error feedback. Never write raw SQL, secret keys, or trusted price calculations inside UI components.
   - **Controllers / Route Handlers:** Parse & validate input schemas, enforce auth/permissions, call service functions, and map domain errors to clean HTTP codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`).
   - **Services / Domain Logic:** Contain reusable business rules, invariant checks, and multi-step orchestration independent of HTTP request objects.
   - **Data Access / Repositories:** Encapsulate parameterized database queries, joins (no N+1 loops), transactions, and cursor/offset pagination.
2. **Verify schema at boundaries:** Never assume `req.body` or external API payloads match expected types. Validate shapes at entry (`Zod`, `Valibot`, `Pydantic`, Laravel `FormRequest`) before business logic executes.
3. **Document complex flows accurately:** When proposing an architecture, diagram the flow clearly (clean ASCII or valid Mermaid `flowchart LR` / `sequenceDiagram` with quoted node labels containing parentheses/special chars).

---

## 2. UI/UX Craft (Anti-AI-Slop Rules)

Generic AI interfaces are immediately recognizable and painful to use: excessive neon gradients, glowing multi-color badges on everything, random card shadows, fake metrics, cramped spacing, and broken mobile layouts. Enforce deliberate human-centered design:

### Visual Hierarchy & Layout Discipline
- **One primary action per section/view:** Distinguish primary CTA (solid high-contrast fill), secondary actions (outline/subtle fill), and destructive actions (explicit danger confirmation). Never make 4 buttons compete at equal visual weight.
- **Intentional whitespace & grouping:** Group tightly related labels/inputs together (`gap-1.5` / `gap-2`), separate distinct sections generously (`gap-6` / `gap-8`), and give cards real breathing room (`p-4` to `p-6`).
- **Scannable content:** Keep body text lines comfortable (`max-w-prose` / `60ch–72ch`), align table numbers right (`tabular-nums`), and align labels consistently.

### Color, Contrast & Typography Scale
- **Cohesive palette:** Use 1 clean neutral family (surfaces, subtle `1px` borders, primary & muted ink) + at most 1 intentional accent color + semantic status colors (`success`, `warning`, `danger`) reserved strictly for real states. Never inject unrequested rainbow gradients.
- **Verified readability (WCAG AA):** Body text must achieve at least **4.5:1** contrast against its surface; large headings and interactive borders/icons at least **3:1**. Avoid light-grey placeholder-colored ink (`#A1A1AA`) for important body copy on white backgrounds.
- **Clear type scale:** Separate hierarchy clearly (e.g., Page Title `24px–30px Bold` → Section Heading `18px–20px Semibold` → Body `14px–16px Regular` → Metadata/Captions `12px–13px` → Code/IDs `monospace`).

### Complete Interactive States (All 7 Must Work)
Never style only the resting state! Every interactive control must handle:
1. **Default** (clear affordance—buttons look clickable, inputs look editable)
2. **Hover** (subtle surface/border shift without layout shift/jump)
3. **Focus-Visible** (`:focus-visible` high-contrast ring for keyboard Tab users—never set `outline: none` without a replacement ring)
4. **Active / Pressed** (tactile feedback)
5. **Disabled** (`opacity` reduction + `cursor-not-allowed` + ignored clicks)
6. **Loading** (inline spinner + `"Saving..."` text + disabled interaction so double-submit is impossible)
7. **Error** (clear red/danger border + inline text linked via `aria-describedby`, never color-only)

### Responsive & Mobile-First Rules
- Design cleanly from **360px phone** → **768px tablet** → **1280px+ desktop**.
- **Zero horizontal overflow (`overflow-x`):** Avoid fixed wide pixel widths (`width: 800px`); use `w-full max-w-...`, wrapping flex rows, or responsive grids (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3`).
- **Touch ergonomics:** Ensure buttons, links, checkboxes, and mobile nav controls have comfortable hit areas (`>= 44x44px` on touch screens).

### Semantic HTML & Accessibility Checklist
- Use real `<button type="button|submit">` for actions and `<a href="...">` for navigation—never `<div onClick>` without keyboard handlers/roles.
- Pair every `<input>`, `<select>`, and `<textarea>` with a visible `<label htmlFor="...">` (never rely on `placeholder` alone as the label).
- Give icon-only buttons a descriptive `aria-label` (e.g., `aria-label="Delete item"`).
- Put form validation and fetch errors in an accessible region (`role="alert"` or `aria-live="polite"`) and keep user-entered form values intact on error.

---

### Concrete Anti-AI-Slop Pattern Matrix

Catch and replace these common generic AI interface habits before finalizing any UI:

| Common AI Tell | Why it fails real users | Intentional Fix |
|---|---|---|
| **Default blue-purple / neon hero glow** | Signals a zero-identity template and hurts text legibility. | Derive colors from the project's actual brand/neutral surfaces; keep gradients only if serving clear hierarchy. |
| **Frosted glass (`backdrop-blur`) everywhere** | Blurs foreground and background together, flattening visual priority. | Keep surfaces crisp and solid; reserve translucency for at most 1–2 intentional overlay elements (e.g., sticky bar). |
| **Identical pill radii & floating shadows on every box** | Makes inputs, cards, badges, and primary buttons indistinguishable. | Differentiate radii (`rounded-md` inputs vs `rounded-xl` containers) and keep most cards flat with `1px` borders. |
| **Monotonous bento cards / uniform 3-step grids** | Forces real product content into artificial copy-paste shapes. | Match layout directly to content weight—highlight primary features clearly instead of making 6 identical icon cards. |
| **Dark-only theme without purpose** | Content-heavy tools often read worse in forced neon-dark palettes. | Match theme to product context or offer a clean light/dark system with verified WCAG contrast in both modes. |
| **Fake "Trusted By" logos or invented metrics** | Erodes trust immediately when placeholder logos/numbers have no backing. | Never fabricate testimonials, partner logos, or statistics; use real data or omit the section honestly. |

## 3. Data-Driven Screen Completeness

Every view loading remote or persisted data must wire all **4 UI States** (Loading, Empty, Error with retry, and Null-Safe Success) end to end. See [quality-and-data-safety.md](quality-and-data-safety.md) for exact rules and code patterns.
