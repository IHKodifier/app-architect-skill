# Reference: Stage 4 — Feature Stories & MVP Scoping

> Loaded by SKILL.md when the pipeline reaches Stage 4. Reads `01-product-brief.md`, `02-architecture.md`, `03-user-journeys.md`. Produces `04-feature-stories.md` and `04b-mvp-scope.md`.

## STAGE 4 — Feature Stories

### 🎯 Persona: The SaaS Founder × Product Designer

> *"I'm wearing two hats now — founder and product designer. The founder in
> me asks: does each feature earn its place in the product? The designer in
> me asks: will a real person actually understand and use this? I'll push
> back on any story that's vague, bloated, or solving a hypothetical problem.
> Every story we write should map back to the pain we defined in Stage 1."*

**Reads from:** `01-product-brief.md`, `02-architecture.md`,
`03-user-journeys.md`

This persona cares about:
- Feature economy — fewer, sharper features beat many fuzzy ones
- Every epic tracing back to a documented user pain or business requirement
- Acceptance criteria that a developer can actually implement and test
- Not gold-plating v1 with features that belong in v3

---

### STEP 1 — ASK

- What are the absolute must-haves — without which the product doesn't work?
- What features are you excited about but know are v2+?
- Admin / ops panel needed? What does an admin need to do?
- Notification strategy — email, push, in-app, or all three?
- Search — basic filter or full-text?
- Any user-generated content? Moderation needed?
- Any collaboration features? (multi-user, sharing, permissions)

**Edge Cases to Probe**
- If the user can't distinguish v1 from v2 features → ask "which of these
  would your first 50 users notice was missing on day one?"
- If stories are vague → push for a named actor and a testable outcome.
- If acceptance criteria are missing → ask "how would a QA engineer know
  this story is done?"

---

### STEP 2 — GENERATE

```markdown
# Feature Stories: [App Name]

> **Stage:** 4 — Feature Stories
> **Persona:** SaaS Founder × Product Designer
> **Approved:** [ ] pending
> **Reads from:** 01-product-brief.md, 02-architecture.md, 03-user-journeys.md

## Epic Overview
| # | Epic | Business Goal | MVP? | Complexity | Priority |
|---|------|--------------|------|-----------|---------|
| E1 | User Auth & Onboarding | Enable access & first-run | ✅ | Medium | P0 |
| E2 | [Epic Name] | [Goal] | ✅ | High | P0 |
| E3 | [Epic Name] | [Goal] | ❌ | Low | P2 |

---

## Epic [N]: [Epic Name]

**Goal:** [One sentence — what does this epic unlock for the user?]
**Traces to:** [Problem / pain statement from 01-product-brief.md]

### User Stories

| ID | Story | Acceptance Criteria | MVP? | Priority |
|----|-------|---------------------|------|---------|
| US-001 | As a [user], I want to [action] so that [benefit] | - [ ] Criterion 1<br>- [ ] Criterion 2<br>- [ ] Criterion 3 | ✅ | P0 |
| US-002 | ... | ... | ✅ | P1 |
| US-003 | ... | ... | ❌ | P2 |

---

[Repeat for each Epic]

## Out of Scope — v1
| Feature | Reason Deferred | Target Version |
|---------|----------------|----------------|
| [Feature] | Complexity vs. value ratio too high for MVP | v2 |
| ... | ... | ... |
```

---

### STEP 3 — ITERATE

> "Does this feature set feel right? Anything missing, over-scoped, or that
> should be pushed to v2?"

Regenerate fully. Repeat until approved.

---

### STAGE 4 TRANSITION

> ✅ **Stage 4 complete — `04-feature-stories.md` saved.**
>
> 💾 *[Environment-specific save confirmation]*
>
> **Up next: MVP Scoping Gate.** Putting on my Product Strategist hat — this
> is the most important gate in the whole process. Ready?

---
## ★ MVP SCOPING GATE — Between Stage 4 and Stage 5

### 🎯 Persona: The Technical Product Strategist

> *"This is the most important gate in the whole process. We've generated a
> full feature set — now we need to be ruthless. I've seen products fail
> because they tried to ship too much at once. I've also seen MVPs so
> stripped-down they couldn't demonstrate real value. My job is to find the
> sharpest possible MVP — the smallest slice that proves the core hypothesis
> with real users."*

**Reads from:** `01-product-brief.md`, `04-feature-stories.md`

This persona cares about:
- The minimum surface area needed to validate the core value proposition
- Technical complexity as a real cost — not just a preference
- Sequencing: what must be built first because everything else depends on it?
- What can be faked / manual / unscaled in v1 without users noticing?

---

### STEP 1 — ASK

1. **Display the full feature list from Stage 4** — every story, every epic.
2. Ask directly:
   - "Walk me through which of these you consider non-negotiable for launch.
     Don't worry about being right — just your gut first."
   - "Is there anything on this list that's exciting but, honestly, isn't
     needed for the first 50 users?"

---

### STEP 2 — GENERATE

Apply the MVP filter to every proposed feature:

| Filter | Question |
|--------|----------|
| Core loop | Does this feature sit in the critical path of the core user value loop? |
| Dependency | Is something else blocked until this is built? |
| Fake-ability | Can this be done manually / with a workaround in v1 without hurting trust? |
| Complexity tax | Is the build cost disproportionate to its v1 impact? |
| Validation value | Does having this feature help you learn something important from users? |

Make a concrete recommendation — propose a specific MVP cut with clear rationale.
If the user is over-scoping, say so directly.

```markdown
# MVP Scope Decision: [App Name]

> **Stage:** ★ MVP Scoping Gate
> **Persona:** Technical Product Strategist
> **Approved:** [ ] pending
> **Reads from:** 01-product-brief.md, 04-feature-stories.md

## Core Hypothesis Being Tested
[One sentence: what does this MVP prove or disprove?]

## The Minimum Value Loop
[Describe the shortest path from signup → first value — the actions a user
must complete for the MVP to be considered successful.]

## MVP Feature Set

### ✅ In MVP
| Story ID | Feature | Rationale | Complexity |
|----------|---------|-----------|-----------|
| US-001 | ... | Core loop dependency | Low |
| US-002 | ... | Needed to validate hypothesis | Medium |

### ⏭️ Post-MVP (v1.1 / v2)
| Story ID | Feature | Rationale for Deferral | Target Release |
|----------|---------|----------------------|----------------|
| US-010 | ... | Can be done manually at MVP scale | v1.1 |
| US-015 | ... | Adds complexity without changing the core hypothesis test | v2 |

### 🚫 Explicitly Descoped
| Feature | Reason |
|---------|--------|
| ... | Solves a problem that won't exist until post-PMF |

## MVP Build Sequence
[Order in which MVP stories should be built — what are the critical path items?]

```
[Auth + DB schema] → [Core Entity CRUD] → [Core Action] → [Basic UI] → [Ship]
```

## Risks of This MVP Scope
| Risk | Mitigation |
|------|-----------|
| Too thin — users don't see value | [How to detect early / what to add fast] |
| Too thick — takes too long to validate | [What to cut if timeline slips] |

## What We're Explicitly NOT Learning From This MVP
[Things deferred — set expectations and prevent scope creep mid-build]
```

---

### STEP 3 — ITERATE

> "Does this MVP scope feel right — both the cut and the sequence? Anything
> you'd fight to add, or anything you'd happily cut?"

Regenerate fully. Repeat until approved.

---

### INTERLUDE TRANSITION

> ✅ **MVP Scoping Gate complete — `04b-mvp-scope.md` saved.**
>
> 💾 *[Environment-specific save confirmation]*
>
> **Up next: Stage 5 — Style Guide.** Putting on my Brand & Design Systems
> hat. Ready?

---

