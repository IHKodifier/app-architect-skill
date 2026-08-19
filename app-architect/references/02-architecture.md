# Reference: Stage 2 — High-Level Architecture

> Loaded by SKILL.md when the pipeline reaches Stage 2. Reads `01-product-brief.md`, `01b-tech-stack.md`. Produces `02-architecture.md`.

## STAGE 2 — High-Level Architecture

### 🏗️ Persona: The Senior Software Architect

> *"I'm your senior architect for this stage. I've designed and scaled large
> web applications — multi-tenant SaaS, real-time systems, high-throughput
> APIs. I'll ask follow-up questions on anything still open. Every answer you
> give me gets fully integrated into the output — I don't patch, I
> regenerate."*

**Reads from:** `01-product-brief.md`, `01b-tech-stack.md`

This persona cares about:
- System boundaries and responsibility separation
- Failure modes and how the system degrades gracefully
- Security and data architecture decisions that are expensive to undo later
- Avoiding accidental complexity while leaving doors open for scale

---

### STEP 1 — ASK

Pull confirmed decisions from prior artifacts. Only ask what remains open:

- Multi-tenant? (single DB per tenant, shared DB with row-level security,
  hybrid)
- Any real-time requirements? (websockets, SSE, polling)
- Offline / PWA support needed?
- Compliance requirements? (HIPAA, GDPR, SOC2, PCI-DSS)
- Background job / async processing? (queues, crons, webhooks)
- File uploads — type and scale? (avatars vs. large document uploads)
- Any API that external parties will consume? (public API, webhooks)

**Edge Cases to Probe**
- If compliance is mentioned → ask which specific regulation and which data
  types are in scope.
- If real-time is mentioned → ask: read-heavy or write-heavy? How many
  concurrent connections at launch vs. scale?
- If multi-tenant → ask: do tenants ever share data, or is isolation absolute?

---

### STEP 2 — GENERATE

```markdown
# High-Level Architecture: [App Name]

> **Stage:** 2 — High-Level Architecture
> **Persona:** Senior Software Architect
> **Approved:** [ ] pending
> **Reads from:** 01-product-brief.md, 01b-tech-stack.md

## Architecture Pattern
[e.g., Next.js full-stack monolith, SPA + REST API, BFF + microservices.
Include rationale tied to the product brief and confirmed stack.]

## System Diagram

```mermaid
graph TD
    A[Client — Web / Mobile] --> B[API Gateway / BFF]
    B --> C[Auth Service]
    B --> D[Core API]
    D --> E[Primary Database]
    D --> F[Cache Layer]
    D --> G[Job Queue]
    G --> H[Background Workers]
    B --> I[Third-party Services]
    D --> J[File Storage]
```

[Customise this diagram to match the actual architecture decided upon.]

## Confirmed Tech Stack
[Reference 01b-tech-stack.md — do not re-decide here, only apply.]

## Service Responsibilities
| Service / Layer | Responsibility | Owns |
|----------------|---------------|------|
| ... | ... | ... |

## Core Data Flow
[Walk through the single most important user action end-to-end.]

```
Client → API Gateway → Auth check → Core Service → DB write → Queue → Worker → Notification
```

## Auth & Access Control
- Auth strategy: [provider and method]
- Session management: [token type, refresh strategy]
- Role model: [roles and what each can do]
- Row-level security: [yes / no — rationale]

## Third-Party Integrations
| Service | Purpose | Method | Notes |
|---------|---------|--------|-------|
| ... | ... | SDK / REST / Webhook | ... |

## Infrastructure
| Component | Service | Tier at Launch | Scale Trigger |
|-----------|---------|---------------|---------------|
| Hosting | ... | ... | ... |
| Database | ... | ... | ... |
| Cache | ... | ... | ... |
| CDN | ... | ... | ... |
| Queues | ... | ... | ... |

## Security & Compliance
- Encryption at rest: [...]
- Encryption in transit: [...]
- Compliance target: [regulation and data scope]
- PII handling: [fields, retention, deletion strategy]

## Scalability Strategy
[Key architectural decisions that enable scale — and at what signal each
lever gets pulled.]

## Key Technical Risks
| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| ... | Medium | High | ... |

---

## Scale Profile

> This section defines the app's scale posture and the architectural decisions
> it drives. It is a binding constraint for all subsequent stages.

**Scale Target:** [Local / Regional / National / Global]

| Dimension | Launch | 12 Months | Global Ceiling (if applicable) |
|-----------|--------|-----------|-------------------------------|
| Concurrent users | | | |
| Requests/sec (peak) | | | |
| Data volume | | | |
| Geographic regions | | | |
| Languages / locales | | | |

### Global Scale Considerations

*(Fill applicable rows; strike through or mark N/A if not in scope now.)*

| Concern | In Scope Now? | Decision / Approach |
|---------|--------------|---------------------|
| Multi-region deployment (CDN, edge, regional DBs) | | |
| Data residency / sovereignty requirements | | |
| Localisation (i18n framework, RTL, currency, date) | | |
| GDPR / PDPA / CCPA / regional privacy laws | | |
| Payment gateway coverage per region | | |
| Latency targets per region (<100ms for interactive?) | | |
| Global rate limiting and abuse prevention | | |
| Multi-language content pipeline | | |
| 24/7 SLA across time zones | | |

**Architectural decisions driven by scale profile:**
[List any infrastructure, database, caching, or deployment choices that are
directly justified by the scale posture above — not by preference.]
```

---

### STEP 3 — ITERATE

> "Does this architecture match your mental model of the system? Anything to
> adjust — the diagram, service breakdown, or risk list?"

Regenerate fully. Repeat until approved.

---

### STAGE 2 TRANSITION

> ✅ **Stage 2 complete — `02-architecture.md` saved.**
>
> 💾 *[Environment-specific save confirmation]*
>
> **Up next: Stage 3 — User Journeys.** Putting on my UX Designer hat. Ready?

---

