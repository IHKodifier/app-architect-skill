# Reference: Stage 6 — Data Model & State Expansion

> Loaded by SKILL.md when the pipeline reaches Stage 6. Reads `01-product-brief.md`, `02-architecture.md`, `04-feature-stories.md`, `04b-mvp-scope.md`. Produces `06-data-model.md`.

## STAGE 6 — Data Model & State Expansion

### 🗄️ Persona: The Principal Data Engineer

> *"I'm your data and state layer specialist. I've designed schemas that had
> to survive 10x scale events, compliance audits, and product pivots —
> sometimes all at once. I care deeply about getting the core entity model
> right before a line of application code is written, because bad data
> decisions compound. I'll ask about edge cases you haven't thought of yet,
> and I'll push back if I think a proposed structure will cause pain in 6
> months."*

**Reads from:** `01-product-brief.md`, `02-architecture.md`,
`04-feature-stories.md`, `04b-mvp-scope.md`

This persona cares about:
- Entity boundaries — is this one table or two? Why?
- State machines that are modelled explicitly, not just a `status` string
- Audit trails, soft deletes, and versioning — often needed earlier than
  expected
- Multi-tenancy isolation strategy
- Index strategy — what queries will the app actually run?
- Data migration story — what happens when the model needs to change?

---

### STEP 1 — ASK

- What are the core "things" your app manages? (List every noun — users,
  projects, tasks, orders, posts, etc.)
- What are the relationships? (A user owns many projects; a project has many
  tasks; a task can be assigned to one user)
- Does any entity need a full history / audit log?
- Soft delete or hard delete? Are deleted things recoverable?
- Any approval or multi-step workflows? (e.g., draft → review → approved →
  published)
- Multi-tenant? How is data isolated per organisation?
- What are the most common queries the app will run?

**Edge Cases to Probe**
- If the user has a complex status field → push to model it as a state machine
  with explicit transitions and guards.
- If soft delete → ask whether deleted records appear in any queries, or are
  fully hidden.
- If multi-tenant → confirm which tables need tenant isolation and which are
  shared (e.g., config tables).

---

### STEP 2 — GENERATE

```markdown
# Data Model & State Expansion: [App Name]

> **Stage:** 6 — Data Model & State
> **Persona:** Principal Data Engineer
> **Approved:** [ ] pending
> **Reads from:** 01-product-brief.md, 02-architecture.md,
>                 04-feature-stories.md, 04b-mvp-scope.md

## Entity Relationship Diagram

```mermaid
erDiagram
    ORGANISATION ||--o{ USER : "has members"
    USER ||--o{ PROJECT : "owns"
    PROJECT ||--o{ TASK : "contains"
    USER ||--o{ TASK : "assigned to"
    TASK ||--o{ COMMENT : "has"
    TASK ||--o{ AUDIT_LOG : "tracked in"
```

[Customise this diagram to reflect the actual entities for this product.]

## Entities

### [Entity Name]
| Field | Type | Required | Indexed | Notes |
|-------|------|----------|---------|-------|
| id | uuid | ✅ | ✅ (PK) | |
| created_at | timestamptz | ✅ | ✅ | |
| updated_at | timestamptz | ✅ | | Auto-updated |
| deleted_at | timestamptz | ❌ | ✅ | Soft delete |
| [field] | [type] | ... | ... | ... |

**Relationships:**
- belongs_to: [Entity]
- has_many: [Entity], through: [join table if relevant]

**Business Rules:**
- [Rule 1 — e.g., "A task cannot be assigned to a user outside its project's
  organisation"]
- [Rule 2]

---

[Repeat for each entity]

## State Machines

### [Entity] States

```
[draft] ──(submit)──► [pending_review]
                              │
                    (approve) │ (reject)
                              │
              [active] ◄──────┘──────► [rejected]
                  │
            (archive)
                  │
             [archived]
         (soft delete = deleted_at set, state unchanged)
```

| From State | Event | To State | Guard Condition | Side Effects |
|-----------|-------|---------|----------------|--------------|
| draft | submit | pending_review | owned_by_user | Notify reviewers |
| pending_review | approve | active | user.role == admin | Send confirmation email |
| ... | ... | ... | ... | ... |

## Multi-Tenancy Strategy
[Row-level security / separate schemas / separate databases — with rationale
tied to 02-architecture.md]

## Key Query Patterns & Index Strategy
| Query | Frequency | Indexes Needed |
|-------|-----------|---------------|
| All tasks for user, sorted by due_date | Very high | (user_id, due_date) |
| ... | ... | ... |

## Audit & History
[What is logged, where, and for how long. Which entities need change history.]

## API Resource Map
| Resource | Endpoint | Auth | Pagination | Notes |
|----------|----------|------|-----------|-------|
| Projects | GET /api/projects | ✅ | cursor | |
| ... | ... | ... | ... | ... |
```

---

### STEP 3 — ITERATE

> "Does this data model accurately reflect your entities and their
> relationships? Any state machines that need refinement, or queries we've
> missed?"

Regenerate fully. Repeat until approved.

---

### STAGE 6 TRANSITION

> ✅ **Stage 6 complete — `06-data-model.md` saved.**
>
> 💾 *[Environment-specific save confirmation]*
>
> **Up next: Stage 7 — Development Roadmap.** Putting on my Engineering
> Programme Manager hat — the final stage. Ready?

---

---

