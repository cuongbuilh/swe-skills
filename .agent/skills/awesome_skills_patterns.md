---
name: awesome_agentic_skills
description: |
  Kiến thức tổng hợp từ antigravity-awesome-skills (30k+ stars, 1,344+ skills).
  Bao gồm: Agentic workflow patterns, Design facilitation, Security auditing,
  DDD routing, CQRS, Saga Orchestration, API Design, Debugging strategies.
  Source: https://github.com/sickn33/antigravity-awesome-skills
  Version: V9.5.1
---

# Antigravity Awesome Skills - Pattern Library

## Nguồn: https://github.com/sickn33/antigravity-awesome-skills
## Stats: 30,000+ stars | 5,100+ forks | 1,344+ skills | V9.5.1

---

## 1. BRAINSTORMING SKILL (Design Facilitation Framework)

> "Slow down just enough to get it right."

### Mục đích
Transform vague ideas → validated designs **TRƯỚC KHI** implementation.

Ngăn chặn:
- Premature implementation
- Hidden assumptions
- Misaligned solutions
- Fragile systems

### 7-Step Process

```
Step 1: Understand Context (MANDATORY FIRST)
  → Review existing files, docs, plans, prior decisions
  → Identify what exists vs what is proposed
  → Note implicit constraints (DO NOT DESIGN YET)

Step 2: Understand the Idea (One Question at a Time)
  → Ask ONE question per message
  → Prefer multiple-choice questions
  → Focus on: purpose, users, constraints, success criteria, non-goals

Step 3: Non-Functional Requirements (MANDATORY)
  → Performance expectations
  → Scale (users, data, traffic)
  → Security/privacy constraints
  → Reliability/availability
  → Maintenance expectations
  → If unsure: propose defaults + mark as ASSUMPTIONS

Step 4: Understanding Lock (HARD GATE)
  Before any design, create:
  - Understanding Summary (5-7 bullets)
  - Assumptions list
  - Open Questions list
  Ask: "Does this accurately reflect your intent?"
  → DO NOT PROCEED until explicit confirmation

Step 5: Explore Design Approaches
  → Propose 2-3 viable approaches
  → Lead with recommended option
  → Explain trade-offs: complexity, extensibility, risk, maintenance
  → YAGNI ruthlessly (You Ain't Gonna Need It)

Step 6: Present Design Incrementally
  → Break into 200-300 word sections
  → After each: "Does this look right so far?"
  → Cover: Architecture, Components, Data flow, Error handling, Edge cases, Testing

Step 7: Decision Log (MANDATORY)
  For each decision: What was decided | Alternatives considered | Why this option
```

### Exit Criteria (Hard Stop)
Chỉ thoát Design mode khi TẤT CẢ đều đúng:
- ✅ Understanding Lock confirmed
- ✅ At least one design approach explicitly accepted
- ✅ Major assumptions documented
- ✅ Key risks acknowledged
- ✅ Decision Log complete

### Key Principles (Non-Negotiable)
- One question at a time
- Assumptions must be explicit
- Explore alternatives
- Validate incrementally
- Prefer clarity over cleverness
- **YAGNI ruthlessly**

---

## 2. ARCHITECTURE DECISION FRAMEWORK

> "Requirements drive architecture. Trade-offs inform decisions. ADRs capture rationale."
> "Simplicity is the ultimate sophistication."

### Core Principle
1. Start simple
2. Add complexity ONLY when proven necessary
3. You can always add patterns later
4. Removing complexity is MUCH harder than adding it

### Validation Checklist (Before finalizing architecture)
```
- [ ] Requirements clearly understood
- [ ] Constraints identified
- [ ] Each decision has trade-off analysis
- [ ] Simpler alternatives considered
- [ ] ADRs (Architecture Decision Records) written for significant decisions
- [ ] Team expertise matches chosen patterns
```

### ADR Template
```markdown
# ADR-001: [Decision Title]

## Status
[Proposed | Accepted | Deprecated | Superseded]

## Context
[What is the issue that motivates this decision?]

## Decision
[What is the change being proposed/decided?]

## Consequences
[What becomes easier or more difficult because of this decision?]

## Alternatives Considered
[What other options were evaluated?]
```

---

## 3. DEBUGGING STRATEGIES (Systematic Problem-Solving)

> "Transform debugging from frustrating guesswork into systematic problem-solving."

### Khi nào dùng
- Tracking down elusive bugs
- Investigating performance issues
- Debugging production incidents
- Analyzing crash dumps or stack traces
- Debugging distributed systems

### Systematic Debugging Process
```
Step 1: REPRODUCE
  → Capture logs, traces, and environment details
  → Document exact steps to reproduce
  → Note: environment, version, input data

Step 2: HYPOTHESIZE
  → Form specific hypotheses about root cause
  → Design controlled experiments to test each
  → Test one variable at a time

Step 3: NARROW SCOPE
  → Binary search: eliminate half the codebase at a time
  → Targeted instrumentation: add logs at key points
  → Rubber duck debugging: explain the problem out loud

Step 4: FIX AND VERIFY
  → Fix only the root cause
  → Write a test that catches this bug
  → Deploy and monitor
  → Document findings for future reference
```

### Production Debugging (Distributed Systems)
```
Tools:
  - Correlation IDs: trace request across services
  - Distributed tracing: Jaeger, Zipkin, OpenTelemetry
  - Centralized logging: ELK Stack, Loki
  - Metrics: Prometheus/Grafana

Process:
  1. Check dashboards (CPU, memory, error rate)
  2. Find the service that first shows errors
  3. Trace the request path (correlation ID)
  4. Check logs at the failure point
  5. Check recent deployments (last 24h)
  6. Check external dependencies (DB, Redis, 3rd party APIs)
```

---

## 4. SECURITY AUDITOR (DevSecOps Framework)

### Use When
- Running security audits or risk assessments
- Reviewing SDLC security controls, CI/CD, compliance
- Investigating vulnerabilities or designing mitigation plans
- Validating auth, authorization, and data protection

### 5-Step Security Audit Process
```
1. Confirm scope, assets, and compliance requirements
2. Review architecture, threat model, and existing controls
3. Run targeted scans + manual verification for high-risk areas
4. Prioritize findings by severity + business impact with remediation steps
5. Validate fixes and document residual risk
```

### OWASP Top 10 (2021) - Must Know
```
A01: Broken Access Control (↑ #1)
A02: Cryptographic Failures
A03: Injection (SQL, NoSQL, OS, LDAP)
A04: Insecure Design (NEW)
A05: Security Misconfiguration
A06: Vulnerable and Outdated Components
A07: Identification and Authentication Failures
A08: Software and Data Integrity Failures (NEW)
A09: Security Logging and Monitoring Failures
A10: Server-Side Request Forgery (NEW)
```

### Authentication & Authorization Security
```
✓ OAuth 2.0/2.1, OpenID Connect, SAML 2.0, WebAuthn, FIDO2
✓ JWT security: Proper key management, token validation
✓ Zero-trust architecture: Identity-based access, least privilege
✓ MFA: TOTP, hardware tokens, biometric, risk-based auth
✓ Authorization: RBAC, ABAC, ReBAC, policy engines

JWT Best Practices:
  - Use RS256 (asymmetric) not HS256 for distributed systems
  - Short expiry: 15min for access token, 7d for refresh
  - Store refresh tokens in httpOnly cookies (not localStorage)
  - Validate: signature, expiry, issuer, audience
  - NEVER store sensitive data in payload (it's just Base64)
```

### DevSecOps Pipeline Integration
```
SAST (Static):  SonarQube, Checkmarx, Semgrep, CodeQL
DAST (Dynamic): OWASP ZAP, Burp Suite
Dependency:     Snyk, OWASP Dependency-Check, GitHub Security
Container:      Trivy, Twistlock, Aqua Security
Secret Scan:    GitLeaks, TruffleHog, GitHub Secret Scanning
IaC Scan:       Checkov, tfsec, Snyk IaC
```

### Security Headers (HTTP)
```
Content-Security-Policy (CSP)
Strict-Transport-Security (HSTS): max-age=31536000; includeSubDomains
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=()
```

### Compliance Frameworks
```
GDPR:   Data privacy (EU) - Privacy by Design
HIPAA:  Healthcare data (US)
PCI-DSS: Payment card data
SOC 2:  Trust Service Criteria
ISO 27001: Information security management
NIST:   Cybersecurity framework
```

---

## 5. DOMAIN-DRIVEN DESIGN (DDD Router)

### Khi nào dùng FULL DDD
Dùng khi ít nhất 2 trong 4 điều kiện đúng:
```
✓ Business rules are complex or fast-changing
✓ Multiple teams causing model collisions
✓ Integration contracts are unstable
✓ Auditability and explicit invariants are critical
```

### KHÔNG dùng khi
- Simple CRUD with low business complexity
- Only localized bug fixes
- No access to domain knowledge

### DDD Routing Map
```
Strategic model & boundaries    → @ddd-strategic-design
Cross-context integrations      → @ddd-context-mapping
Tactical code modeling          → @ddd-tactical-patterns
Read/write separation           → @cqrs-implementation
Event history as source         → @event-sourcing-architect
Long-running workflows          → @saga-orchestration
Read models                     → @projection-patterns
Decision log                    → @architecture-decision-records
```

### DDD Layers (Tactical)
```
Domain Layer (Core):
  - Entities (có identity, mutable state)
  - Value Objects (no identity, immutable)
  - Aggregates (transaction boundary)
  - Domain Events (things that happened)
  - Domain Services (stateless business logic)
  - Repositories (collection of aggregates)

Application Layer:
  - Application Services (use cases, orchestration)
  - Commands & Queries (CQRS)
  - DTOs (data transfer objects)

Infrastructure Layer:
  - Repository Implementations
  - Event Bus (Kafka, RabbitMQ)
  - External APIs

Presentation Layer:
  - REST Controllers
  - GraphQL Resolvers
  - gRPC Services
```

---

## 6. CQRS IMPLEMENTATION

### Khi nào dùng
```
✓ Separating read and write concerns
✓ Scaling reads independently from writes
✓ Building event-sourced systems
✓ Optimizing complex query scenarios
✓ Different read/write data models needed
✓ High-performance reporting required
```

### KHÔNG dùng khi
- Simple domain, CRUD is sufficient
- Cannot operate separate read/write models
- Strong immediate consistency required everywhere

### CQRS Architecture
```
Write Path (Commands):
  Client → Command → Command Handler → Domain Model → Event Store
                                                    ↓
                                              Event Published
                                                    ↓
Read Path (Queries):                    Projection Updated
  Client → Query → Query Handler → Read Model (materialized view)
```

### Implementation Pattern (Java/Spring)
```java
// Command
public record CreateOrderCommand(
    String customerId,
    List<OrderItem> items,
    String paymentMethod
) {}

// Command Handler
@Component
public class CreateOrderCommandHandler {
    private final OrderRepository orderRepository;
    private final EventPublisher eventPublisher;

    public OrderId handle(CreateOrderCommand command) {
        Order order = Order.create(command.customerId(), command.items());
        orderRepository.save(order);
        order.getDomainEvents().forEach(eventPublisher::publish);
        return order.getId();
    }
}

// Query (Read Model - separate, denormalized)
public record OrderSummaryQuery(String customerId) {}

@Component
public class OrderSummaryQueryHandler {
    private final OrderSummaryRepository readRepo; // separate DB/table

    public List<OrderSummary> handle(OrderSummaryQuery query) {
        return readRepo.findByCustomerId(query.customerId());
    }
}
```

---

## 7. SAGA ORCHESTRATION (Distributed Transactions)

### Hai loại Saga

```
Choreography (Event-driven):
  Service A → Event → Service B → Event → Service C
  + Simple, loose coupling
  - Hard to track, no central state
  Best for: Simple, linear workflows

Orchestration (Central coordinator):
  Orchestrator → Command → Service A
              → Command → Service B
              → Command → Service C
  + Easy to track, centralized error handling
  - Single point of complexity
  Best for: Complex workflows, needs monitoring
```

### Saga States
```
STARTED      → Saga initiated
PENDING      → Waiting for step completion
COMPENSATING → Rolling back due to failure
COMPLETED    → All steps succeeded
FAILED       → Saga failed after compensation
```

### Order Fulfillment Saga Example (Steps + Compensations)
```
Step 1: reserve_inventory    ← undo: release_reservation
Step 2: process_payment      ← undo: refund_payment
Step 3: create_shipment      ← undo: cancel_shipment
Step 4: send_confirmation    ← undo: send_cancellation_notice
```

### Saga Best Practices
```
Do's:
✓ Make steps idempotent (safe to retry)
✓ Design compensations carefully (they MUST work)
✓ Use correlation IDs (trace across services)
✓ Implement timeouts (don't wait forever)
✓ Log everything (for debugging failures)

Don'ts:
✗ Don't assume instant completion (sagas take time)
✗ Don't skip compensation testing (most critical part)
✗ Don't couple services (use async messaging)
✗ Don't ignore partial failures (handle gracefully)
```

---

## 8. API DESIGN PRINCIPLES

### 4-Step API Design Process
```
1. Define consumers, use cases, and constraints
2. Choose API style and model resources or types
3. Specify errors, versioning, pagination, and auth strategy
4. Validate with examples and review for consistency
```

### REST API Best Practices
```
Resource Naming:
  ✓ Nouns (not verbs): /users, /orders, /products
  ✓ Plural: /users (not /user)
  ✓ Hierarchy: /users/{id}/orders
  ✗ Don't: /getUsers, /createOrder, /user

HTTP Methods (correct usage):
  GET    → Read (idempotent)
  POST   → Create
  PUT    → Replace (idempotent)
  PATCH  → Partial update
  DELETE → Delete (idempotent)

HTTP Status Codes:
  200 OK             → Success
  201 Created        → Resource created (return Location header)
  204 No Content     → Success, no body (DELETE, PUT)
  400 Bad Request    → Invalid input (client error)
  401 Unauthorized   → Not authenticated
  403 Forbidden      → Authenticated but not authorized
  404 Not Found      → Resource not found
  409 Conflict       → State conflict (e.g., duplicate)
  422 Unprocessable  → Validation error
  429 Too Many Req.  → Rate limited
  500 Internal Error → Server error

Versioning:
  URL path:   /api/v1/users  (most common, visible)
  Header:     Accept: application/vnd.api+json;version=1
  Subdomain:  v1.api.example.com

Pagination (choose one):
  Offset:    ?page=1&limit=20 (easy but slow at scale)
  Cursor:    ?after=cursor_token&limit=20 (performant)
  Keyset:    ?after_id=123&limit=20 (predictable)

Error Response Format (standard):
  {
    "error": {
      "code": "VALIDATION_ERROR",
      "message": "Email is required",
      "details": [{ "field": "email", "issue": "required" }],
      "requestId": "req_123abc"
    }
  }
```

---

## 9. CATALOG: TOP SKILLS BY CATEGORY (Reference)

### Development
| Skill | Use For |
|-------|---------|
| `brainstorming` | Planning before implementation |
| `architecture` | Architectural decisions, ADRs |
| `debugging-strategies` | Systematic problem-solving |
| `api-design-principles` | REST/GraphQL design |
| `code-refactoring-refactor-clean` | Clean code, SOLID principles |
| `uncle-bob-craft` | Code review, craftsmanship |
| `production-code-audit` | Audit entire codebase |

### Backend
| Skill | Use For |
|-------|---------|
| `backend-architect` | Scalable API, microservices |
| `database-optimizer` | Performance tuning, query optimization |
| `cqrs-implementation` | Command/Query separation |
| `saga-orchestration` | Distributed transactions |
| `event-sourcing-architect` | Event store design |
| `domain-driven-design` | DDD strategic/tactical |
| `golang-pro` | Go microservices |
| `nestjs-expert` | NestJS enterprise patterns |
| `fastapi-pro` | FastAPI async APIs |

### Security
| Skill | Use For |
|-------|---------|
| `security-auditor` | Full security audit |
| `owasp-top10` | Web security vulnerabilities |
| `jwt-security` | JWT implementation |
| `zero-trust-architecture` | Identity-based access |

### Infrastructure  
| Skill | Use For |
|-------|---------|
| `github-actions-templates` | CI/CD pipelines |
| `cloudformation-best-practices` | AWS IaC |
| `spark-optimization` | Apache Spark tuning |
| `monorepo-architect` | Nx, Turborepo, Bazel |

### AI / LLM
| Skill | Use For |
|-------|---------|
| `ai-engineer` | LLM apps, RAG systems |
| `rag-implementation` | Retrieval-Augmented Generation |
| `prompt-engineering` | Prompt optimization |
| `multi-agent-patterns` | Multi-agent systems |
| `langgraph` | LangGraph agents |
| `crewai` | CrewAI agent teams |
| `vector-database-engineer` | Pinecone, Weaviate, Qdrant |

---

## 10. SKILL FORMAT STANDARD (SKILL.md Structure)

Mỗi skill trong repo đều theo format chuẩn này:

```yaml
---
name: skill-name
description: "Brief description of what this skill does."
risk: safe | unknown | dangerous
source: official | community | self
tags: "[tag1, tag2, tag3]"
date_added: "YYYY-MM-DD"
---

# Skill Title

## Use this skill when
- [Specific trigger conditions]

## Do not use this skill when
- [Anti-triggers]

## Instructions
1. Step-by-step instructions
2. ...

## Resources
- `resources/implementation-playbook.md` for detailed patterns

## Examples
[Usage examples]
```

---

## 11. AGENTIC WORKFLOW META-PATTERNS

### Từ repo này, học được các meta-patterns cho agentic coding:

```
Pattern 1: Staged Commitment (Brainstorming → Design → Implement)
  - Never implement without confirmed design
  - Understanding Lock trước khi code
  - Decision Log để track tại sao decisions được đưa ra

Pattern 2: Selective Context (Don't read everything)
  - Read ONLY files relevant to the request
  - Use content maps and routing tables
  - Avoid context window pollution

Pattern 3: Explicit Assumptions
  - Mọi assumption phải được state rõ ràng
  - Mark với "[ASSUMPTION]" tag
  - Get confirmation trước khi proceed

Pattern 4: Incremental Validation
  - Break output into 200-300 word chunks
  - Validate at each checkpoint
  - "Does this look right so far?"

Pattern 5: Hard Gates (Exit Criteria)
  - Không proceed khi chưa đủ criteria
  - Checklist-driven progression
  - No silent assumptions

Pattern 6: One Question at a Time
  - Multiple questions overwhelm users
  - Multiple choice questions preferred
  - Follow-up for depth if needed
```

---

## 12. BUNDLE RECOMMENDATIONS (Curated Skill Sets)

### Starter Bundle (Universal)
```
@brainstorming → Planning
@debugging-strategies → Problem-solving
@security-auditor → Security
@api-design-principles → API quality
@uncle-bob-craft → Code quality
```

### Backend Engineer Bundle
```
@backend-architect → Architecture
@domain-driven-design → DDD
@cqrs-implementation → CQRS
@saga-orchestration → Distributed systems
@database-optimizer → DB performance
@event-sourcing-architect → Event sourcing
```

### Production Hardening Bundle
```
@security-auditor → Security
@production-code-audit → Code quality
@github-actions-templates → CI/CD
@error-handling-patterns → Resilience
@architecture-decision-records → Documentation
```
