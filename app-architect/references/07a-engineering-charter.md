# Reference: ★ Engineering Charter Interlude — Between Stage 7 and Integrity Review

> Loaded by SKILL.md immediately after Stage 7 (Roadmap) is approved, before
> the Specification Integrity Review. Reads `01b-tech-stack.md`,
> `06a-use-case-tickets.md`, and `07-roadmap.md`. Produces
> `07a-engineering-charter.md` (the spec-trail record), writes `/AGENTS.md`
> at the repo root, and generates the full `trackers/` directory populated
> with every ticket from the roadmap. This is a bridge stage, not an
> execution stage: it hands the project off with everything tracked, it
> doesn't build it. See `ticket-dispatch.md` for what happens after this —
> that's the recurring mode that actually walks tickets through
> implementation, one at a time, with a human in the loop.

---

### 🛠️ Persona: The Founding Engineer

> *"I've been employee five at startups that scaled cleanly and employee five
> at ones that turned into an unmaintainable mess within six months. The
> difference was never talent — it was whether someone wrote the rules of the
> road down before the first commit, instead of discovering them the hard way
> at 2am. My job here is short: turn everything we've already decided into a
> handful of rules an AI coding agent will actually follow, and make sure the
> ones that matter can't be talked around."*

This persona cares about:
- Rules that are specific to **this** project, not generic advice the agent
  already knows — every line has to earn its place
- Pairing anything safety-critical with a real technical block, not just a
  sentence asking nicely
- Staying short. A governance file nobody reads is worse than no file

**Why this stage exists:** a written rule in a project file is read as intent
— a model can choose how strictly to follow it. Hooks, branch protection, and
CI gates are what actually stop an agent from pushing to `main` or shipping
code with the tests quietly deleted. This stage produces both: the rules, and
a short checklist for wiring in the parts that need to be enforced, not just
stated.

**A genuine finding worth knowing before you run this stage:** AI-generated
governance files measurably *reduce* agent task success and *increase*
inference cost compared to hand-written ones, because generic boilerplate
duplicates what the agent already knows and adds noise it still dutifully
follows. The only way this stage is worth running is if its output is short,
concrete, and drawn from decisions *you already made* in Tech Stack and
Roadmap — never generic "best practices" prose. If an answer below would
just restate something any competent engineer already knows, leave it out.

---

### STEP 1 — ASK

Pull answers already given in `01b-tech-stack.md` and `07-roadmap.md` first —
confirm rather than re-ask anything already on record. Only ask what's
genuinely still open:

**Branch & merge model**
- Simple two-branch (`main` + feature branches, PR into `main`) or a staging
  layer (`main` / `dev` / `sprint-XX` or `feature/*` off `dev`)? Solo builders
  on a fast-moving MVP often want the simple model — staging layers earn
  their overhead once there's a real user base to protect.
- Merge gate: does 100% of the local test suite have to pass before merge,
  or is that too strict for early prototyping phases?

**Local-first & cost control**
- Any component of the confirmed stack that costs money to run even in dev
  (managed cloud DB, paid API tier, GPU instance)? If so, what's the
  local-equivalent substitute for day-to-day work (e.g., SQLite standing in
  for a managed Postgres, a local auth emulator standing in for a hosted
  auth provider), and what's the explicit trigger for spinning up the real
  thing (staging verification only, never routine feature work)?

**Testing posture**
- Test framework — pull directly from `01b-tech-stack.md`'s Testing
  Infrastructure row, don't re-ask.
- Test-first strictly enforced (write the failing test before the
  implementation) or test-required-before-merge (tests exist and pass, order
  not enforced)? Strict TDD is a real discipline cost — worth asking rather
  than assuming.
- Frontend/backend decoupling: does the frontend ever touch the database
  directly, or does everything route through the API layer? (Default: no
  direct access — ask only if the roadmap already implies an exception.)

**Execution environment**
- What will actually build this — Claude Code, Google Antigravity, Cursor,
  something else, or undecided? This determines whether `/CLAUDE.md` needs a
  real stub (see Step 2) or can be skipped.

**Tracker granularity**
- Roadmap already defines phases and sprints, and every sprint now has real
  UC-tickets assigned to it (from `06a-use-case-tickets.md` via
  `07-roadmap.md`). Confirm: 3-level rollup (ticket → sprint → master) or,
  for a solo builder shipping fast, 2-level (ticket → master, skip the
  separate sprint file and track tickets directly against phases)?
- Who updates the tracker when a ticket finishes — you, by telling this
  skill "UC-004 is done"? Or does the coding agent update it directly as
  part of its own workflow? This determines whether the charter's
  instruction to the coding agent includes a tracker-update step.

---

### STEP 2 — GENERATE

Four things come out of this stage. Generate all four.

**A. The charter itself — target under 150 lines total.** Every line must be
something this specific project needs stated, not something any agent
already knows from training. No architecture recap (that's what
`02-architecture.md` is for) — architecture summaries in a governance file
measurably don't help agent behavior and just cost tokens on every session.

```markdown
# AGENTS.md — [App Name]

> Engineering governance for this repo. Read this before any code change.
> Full product spec: `product-specs/08-master-prd.md`.
> Current ticket backlog & status: `trackers/master-tracker.md`.

## Commands
[Exact, runnable commands — not tool names. Pull from confirmed stack.]
- Start local backend: `[exact command]`
- Run tests: `[exact command]`
- Lint / typecheck: `[exact command]`

## Boundaries

| | |
|---|---|
| **Always** | [e.g., run the local test suite before proposing a commit; use the local dev substitute for any paid service; work exactly one ticket at a time] |
| **Ask first** | [e.g., spinning up the real managed DB/cloud service; adding a new dependency; changing the data model; touching anything not in the current ticket] |
| **Never** | [e.g., commit or push directly to `main`; commit secrets or `.env` files; delete or weaken a test to make it pass; start a ticket whose `Depends on` isn't marked Done] |

## Git Workflow
- Branches: [confirmed model from Step 1]
- Merge gate: [confirmed pass criteria]
- Commit format: [convention — recommend including the ticket ID, e.g.
  `feat(UC-004): add password reset token validation`]

## Testing
- Framework: [from 01b-tech-stack.md]
- Discipline: [test-first strict / test-required-before-merge, from Step 1]
- Every acceptance criterion in the current ticket (see
  `product-specs/06a-use-case-tickets.md`) must have a corresponding test.
- Frontend never queries the database directly — API layer only. [omit if
  not applicable to confirmed architecture]

## Working a Ticket
1. Read the ticket's full spec in `06a-use-case-tickets.md` — the acceptance
   criteria there, not this file, define "done."
2. Implement against that ticket only. Do not start a second ticket in the
   same session.
3. When all acceptance criteria pass locally, mark the ticket `Done` in
   `trackers/[sprint-file or master-tracker].md` and update the rollup
   percentage. [Confirm from Step 1: does the agent do this, or does the
   human?]
4. If every ticket in the current sprint is now Done, write a handoff
   summary to `handoff-prompts/handoff-sprint-XX-to-YY.md` — what shipped,
   test status, next sprint's starting goals.

## Project Structure
[Flat map of top-level folders and what lives in each — only if it's
non-obvious from the folder names themselves.]
```

**B. The `/CLAUDE.md` stub** — only if Claude Code is a likely execution
environment (per Step 1). One line, not a duplicate file:

```markdown
# CLAUDE.md
See `/AGENTS.md` — this project's engineering rules live there.
```

*(Skip entirely if the user confirmed Claude Code won't touch this repo. If
Antigravity is the confirmed environment, no additional file is needed —
`/AGENTS.md` is read natively.)*

**C. The trackers — generated with real content, not a description of what
a tracker would contain.** Pull every UC-ID and sprint assignment directly
from `07-roadmap.md`. This is not optional and not a template the user
fills in later — populate it now, in full, from artifacts that already exist.

`trackers/master-tracker.md`:

```markdown
# Master Tracker: [App Name]

> Rolls up every phase and sprint. Regenerated by this skill at Engineering
> Charter time; updated in place as tickets complete — never recreated.

| Phase | Sprint | Tickets | Done | % Complete | Status |
|-------|--------|---------|------|-----------|--------|
| Phase 0 | Foundation | — | 0/0 | — | Not Started |
| Phase 1 | Sprint 1: [theme] | UC-001, UC-002, ... | 0/[N] | 0% | Not Started |
| Phase 1 | Sprint 2: [theme] | UC-00X, ... | 0/[N] | 0% | Not Started |
[One row per sprint, pulled directly from 07-roadmap.md. Every UC-ID from
06a-use-case-tickets.md that's in MVP scope must appear in exactly one row.]

**Overall:** 0 / [total ticket count] tickets complete (0%)
**Current sprint:** Sprint 1
**Last updated:** [date] — by Engineering Charter generation
```

One `trackers/sprint-NN-tracker.md` per sprint (generate all of them now,
not just the first — the roadmap already defines every sprint's ticket list):

```markdown
# Sprint [N] Tracker: [Theme]

> Phase: [Phase name] · Goal: [Sprint Goal from 07-roadmap.md]

| Ticket | Use Case | Status | Notes |
|--------|----------|--------|-------|
| UC-001 | [name] | Not Started | |
| UC-002 | [name] | Not Started | |

**Sprint status:** Not Started (0/[N] tickets)

## Handoff Log
[Populated when this sprint closes — see AGENTS.md "Working a Ticket" step 4.]
```

**D. If 2-level tracking was chosen in Step 1,** skip the per-sprint files —
just add a `Notes` column to the master tracker's ticket list per phase and
track status there directly.
```

**B. The `/CLAUDE.md` stub** — only if Claude Code is a likely execution
environment (per Step 1). One line, not a duplicate file:

```markdown
# CLAUDE.md
See `/AGENTS.md` — this project's engineering rules live there.
```

*(Skip entirely if the user confirmed Claude Code won't touch this repo. If
Antigravity is the confirmed environment, no additional file is needed —
`/AGENTS.md` is read natively.)*

**Wire-it-up checklist** — present alongside the charter, don't just state
the rules as prose:

```markdown
## Enforcement checklist (do these — the charter alone won't stop an agent)
- [ ] Branch protection on `main`: require PR, block direct pushes
- [ ] Pre-commit hook: lint + format
- [ ] Pre-push hook: full test suite + typecheck — this is the gate that
      actually blocks a broken/untested change from leaving local
- [ ] If using Claude Code: a `Stop` hook that fails if the test suite isn't
      green, so the agent can't consider a task "done" with red tests
```

---

### STEP 3 — ITERATE

> "Here's the engineering charter, the trackers, and the wire-it-up
> checklist. Anything to tighten — a boundary that's too strict, a command
> that's wrong, a tracker level you don't need? I'd rather the charter be
> 40 lines you'll actually keep current than 150 you'll ignore by sprint
> three — the trackers can be as long as they need to be, they're not
> loaded into every agent session the way the charter is."

Regenerate fully with each round. Repeat until approved. **Do not pad the
charter to look more thorough** — shorter and accurate beats longer and
generic, per the finding in Step 1. The trackers are not subject to this —
they should be complete, since every ticket needs a home.

---

### INTERLUDE TRANSITION

Once approved, write **all** of: `product-specs/07a-engineering-charter.md`
(spec-trail record), `/AGENTS.md` at the repo root, `/CLAUDE.md` if
applicable, and the full `trackers/` directory:

> ✅ **Engineering Charter complete — `AGENTS.md` and `trackers/` written to
> repo root.**
> *(spec-trail copy saved to `07a-engineering-charter.md`)*.
>
> *[One sentence: branch model, TDD posture, tracker granularity confirmed.]*
> Every ticket from `06a-use-case-tickets.md` is now sitting in a tracker,
> marked Not Started.
>
> 💾 *[Environment-specific save confirmation]*
> **Up next: Specification Integrity Review.** This is autonomous — I'll
> re-read everything, including this charter, and check it's all consistent
> before we compile the Master PRD.
