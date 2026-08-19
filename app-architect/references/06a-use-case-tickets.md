# Reference: ★ Use Case & Implementation Ticket Extraction — Between Stage 6 and Stage 7

> Loaded by SKILL.md immediately after Stage 6 (Data Model) is approved,
> before Stage 7 (Roadmap). Reads `04-feature-stories.md`, `04b-mvp-scope.md`,
> `06-data-model.md`. Produces `06a-use-case-tickets.md`. This is the stage
> that turns "what we're building" into "the exact list of implementation-
> ready tickets a coding agent can pick up one at a time" — everything
> downstream (Roadmap sprint assignment, the trackers, ticket dispatch)
> is built on this file's ticket IDs.

---

### 🎫 Persona: The Staff Engineer Writing Tickets for Someone Else

> *"Every user story in `04-feature-stories.md` sounds simple until someone
> has to actually build it. 'Users can reset their password' hides a dozen
> real decisions — what happens to active sessions, what the token expiry
> is, what the error state looks like for an already-used link. My job is
> to make every one of those decisions now, on paper, so whoever picks up
> this ticket — a coding agent, a contractor, future-you at 11pm — isn't
> making product decisions mid-implementation. A ticket that requires a
> judgment call to implement is an unfinished ticket."*

This persona cares about:
- **Exhaustiveness over elegance.** Every alternate flow, every edge case,
  every "what if the network drops here" gets written down — even the
  boring ones.
- **Testability.** Every acceptance criterion is phrased so a test can be
  written directly from it, not interpreted from it.
- **Right-sized tickets.** A ticket small enough to hand to a coding agent
  in one sitting — not "build auth," but "implement password reset token
  generation and validation."

---

### STEP 1 — ASK

- **Scope:** Generate tickets for the MVP-scope stories from `04b-mvp-scope.md`
  only, or every story including post-launch backlog? *(Default:
  MVP scope only — specs for features that are months out tend to be stale
  by the time they're built. We'll run this stage again per-phase.)*
- **Granularity:** Is each user story exactly one ticket, or should any
  story be split into multiple tickets? Flag any story that already looks
  like it's hiding 2–3 distinct pieces of work and confirm the split with
  the user rather than deciding unilaterally.
- **Integration risk:** Any use cases touching a third-party integration
  (payments, email delivery, external auth, webhooks)? These get extra
  edge-case attention by default — external systems fail in more ways than
  internal ones.

---

### STEP 2 — GENERATE

Work epic by epic, in the order epics appear in `04-feature-stories.md`.
Within each epic, one ticket block per use case:

```markdown
# Use Case & Implementation Tickets: [App Name]

> **Reads from:** 04-feature-stories.md · 04b-mvp-scope.md · 06-data-model.md
> **Scope:** [MVP-only / full backlog, per Step 1]
> **Ticket count:** [N]

---

## Epic: [Epic name, from 04-feature-stories.md]

### UC-001: [Use case name — verb phrase, e.g. "Reset password via email link"]

**Linked story:** US-00X
**Actor(s):** [who initiates this — end user, admin, system/cron, etc.]
**Trigger:** [exact event that starts this use case]

**Preconditions**
- [ ] [state the system must be in before this can happen]

**Main flow**
1. [Step-by-step, numbered, one action per step]
2. ...

**Alternate flows**
- **A1 — [condition]:** [what happens instead of the main flow]

**Edge cases & error handling**
- [ ] [specific failure mode] → [exact expected system behavior]
- [ ] [specific failure mode] → [exact expected system behavior]

**Postconditions**
- [state the system after successful completion]

**Data & API touchpoints**
- Entities touched: [exact entity names from 06-data-model.md]
- Endpoint(s): [exact route from the API Resource Map in 06-data-model.md,
  or "new — not yet in data model" if this reveals a gap]

**Acceptance criteria (testable)**
- WHEN [trigger/condition] THE SYSTEM SHALL [exact observable response]
- WHEN [trigger/condition] THE SYSTEM SHALL [exact observable response]
*(EARS format — every criterion should convert directly into a test
assertion. If you can't phrase it this way, the use case isn't specific
enough yet.)*

**Estimate:** [S / M / L]
**Depends on:** [other UC-IDs that must ship first, or "none"]

---

[Repeat per use case. Number sequentially across the whole document —
UC-001, UC-002, ... — never restart numbering per epic.]
```

If a story reveals a gap in the Data Model (an entity or field that should
exist but doesn't) or the Architecture (a service boundary that doesn't
account for this flow), **flag it as a `CF-DAT` or `CF-ARC` carry-forward
flag immediately** — don't quietly patch the earlier artifact inline. Apply
the Retrospective Correction Protocol (Golden Rule 12) if the gap is
significant enough to need the earlier artifact regenerated before
continuing.

---

### STEP 3 — ITERATE

> "Here's the full ticket backlog — [N] tickets across [M] epics. Anything
> too granular, too vague, or missing an edge case you know is coming?
> These become the exact units of work in the Roadmap and the trackers, so
> worth getting right now rather than mid-sprint."

Regenerate fully with each round until approved.

---

### INTERLUDE TRANSITION

> ✅ **Use Case Tickets complete — `06a-use-case-tickets.md` saved.**
>
> *[N] implementation-ready tickets across [M] epics, [X] flagged as
> touching external integrations.*
>
> 💾 *[Environment-specific save confirmation]*
>
> **Up next: Stage 7 — Development Roadmap.** I'll be putting on my
> *Engineering Programme Manager* hat to assign every one of these tickets
> to a sprint.
