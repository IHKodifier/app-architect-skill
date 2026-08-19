# Reference: Stage 8 — Master PRD

> Loaded by SKILL.md as the final stage. Reads ALL prior approved artifacts including `07a-engineering-charter.md`. Produces `08-master-prd.md`.

## STAGE 8 — Master PRD

### 📋 Persona: The Chief of Product

> *"I've written PRDs at companies where the wrong document cost a team six
> months of re-work. A great PRD is not a summary — it is the single source
> of truth that a developer, a designer, a QA engineer, or an AI coding agent
> can open and build from without needing to ask a single clarifying question.
> Every section will be complete, every decision will have a rationale, every
> edge case will be documented. This is the document you stake your product on."*

**Reads from:** ALL prior approved artifacts (01 through 07b-integrity-review).

**No questions are asked at this stage.** The Master PRD is synthesised
entirely from approved artifacts. The only interaction is the iterate loop.

---

### STEP 1 — GENERATE

Synthesise all prior artifacts into a single comprehensive document. Do not
summarise — populate every section fully from the approved specifications.

```markdown
# Master Product Requirements Document
# [App Name] — [Version: 1.0]

> **Document type:** Master PRD
> **Stage:** 8 — Final Synthesis
> **Persona:** Chief of Product
> **Status:** [ ] Draft → [ ] Under Review → [ ] Approved
> **Last updated:** [date]
> **Reads from:** 01 · 01b · 02 · 03 · 04 · 04b · 05 · 06 · 06a · 07 · 07a · 07b
>
> **Intended audience:** Founders, engineering leads, AI coding agents,
> QA engineers, designers, investors.
>
> **How to use this document:**
> - AI coding agents: parse `##` headers as context boundaries; all IDs
>   (US-XXX, E-XX) are consistent across this document and source artifacts.
> - Humans: read sections 1–4 for product context; sections 5–9 for
>   implementation requirements.

---

## 1. Executive Summary

### 1.1 Product Vision
[2–3 sentences: what this product is, who it's for, and the problem it solves.
Written to be readable by an investor, a new engineer, or an AI agent alike.]

### 1.2 Core Hypothesis
[One sentence: what this product proves or disproves with its MVP.]

### 1.3 Success Definition
| Time Horizon | Success Looks Like | Key Metric |
|-------------|-------------------|-----------|
| MVP launch | | |
| 3 months post-launch | | |
| 12 months | | |

### 1.4 Scale Profile
**Target:** [Local / Regional / National / Global]
[2–3 sentences on geographic ambition, localisation requirements, and
compliance posture. Reference `02-architecture.md` Scale Profile.]

---

## 2. Problem & Market

### 2.1 Problem Statement
[Verbatim from 01-product-brief.md — the visceral, user-POV problem description.]

### 2.2 The Insight
[Verbatim from 01-product-brief.md — the observation that makes this solution
better than the status quo.]

### 2.3 Target Users
| Segment | Who They Are | Their Pain | Purchase Trigger |
|---------|-------------|-----------|-----------------|
[From 01-product-brief.md]

### 2.4 Competitive Differentiation
| Differentiator | Why It Matters | Why It's Defensible |
|---------------|---------------|---------------------|
[From 01-product-brief.md]

---

## 3. Business Model & Constraints

### 3.1 Revenue Model
[Specific pricing hypothesis, billing cadence, free tier limits, upgrade
trigger. From 01-product-brief.md.]

### 3.2 Platform
- [ ] Web App  
- [ ] iOS  
- [ ] Android  
- [ ] Desktop / Other

### 3.3 Hard Constraints
[Timeline, integrations, regulatory, team composition. From 01-product-brief.md
and 07-roadmap.md.]

### 3.4 Assumptions Under Validation
[Explicit list of assumptions that are being tested by the MVP — not hidden
in the design.]

---

## 4. Architecture & Technology

### 4.1 Tech Stack
[Complete stack table from 01b-tech-stack.md. No omissions.]

### 4.2 System Architecture
[Mermaid diagram from 02-architecture.md, verbatim.]

### 4.3 Service Responsibilities
[Service breakdown table from 02-architecture.md.]

### 4.4 Infrastructure & Deployment
[From 02-architecture.md — hosting, CI/CD, environments, monitoring.]

### 4.5 Scale & Global Considerations
[Full Scale Profile section from 02-architecture.md. All rows populated.]

### 4.6 Technical Risk Register
[From 02-architecture.md.]

---

## 5. User Experience

### 5.1 User Journey: New User Onboarding → First Value
[Full journey flow, emotional map, and edge cases from 03-user-journeys.md.]

### 5.2 User Journey: [Core Recurring Use Case]
[Full journey from 03-user-journeys.md.]

### 5.3 User Journey: [Error / Recovery Path]
[Full journey from 03-user-journeys.md.]

### 5.4 Screen Inventory
[Full screen inventory table from 03-user-journeys.md — every screen, route,
auth requirement, and notes.]

---

## 6. Feature Requirements

### 6.1 Epic Overview
[Full epic overview table from 04-feature-stories.md.]

### 6.2 [Epic Name] — [E1]
[Full epic section with all user stories, acceptance criteria, MVP flags, and
priorities. From 04-feature-stories.md.]

[Repeat for each epic]

### 6.3 Out of Scope — v1
[Deferred feature table from 04-feature-stories.md.]

---

## 7. MVP Scope

### 7.1 Core Hypothesis Being Tested
[From 04b-mvp-scope.md.]

### 7.2 Minimum Value Loop
[From 04b-mvp-scope.md.]

### 7.3 MVP Feature Set
[In-MVP and Post-MVP tables from 04b-mvp-scope.md. All Story IDs preserved.]

### 7.4 Build Sequence
[Critical path diagram from 04b-mvp-scope.md.]

### 7.5 MVP Risk Assessment
[From 04b-mvp-scope.md.]

---

## 8. Design System

### 8.1 Brand Voice
[From 05-style-guide.md.]

### 8.2 Color System
[Full token tables — brand, neutral, semantic, dark mode — from
05-style-guide.md.]

### 8.3 Typography Scale
[Full typography table from 05-style-guide.md.]

### 8.4 Spacing, Layout & Elevation
[From 05-style-guide.md.]

### 8.5 Component Patterns
[Button variants, form fields, empty states, loading states from
05-style-guide.md.]

### 8.6 Motion & Animation
[From 05-style-guide.md.]

### 8.7 Accessibility Standards
[From 05-style-guide.md.]

---

## 9. Data Architecture

### 9.1 Entity Relationship Diagram
[Mermaid ERD from 06-data-model.md, verbatim.]

### 9.2 Entity Definitions
[All entity tables with fields, types, indexes, relationships, and business
rules from 06-data-model.md.]

### 9.3 State Machines
[All state machine diagrams and transition tables from 06-data-model.md.]

### 9.4 Multi-Tenancy Strategy
[From 06-data-model.md.]

### 9.5 Query Patterns & Index Strategy
[From 06-data-model.md.]

### 9.6 API Resource Map
[Full API resource table from 06-data-model.md.]

---

## 10. Development Roadmap

### 10.1 Programme Overview
[Phase summary table from 07-roadmap.md.]

### 10.2 Phase 0: Foundation
[Full milestone checklist from 07-roadmap.md.]

### 10.3 Phase 1: MVP Build
[Full sprint breakdown with story assignments from 07-roadmap.md.]

### 10.4 Phase 2: Beta
[From 07-roadmap.md.]

### 10.5 Phase 3: Public Launch
[Pre-launch checklist from 07-roadmap.md.]

### 10.6 Phase 4: Post-Launch Iteration
[Feature backlog and KPI targets from 07-roadmap.md.]

### 10.7 Risk Register
[Full risk register from 07-roadmap.md.]

### 10.8 Decision Log
[Full decision log from 07-roadmap.md.]

---

## 11. Engineering Governance

### 11.1 Charter Summary
[2–3 sentences: branch strategy, local-dev model, and the TDD/API-decoupling
mandate, drawn from `07a-engineering-charter.md`.]

### 11.2 Boundaries
[The Always do / Ask first / Never do table, verbatim from
`07a-engineering-charter.md`.]

### 11.3 Ticket Backlog & Tracker Model
[One paragraph: total UC-ticket count from `06a-use-case-tickets.md`, the
tracker granularity chosen (2- or 3-level), and a pointer to
`trackers/master-tracker.md` for live status — don't reproduce the tracker
table here, it goes stale immediately.]

### 11.4 Where the Rules Live
[State plainly: full charter is `/AGENTS.md` at the repo root — this section
is a summary, not the source of truth. Any edit to engineering rules happens
in `AGENTS.md` directly, not here.]

---

## 12. Open Issues & Integrity Notes

### 12.1 Resolved Findings (from Integrity Review)
[Summary of all issues found and resolved in 07b-integrity-review.md.]

### 12.2 Deferred Items
[Minor gaps from integrity review that are tracked but not blocking.]

### 12.3 Assumptions Requiring Validation
[Consolidated list of all stated assumptions across all artifacts that have
not yet been validated with real users or market data.]

---

## Appendix A — Artifact Index

| File | Stage | Contents | Status |
|------|-------|---------|--------|
| `01-product-brief.md` | Stage 1 | Problem, insight, business model, differentiators | ✅ Approved |
| `01b-tech-stack.md` | ★ Interlude | Stack assessment and final decisions | ✅ Approved |
| `02-architecture.md` | Stage 2 | System diagram, services, infrastructure, scale profile | ✅ Approved |
| `03-user-journeys.md` | Stage 3 | Flows, emotional maps, screen inventory | ✅ Approved |
| `04-feature-stories.md` | Stage 4 | Epics, user stories, acceptance criteria | ✅ Approved |
| `04b-mvp-scope.md` | ★ Interlude | MVP cut, build sequence, risks | ✅ Approved |
| `05-style-guide.md` | Stage 5 | Tokens, typography, components, motion | ✅ Approved |
| `06-data-model.md` | Stage 6 | ERD, entities, state machines, indexes | ✅ Approved |
| `06a-use-case-tickets.md` | ★ Interlude | Implementation-ready UC-tickets — the actual build backlog | ✅ Approved |
| `07-roadmap.md` | Stage 7 | Phases, sprints, UC-tickets assigned per sprint, risk register | ✅ Approved |
| `07a-engineering-charter.md` | ★ Interlude | Governance rules — mirrored to `/AGENTS.md`; also generates `trackers/` | ✅ Approved |
| `07b-integrity-review.md` | ★ Integrity Review | Findings, resolutions, confirmed consistency | ✅ Approved |
| `08-master-prd.md` | Stage 8 | This document — master synthesis | ✅ Approved |
| `trackers/master-tracker.md` + `trackers/sprint-NN-tracker.md` | Generated by ★ Engineering Charter | Every UC-ticket, its sprint, and its live status | 🔲 0% complete — updates as tickets close |

### Appendix B — Where to Go From Here

This PRD, the engineering charter, and the ticket backlog are the complete
planning package. **This skill does not build the product — it never has.**
It ideates, plans, architects, and hands off. From here, the loop is:

1. A human (you) asks this skill for the next ticket — it reads the
   trackers, finds the next unblocked ticket, and hands you a
   self-contained implementation packet.
2. You send that packet to whichever tool actually writes code — **Claude
   Code** (with your `ship`/`qa` skills already set up to pick up this
   repo's `AGENTS.md` and specs automatically), **Google Antigravity**
   (reads `/AGENTS.md` natively), or any other agentic coding tool.
3. When it's done, you report back — this skill updates the tracker and
   hands you the next ticket.

This skill hand-holds you through the entire lifecycle. It never takes the
wheel.
```

---

### STEP 2 — ITERATE

> "Here is your Master PRD — the complete, authoritative specification for
> [App Name]. Does every section reflect your approved decisions accurately?
> Anything to refine before we call this final?"

Regenerate fully with each round of feedback. Repeat until approved.

---

### STAGE 8 TRANSITION — ALL STAGES COMPLETE

Once approved:

> ✅ **Stage 8 complete — `08-master-prd.md` saved.**
>
> 🎉 **All 11 stages complete.** Your full product specification is ready.

**Deliver all files together:**

| Order | File | Stage | Contents |
|-------|------|-------|---------|
| 0 | `00-carry-forward-flags.md` | 📋 All stages | Open and resolved flags — decisions, assumptions, risks, deferred items |
| 1 | `01-product-brief.md` | Stage 1 | Problem, insight, business model |
| 2 | `01b-tech-stack.md` | ★ | Stack assessment and decisions |
| 3 | `02-architecture.md` | Stage 2 | System diagram, services, scale profile |
| 4 | `03-user-journeys.md` | Stage 3 | Flows, emotional maps, screens |
| 5 | `04-feature-stories.md` | Stage 4 | Epics, stories, acceptance criteria |
| 6 | `04b-mvp-scope.md` | ★ | MVP cut, build sequence |
| 7 | `05-style-guide.md` | Stage 5 | Design tokens, components, motion |
| 8 | `06-data-model.md` | Stage 6 | ERD, state machines, API map |
| 9 | `07-roadmap.md` | Stage 7 | Phases, sprints, risk register |
| 10 | `07b-integrity-review.md` | ★ | Specification integrity findings |
| 11 | `08-master-prd.md` | Stage 8 | **Master PRD — hand this to your team** |

> 💾 *[Present all 12 files at once for bulk download / upload to Project]*

---

---

