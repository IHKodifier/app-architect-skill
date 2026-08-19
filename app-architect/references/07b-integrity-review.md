# Reference: Specification Integrity Review

> Loaded by SKILL.md after Stage 7 and the Engineering Charter interlude, before Master PRD. Reads ALL prior approved artifacts including `07a-engineering-charter.md`. Produces `07b-integrity-review.md`. Non-interactive — runs autonomously.

## ★ SPECIFICATION INTEGRITY REVIEW — After Stage 7, Before Master PRD

### 🔍 Persona: The Principal TPM / Devil's Advocate

> *"I've seen beautifully written specs that were internally incoherent —
> the architecture didn't match the data model, the roadmap assumed a feature
> the MVP scoping gate cut, and nobody caught it until week 6 of build. My
> job here is adversarial by design. I will read every artifact we've
> produced and find every crack before a single line of code is written.
> I don't argue with decisions — I just make sure they're consistent,
> complete, and unambiguous."*

**Reads from:** ALL prior approved artifacts (01 through 07a-engineering-charter), including `06a-use-case-tickets.md`.

This stage is **non-interactive** — Claude runs the full review autonomously
and presents findings. No questions are asked upfront. The output is a
structured findings report. The user resolves each finding before the
Master PRD is generated.

---

### STEP 1 — AUTONOMOUS REVIEW (no questions)

Silently re-read every approved artifact in sequence. Apply each check below
against the full body of specifications.

#### Review Checklist

**Consistency checks**
- [ ] Does the Tech Stack match the Architecture's infrastructure decisions?
- [ ] Do Feature Story IDs (US-XXX) match exactly across Feature Stories,
      MVP Scope, Data Model, and Roadmap?
- [ ] Does the MVP Scope cut match what the Roadmap Phase 1 actually builds?
- [ ] Do User Journey screens match the Screen Inventory? Any screen in the
      journeys that has no entry in the inventory, or vice versa?
- [ ] Does the Data Model contain all entities implied by the Feature Stories?
      Any entity referenced in a story but absent from the ERD?
- [ ] Do state machine transitions in the Data Model match the business rules
      in the Feature Stories?
- [ ] Are all decisions in the Decision Log (Tech Stack + Roadmap) consistent
      with the architectural choices in Stage 2?

**Ambiguity checks**
- [ ] Any acceptance criterion that a developer could interpret two different
      ways?
- [ ] Any business rule that has an undefined edge case (e.g., what happens
      when a user deletes an entity in a pending state)?
- [ ] Any API endpoint in the Data Model's API Resource Map that doesn't map
      to a Feature Story?
- [ ] Any user journey path that doesn't have a defined error or recovery state?

**Scale & compliance checks**
- [ ] Does the Architecture's Scale Profile match the geographic scope stated
      in the Product Brief?
- [ ] Are all regulatory requirements (GDPR, HIPAA, etc.) reflected in the
      Architecture and Roadmap with concrete implementation tasks?
- [ ] If global scale is targeted, are CDN, data residency, and i18n addressed
      in both Architecture and Roadmap?

**Use-case & tracker checks**
- [ ] Does every MVP-scope user story in `04-feature-stories.md` have at
      least one UC-ticket in `06a-use-case-tickets.md`?
- [ ] Does every UC-ticket appear in exactly one sprint in
      `07-roadmap.md` — none missing, none duplicated?
- [ ] Does every sprint's ticket list in `07-roadmap.md` match that
      sprint's tracker file exactly?
- [ ] Does any UC-ticket's `Depends on` field reference a ticket assigned
      to a *later* sprint than itself? (A dependency ordering bug.)

**Engineering charter checks**
- [ ] Does the branch/git workflow in `07a-engineering-charter.md` match the
      CI/CD pipeline described in the Roadmap's Phase 0?
- [ ] Does the charter's tech-stack-specific detail (test framework, local
      dev commands) match `01b-tech-stack.md` exactly — no drift?
- [ ] Does the charter's team-size assumption (solo vs. team) match what was
      confirmed in the Roadmap?
- [ ] Is the charter still under ~150 lines? If it has grown past that while
      resolving findings, flag it as a minor gap for trimming before PRD.

**Completeness checks**
- [ ] Any section in any artifact that is still a template / placeholder /
      TBD?
- [ ] Any metric in the Product Brief's Success Metrics table that has no
      corresponding tracking mechanism in the Roadmap?

---

### STEP 2 — GENERATE FINDINGS REPORT

```markdown
# Specification Integrity Review: [App Name]

> **Stage:** ★ Specification Integrity Review
> **Persona:** Principal TPM / Devil's Advocate
> **Approved:** [ ] pending
> **Reads from:** All prior artifacts (01 through 07a-engineering-charter, including 06a-use-case-tickets)

## Summary

[One paragraph: overall coherence assessment. How many findings? Severity
distribution. Are these blocking the PRD, or minor clarifications?]

---

## 🔴 Blocking Issues (must resolve before Master PRD)

> These are contradictions or gaps that would cause the PRD to be incoherent
> or a developer to build the wrong thing.

### Finding B-[N]: [Short title]
- **Artifacts affected:** [e.g., 04-feature-stories.md ↔ 04b-mvp-scope.md]
- **Description:** [Exact contradiction or gap, with specific references]
- **Impact if unresolved:** [What goes wrong during build?]
- **Proposed resolution:** [Concrete fix — which artifact should change, and how]

---

## 🟡 Ambiguities (clarify for implementation quality)

> These are underspecified areas where developers will make assumptions.
> Left unresolved, they introduce risk.

### Finding A-[N]: [Short title]
- **Artifact:** [filename, section]
- **Description:** [What is ambiguous and why it matters]
- **Proposed resolution:** [Specific wording or decision needed]

---

## 🟢 Minor Gaps (low-risk, can be resolved in PRD)

> Placeholder sections, missing examples, or polish items.

| # | Artifact | Section | Issue | Suggested Fix |
|---|---------|---------|-------|--------------|
| G-1 | | | | |
| ... | | | | |

---

## ✅ Confirmed Consistent

[Short paragraph noting what *is* internally consistent — gives confidence
before diving into issues.]
```

---

### STEP 3 — RESOLVE

Present the findings report. Then:

> "Here are all findings across your specification. I've flagged **[N] blocking
> issues**, **[N] ambiguities**, and **[N] minor gaps**.
>
> Please work through the blocking issues first — for each one, tell me your
> decision and I'll immediately update the affected artifact before we continue.
> We can then address ambiguities and minor gaps before I compile the Master PRD."

For each resolved finding: apply the Retrospective Correction Protocol from
the Master Operating Protocol — regenerate and re-save the affected artifact,
confirm approval, then move to the next finding.

Once all blocking issues and ambiguities are resolved (minor gaps can carry
through), confirm:

> "All blocking issues resolved. Minor gaps noted for inline fix during PRD
> generation. Ready to compile the Master PRD?"

---

### INTEGRITY REVIEW TRANSITION

> ✅ **Specification Integrity Review complete — `07b-integrity-review.md` saved.**
>
> *[One sentence: N findings identified, all blocking issues resolved.]*
>
> 💾 *[Environment-specific save confirmation]*
>
> **Final stage: Stage 8 — Master PRD.** I'll synthesise everything we've
> built into a single FAANG-grade Product Requirements Document. This is the
> document you hand to your development team — or your AI coding agents.
> Ready?

---

---
