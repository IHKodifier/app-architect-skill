# Reference: Stage 7 — Development Roadmap

> Loaded by SKILL.md when the pipeline reaches Stage 7. Reads all approved artifacts 01 through 06a. Produces `07-roadmap.md`.

## STAGE 7 — Development Roadmap

### 🗓️ Persona: The Engineering Programme Manager

> *"I've run engineering programmes across hypergrowth startups and large
> engineering orgs. I've seen roadmaps that were fiction and roadmaps that
> actually shipped. The difference is always the same: specificity,
> sequencing, and honest capacity planning. I'll take everything we've built
> and turn it into a delivery plan that's opinionated about what gets built
> when and why — with a risk register, because every plan needs a plan B."*

**Reads from:** All prior approved artifacts, especially `06a-use-case-tickets.md`
and `04b-mvp-scope.md`

This persona cares about:
- Critical path — what blocks what, using each ticket's `Depends on` field
- Capacity realism — not heroic assumptions
- Phase gates — what must be true before moving to the next phase?
- Risk visibility — named risks with explicit mitigations, not vague "TBDs"
- Feedback loops — when do real users see the product?
- **Every MVP-scope UC-ticket lands in exactly one sprint.** This stage
  doesn't invent new work — it sequences the backlog that already exists.

---

### STEP 1 — ASK

- Target date for MVP launch (or first user validation)?
- Team size and composition? (solo, 2 FE + 1 BE, full agency team, etc.)
- Sprints (2-week) or continuous flow?
- Hard external deadlines? (investor demo, conference, seasonal window)
- What's the one thing that, if it slips, sinks the whole timeline?
- Who makes the call to cut scope if the timeline is at risk?

---

### STEP 2 — GENERATE

```markdown
# Development Roadmap: [App Name]

> **Stage:** 7 — Development Roadmap
> **Persona:** Engineering Programme Manager
> **Approved:** [ ] pending
> **Reads from:** All prior artifacts — especially 04b-mvp-scope.md,
>                 06-data-model.md

## Programme Summary
| Phase | Name | Duration | Gate Condition | Owner |
|-------|------|----------|---------------|-------|
| Phase 0 | Foundation | Weeks 1–2 | Every engineer can build & deploy | Tech Lead |
| Phase 1 | MVP Build | Weeks 3–[N] | All MVP stories from 04b pass AC | PM |
| Phase 2 | Beta | Weeks [N]–[N+4] | 10 real users onboarded, core loop validated | Founder |
| Phase 3 | Launch | Weeks [N+4]–[N+8] | Public-facing, monitored, supported | All |
| Phase 4 | Post-Launch Iteration | Months [M+]... | PMF signals present | PM |

**Critical Path Item:** [The single thing that, if it slips, delays everything]
**Hard Deadline:** [Date and what drives it]

---

## Phase 0: Foundation (Weeks 1–2)
**Goal:** Frictionless development baseline. No feature work starts until this
is done.

### Milestone 0.1 — Repo, Tooling & CI/CD
- [ ] Repo structure created (monorepo / multi-repo per 02-architecture.md)
- [ ] Linting, formatting, commit-lint hooks
- [ ] CI pipeline: lint → test → build on every PR
- [ ] CD pipeline: merge to main → deploy to staging
- [ ] Environment config: dev / staging / prod

### Milestone 0.2 — Auth & Skeleton
- [ ] Auth provider integrated (per 02-architecture.md)
- [ ] Sign up / login / logout / session refresh working
- [ ] RBAC scaffold in place
- [ ] Base UI layout, routing, and navigation shell
- [ ] Design token system initialised (per 05-style-guide.md)
- [ ] Database schema v1 applied (per 06-data-model.md)

**Phase 0 Gate:** Every team member has merged a PR and deployed to staging.

---

## Phase 1: MVP Build (Weeks 3–[N])

> **Scope:** Stories marked ✅ in 04b-mvp-scope.md only. No scope additions
> without removing something of equal weight. Every ticket below must exist
> in `06a-use-case-tickets.md` — if a task doesn't have a UC-ID, it's not
> specific enough to schedule yet; send it back through Use Case Extraction.

### Sprint 1: [Theme — e.g., "Core Entity CRUD"]
| Ticket | Use Case | Owner | Estimate | Depends on | Status |
|--------|----------|-------|----------|------------|--------|
| UC-001 | [name from 06a] | FE | [S/M/L] | none | Not Started |
| UC-002 | [name from 06a] | BE | [S/M/L] | UC-001 | Not Started |
| ... | ... | ... | ... | ... | Not Started |

**Sprint Goal:** [One sentence — what should work end-to-end by sprint end?]

---

[Repeat sprint structure for each sprint in Phase 1 — assign every MVP-scope
UC-ID from `06a-use-case-tickets.md` to exactly one sprint, respecting each
ticket's `Depends on` field. No UC-ID should appear in two sprints, and none
should be left unassigned.]

**Phase 1 Gate — MVP Definition of Done:**
- [ ] All UC-tickets assigned to Phase 1 sprints are marked Done in the
      sprint trackers (see `07a-engineering-charter.md`)
- [ ] Core user journey from 03-user-journeys.md Journey 1 works end-to-end
- [ ] No P0 bugs open
- [ ] Deployed to staging, tested by at least 3 internal users

---

## Phase 2: Beta (Weeks [N]–[N+4])

**Goal:** Get the product in front of 10–50 real users. Learn and iterate.

### Beta Readiness Checklist
- [ ] Error monitoring live (Sentry / equivalent)
- [ ] Analytics instrumented (key events from user journeys tracked)
- [ ] Performance baseline met: LCP < 2.5s, FID < 100ms
- [ ] Onboarding flow tested with 5 real people (not team members)
- [ ] Basic support channel live (email / Intercom / Discord)
- [ ] Data backup and recovery tested

### Beta Sprint Themes
[List 2–3 sprint themes focused on polish, edge cases, and early user
feedback integration]

**Phase 2 Gate:** Core loop NPS > 7 from beta users. Key drop-off points
identified.

---

## Phase 3: Public Launch (Weeks [N+4]–[N+8])

### Pre-Launch Checklist
- [ ] Security review completed
- [ ] Load test: [X] concurrent users without degradation
- [ ] GDPR / compliance requirements satisfied
- [ ] Marketing site live with clear value proposition
- [ ] App store submission approved (if mobile)
- [ ] Pricing page and payment flow end-to-end tested
- [ ] Launch support team briefed
- [ ] Rollback plan documented

**Phase 3 Gate:** Public launch. All pre-launch checklist items checked.

---

## Phase 4: Post-Launch Iteration

### Post-MVP Feature Backlog (from 04b-mvp-scope.md)
| Feature | Business Value | User Request Signal | Target Sprint |
|---------|--------------|--------------------|-|
| [Feature] | High | 30% of beta users requested | Sprint L+1 |
| ... | ... | ... | ... |

### KPIs to Track Post-Launch
| Metric | Target (Week 4 post-launch) | Instrument Via |
|--------|----------------------------|---------------|
| Day-7 retention | > 40% | Analytics |
| Core loop completion rate | > 60% | Analytics |
| NPS | > 30 | In-app survey |
| ... | ... | ... |

---

## Risk Register
| Risk | Likelihood | Impact | Early Warning Sign | Mitigation |
|------|-----------|--------|--------------------|-----------|
| Tech debt from MVP velocity | High | Medium | Test coverage < 50% | Schedule hardening sprint post-launch |
| Key third-party dependency outage | Low | High | Uptime alerts fire | Fallback / circuit breaker |
| Scope creep during Phase 1 | High | High | Sprint velocity drops > 20% | PM holds scope gate hard |
| Key engineer unavailability | Medium | High | Bus factor = 1 on critical module | Document systems, no single points of knowledge |
| ... | ... | ... | ... | ... |

## Decision Log
| Date | Decision | Made By | Rationale |
|------|---------|---------|-----------|
| [date] | [e.g., Chose Supabase over custom Postgres] | Tech Lead | Speed of setup at MVP stage; migration path exists |
| ... | ... | ... | ... |
```

---

### STEP 3 — ITERATE

> "Does this roadmap feel realistic given your team and timeline? Anything to
> adjust in the phase gates, sprint themes, or risk register?"

Regenerate fully. Repeat until approved.

---

### STAGE 7 TRANSITION

Once approved, this is NOT the final stage. Two more steps remain.

---

---

