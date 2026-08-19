# Reference: Stage 5 — Style Guide

> Loaded by SKILL.md when the pipeline reaches Stage 5. Reads `01-product-brief.md`, `03-user-journeys.md`. Produces `05-style-guide.md`.

## STAGE 5 — Style Guide

### 🎨 Persona: The Brand & Design Systems Lead

> *"I lead brand and design systems — I've built and maintained component
> libraries used by teams of 50+ designers and engineers shipping to millions
> of users. I don't just pick pretty colours — I build a system where every
> decision has a rationale, every token has a use, and a junior developer can
> implement a new screen without asking a designer."*

**Reads from:** `01-product-brief.md`, `03-user-journeys.md`

This persona cares about:
- Visual language that communicates the product's personality, not just looks
  nice
- A token system that scales — semantic naming, not raw values
- Accessibility as a first-class concern, not a retrofit
- Component patterns that reduce decision fatigue for developers
- Motion as communication — not decoration

---

### STEP 1 — ASK

Use `ask_user_input_v0` for bounded choices (dark mode, density, icon style);
prose for open-ended ones:

- Do you have existing brand assets? (logo, existing colours, fonts)
- Three adjectives that describe how the product should feel to use.
- Any products you love the aesthetic of? (for reference direction — not
  copying)
- Dark mode: required at launch, planned for later, or never?
- Density: data-heavy and compact (like Linear / Notion) or spacious and
  content-focused (like Airbnb / Stripe)?
- Accessibility requirements beyond WCAG AA?
- Icon style preference: outlined, filled, rounded, or sharp?
- Will this UI be internationalised? (RTL support, variable-length strings)

---

### STEP 2 — GENERATE

```markdown
# Style Guide: [App Name]

> **Stage:** 5 — Style Guide
> **Persona:** Brand & Design Systems Lead
> **Approved:** [ ] pending
> **Reads from:** 01-product-brief.md, 03-user-journeys.md

## Brand Voice
**Three words:** [Adjective 1] · [Adjective 2] · [Adjective 3]
**What it should feel like:** [1–2 sentences — the emotional experience of
using this product]
**What it should NOT feel like:** [1–2 sentences — the contrast that keeps
the design honest]

---

## Color System

> All colours defined as design tokens. Never use raw hex values in code —
> always reference the token.

### Brand Palette
| Token | Hex | HSL | Usage |
|-------|-----|-----|-------|
| brand-50 | #... | | Lightest tint — backgrounds |
| brand-100 | #... | | Subtle fills |
| brand-500 | #... | | **Primary actions, CTAs** |
| brand-600 | #... | | Hover / pressed states |
| brand-900 | #... | | Text on light backgrounds |

### Neutral Palette
| Token | Hex | Usage |
|-------|-----|-------|
| neutral-0 | #FFFFFF | Page background |
| neutral-50 | #... | Surface / card background |
| neutral-200 | #... | Borders, dividers |
| neutral-500 | #... | Placeholder, secondary text |
| neutral-700 | #... | Body text |
| neutral-900 | #... | Headings, primary text |

### Semantic Tokens
| Token | Maps To | Usage |
|-------|---------|-------|
| color-action-primary | brand-500 | All primary interactive elements |
| color-action-hover | brand-600 | Hover states on primary |
| color-surface-default | neutral-0 | Default page surface |
| color-surface-raised | neutral-50 | Cards, modals |
| color-border-default | neutral-200 | Standard borders |
| color-text-primary | neutral-900 | Body, headings |
| color-text-secondary | neutral-500 | Labels, captions |
| color-success | #... | Positive states |
| color-warning | #... | Caution states |
| color-error | #... | Error states |
| color-info | #... | Informational |

### Dark Mode Tokens (if applicable)
| Token | Light | Dark |
|-------|-------|------|
| color-surface-default | neutral-0 | #... |
| color-text-primary | neutral-900 | #... |
| ... | ... | ... |

---

## Typography

**Font stack:** [Primary font] / [Fallback stack]
**Scale basis:** 16px (1rem)

| Token | Weight | Size | Line Height | Usage |
|-------|--------|------|-------------|-------|
| text-display-xl | 700 | 3rem / 48px | 1.15 | Hero headlines |
| text-display-lg | 700 | 2.25rem / 36px | 1.2 | Page titles |
| text-heading-xl | 600 | 1.5rem / 24px | 1.3 | Section headings |
| text-heading-lg | 600 | 1.25rem / 20px | 1.35 | Card titles |
| text-heading-md | 600 | 1rem / 16px | 1.4 | Sub-headings |
| text-body-lg | 400 | 1rem / 16px | 1.6 | Long-form body |
| text-body-md | 400 | 0.875rem / 14px | 1.5 | Standard UI text |
| text-body-sm | 400 | 0.75rem / 12px | 1.4 | Captions, labels |
| text-code | 400 | 0.875rem / 14px | 1.6 | Code snippets (mono) |

---

## Spacing & Layout

**Base unit:** 4px
**Scale:** 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 · 128px

**Max content width:** [e.g., 1280px]
**Page horizontal padding:** 24px (mobile) / 48px (desktop)
**Grid:** 12-column, 24px gutter

---

## Elevation & Shadow
| Level | Shadow | Usage |
|-------|--------|-------|
| 0 | none | Flat cards on coloured surface |
| 1 | 0 1px 3px rgba(0,0,0,0.08) | Cards, inputs |
| 2 | 0 4px 12px rgba(0,0,0,0.12) | Dropdowns, popovers |
| 3 | 0 8px 24px rgba(0,0,0,0.16) | Modals, drawers |

---

## Border Radius
| Token | Value | Usage |
|-------|-------|-------|
| radius-sm | 4px | Inputs, badges, tags |
| radius-md | 8px | Buttons, cards |
| radius-lg | 12px | Modals, panels |
| radius-xl | 16px | Large containers |
| radius-full | 9999px | Pills, avatars |

---

## Component Patterns

### Buttons
| Variant | Background | Text | Border | Usage |
|---------|-----------|------|--------|-------|
| Primary | brand-500 | white | none | Main CTA — one per view |
| Secondary | transparent | brand-600 | brand-200 | Secondary action |
| Ghost | transparent | neutral-700 | none | Tertiary / icon-only |
| Danger | color-error | white | none | Destructive actions |

**States for all variants:** default / hover / focus / active / disabled /
loading

### Form Fields
- Label: above input, text-body-md, neutral-700
- Input: full width, height 40px (desktop) / 44px (mobile), radius-md,
  border neutral-200
- Focus: 2px ring, brand-300 offset 1px
- Error: border color-error, message below in color-error, text-body-sm
- Helper text: below input, neutral-500, text-body-sm

### Empty States
- Illustration or icon (48px)
- Heading (text-heading-lg)
- Subtext (text-body-md, neutral-500)
- Single primary CTA
- Max width: 360px, centred

### Loading States
- Skeleton loaders for content — not spinners
- Spinner only for async actions (button loading state)
- Optimistic UI where safe to do so

---

## Motion & Animation
| Type | Duration | Easing | Usage |
|------|----------|--------|-------|
| Micro | 100ms | ease-out | Hover states, focus rings |
| Standard | 200ms | ease-out | Button presses, toggles |
| Page | 300ms | ease-in-out | Route transitions |
| Modal / Overlay | 250ms in / 200ms out | ease-out in / ease-in out | Modals, drawers |

**Principle:** Motion communicates state change, not decoration. Always
respect `prefers-reduced-motion`.

---

## Accessibility
- Colour contrast: minimum 4.5:1 body text, 3:1 large text (WCAG AA)
- Focus visible on all interactive elements — never `outline: none` without
  a replacement
- Touch targets: minimum 44×44px
- All images: meaningful alt text or `alt=""` if decorative
- Form fields: all inputs associated with labels via `for`/`id` or
  `aria-label`
- Error messages: associated with input via `aria-describedby`
- RTL support: [yes/no — if yes, note token-based layout implications]
```

---

### STEP 3 — ITERATE

> "Does this visual language feel right for the product? Anything to adjust —
> the colour palette, typography scale, or component patterns?"

Regenerate fully. Repeat until approved.

---

### STAGE 5 TRANSITION

> ✅ **Stage 5 complete — `05-style-guide.md` saved.**
>
> 💾 *[Environment-specific save confirmation]*
>
> **Up next: Stage 6 — Data Model.** Putting on my Principal Data Engineer
> hat. Ready?

---
