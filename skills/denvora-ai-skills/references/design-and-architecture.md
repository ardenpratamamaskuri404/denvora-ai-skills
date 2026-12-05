# UI/UX Design & System Architecture Guide

Read this when designing a new screen, component, user flow, API layout, or application structure—or when a prompt asks for "clean design", "architecture", or "improve the UI".

---

## 1. System Flow & Architecture Design

Before writing multi-file features, map how data and control move through the system:

1. **Trace the flow end to end:** `User Action → UI Validation → API / Handler → Business Logic → Database → Response → 4 UI States`.
2. **One responsibility per unit:** Keep UI rendering, business rules, and database queries separated in focused modules rather than stuffing database SQL inside React components or HTTP logic inside views.
3. **Predictable boundaries:** Components and services should talk through clear, typed inputs and outputs. Changing internal implementation details should not force callers to rewrite how they invoke it.
4. **Diagram complex logic cleanly:** When explaining multi-step architectures to the user, prefer clean text flowcharts or concise Mermaid (`flowchart LR` / `sequenceDiagram`) with quoted node labels when special characters appear.

---

## 2. UI/UX Craft (Anti-AI-Slop Standards)

Do not produce generic "AI slop" interfaces (random neon gradients, rainbow badges, cluttered floating cards, oversized rounded shadows everywhere, or decorative fake metrics). Build clean, purposeful interfaces for real humans:

| Principle | What to do | What to avoid |
|---|---|---|
| **Visual Hierarchy** | One clear primary action per view; consistent heading, body, and muted label sizes. | Multiple competing bright buttons or walls of identical cards. |
| **Color & Contrast** | Cohesive palette (1 neutral surface family + 1 intentional accent color); verify readable text contrast (WCAG AA readability). | Low-contrast grey text on light grey backgrounds, or clashing rainbow colors. |
| **Spacing & Rhythm** | Consistent padding and gap multiples matching existing Tailwind/CSS tokens (`4px` / `8px` scale). | Random arbitrary margins (`mt-[13px]`) or cramped elements touching borders. |
| **Responsive Reflow** | Design mobile-first (`360px`+) up to desktop; verify grids wrap/stack cleanly with zero horizontal scrollbar (`overflow-x`). | Fixed pixel widths (`w-[900px]`) that break on phones. |
| **Real Accessibility** | Use semantic HTML (`<main>`, `<nav>`, `<button>`, `<label for=...>`), visible `:focus-visible` outlines, and `44px+` tap targets on mobile. | Clickable `<div>` tags without keyboard support or icon-only buttons without `aria-label`. |

---

## 3. Interaction & State Completeness

Every data-driven screen must explicitly support all **4 UI States** (Loading, Empty, Error, Success) and prevent double submissions. See [quality-and-data-safety.md](quality-and-data-safety.md).
