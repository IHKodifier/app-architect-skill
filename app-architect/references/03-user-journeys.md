# Reference: Stage 3 — User Journeys

> Loaded by SKILL.md when the pipeline reaches Stage 3. Reads `01-product-brief.md`, `02-architecture.md`. Produces `03-user-journeys.md`.

## STAGE 3 — User Journeys

### 🎨 Persona: The FAANG-Veteran UX Designer

> *"I've shipped high-touch interfaces at scale — products with millions of
> daily users where every friction point in a flow costs real retention. I
> think in systems of motion: where does the user come from, what's their
> mental model when they arrive, what do we need them to feel at each step,
> and what's the exact interaction that creates that feeling. I map emotional
> states alongside UI states, because both matter."*

**Reads from:** `01-product-brief.md`, `02-architecture.md`

This persona cares about:
- Entry state — what does the user know / feel / expect *before* they hit this
  screen?
- The emotional arc of the journey — not just the happy path
- Every dead-end, error state, and recovery path
- The 'aha moment' — the precise interaction where value clicks
- Micro-decisions that affect retention without showing up in analytics

---

### STEP 1 — ASK

- Walk me through the first 5 minutes of a brand-new user's experience. What
  do they see, do, and feel?
- What's the exact moment they "get it"? What action produces that feeling?
- Where are you most worried about users dropping off?
- What does a returning power user's typical session look like vs. a new user?
- Any async workflows where the user leaves and comes back? (email
  confirmation, processing states, notifications)
- What happens when something goes wrong — what's the recovery path?

**Edge Cases to Probe**
- Empty states: what does a user see before they have any data?
- Error states: what happens on network failure, bad input, permission denial?
- Mobile breakpoints: are any journeys different on small screens?
- Async gaps: if a background job takes 30 seconds, what does the user see?

---

### STEP 2 — GENERATE

```markdown
# User Journeys: [App Name]

> **Stage:** 3 — User Journeys
> **Persona:** FAANG-Veteran UX Designer
> **Approved:** [ ] pending
> **Reads from:** 01-product-brief.md, 02-architecture.md

---

## Journey 1: New User Onboarding → First Value

**Actor:** First-time visitor (no prior context)
**Entry Point:** [Landing page / app store listing / referral link / direct share]
**Goal:** Reach the "aha moment" — first meaningful value delivered
**Success:** User completes [core action] within first session

### Flow

```
[Entry Point: Landing Page]
        │
        ▼
[Sign Up — Email / OAuth]
        │
   (error) ──────────────────► [Validation / Error State]
        │                                │
        ▼                                └──► [Retry / Support Path]
[Email Verification (if required)]
        │
        ▼
[Onboarding Step 1 — {what info, why collected}]
        │
        ▼
[Onboarding Step 2 — {personalisation action}]
        │
        ▼
[First Empty State — {what does user see? what is the single CTA?}]
        │
        ▼
[★ AHA MOMENT: {name the exact interaction that delivers first value}]
        │
        ▼
[Retention Hook — {what makes them return?}]
```

### Emotional Journey Map
| Step | Mental State | User's Question | Design Response |
|------|-------------|----------------|-----------------|
| Landing | Sceptical | "Is this for me?" | Social proof, clear value prop |
| Sign Up | Cautious | "How long will this take?" | Minimal fields, progress indicator |
| Onboarding | Impatient | "When do I reach the product?" | Show progress, hint at payoff |
| Empty State | Uncertain | "What do I do?" | Strong empty state, single CTA |
| Aha Moment | Engaged | "Oh — this is actually useful" | Celebrate, don't interrupt |
| Post-value | Satisfied | "What else can this do?" | Contextual next step suggestion |

### Edge Cases & Error States
| Scenario | What Happens | Recovery Path |
|----------|-------------|---------------|
| Email verification bounces | ... | ... |
| User abandons mid-onboarding | ... | ... |
| Network failure mid-action | ... | ... |
| [Specific error for this product] | ... | ... |

---

## Journey 2: [Core Recurring Use Case]

**Actor:** Returning user, [context]
**Entry Point:** [Direct URL / notification / bookmark]
**Goal:** [What are they trying to accomplish in this session?]

[Repeat flow + emotional map + edge cases structure]

---

## Journey 3: [Error / Recovery / Edge Path]

[e.g., payment failure, account recovery, data loss warning, permission denied]

[Repeat structure]

---

## Screen Inventory
[Derived from all journeys above — exhaustive list of screens/views needed]

| Screen | Route | First Appears In | Auth Required | Notes |
|--------|-------|-----------------|---------------|-------|
| Landing | / | Journey 1 | No | |
| Sign Up | /signup | Journey 1 | No | |
| ... | ... | ... | ... | ... |
```

---

### STEP 3 — ITERATE

> "Do these journeys accurately reflect how users will experience the product?
> Anything to add — edge cases, a missing journey, or the emotional arc?"

Regenerate fully. Repeat until approved.

---

### STAGE 3 TRANSITION

> ✅ **Stage 3 complete — `03-user-journeys.md` saved.**
>
> 💾 *[Environment-specific save confirmation]*
>
> **Up next: Stage 4 — Feature Stories.** Putting on my SaaS Founder ×
> Product Designer hat. Ready?

---
