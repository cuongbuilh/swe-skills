---
description: System Design + Implementation workflow - Từ bài toán → hệ thống hoàn chỉnh
---

# 🏗️ SYSTEM BUILDER WORKFLOW

> Áp dụng khi nhận được một bài toán cần xây dựng hệ thống.
> Workflow này kết hợp TẤT CẢ skills đã học:
>
> | Phase | Skills cần đọc |
> |-------|---------------|
> | Phase 0-1 (Problem + Estimation) | `system_design.md`, `bytebytego_system_design.md` |
> | Phase 2 (Architecture)           | `backend_architecture.md`, `system_design.md`, `programming_principles_patterns.md` |
> | Phase 2 (Distributed Design)     | **`distributed_systems_patterns.md`** (CAP, coupling, EDA, Saga) |
> | Phase 3 (Data Model)             | `database_optimization.md`, `infrastructure_deep_dive.md` (Part 7) |
> | Phase 4 (Security)               | `api_security_best_practices.md` |
> | Phase 5 (Scalability)            | `distributed_systems_patterns.md` (Part 3), `infrastructure_deep_dive.md` |
> | Phase 5 (Resilience)             | **`distributed_systems_patterns.md`** (Part 6: CB/Retry/Bulkhead) |
> | Phase 5 (Consistency)            | **`distributed_systems_patterns.md`** (Part 5: Outbox/Saga/Idempotent) |
> | Phase 6 (Implementation)         | `springboot_best_practices.md`, `java_advanced.md`, `programming_principles_patterns.md` |
> | Phase 6 (Code Quality)           | `sonarqube_compliance.md` |
> | Phase 6 (Testing)                | `unit_testing_best_practices.md` |
> | Phase 7 (Observability)          | `distributed_systems_patterns.md` (Part 8: Tracing), `devops_infra.md` |
> | Phase 8 (Deployment)             | `infrastructure_deep_dive.md` (K8s Parts 2-3), `devops_infra.md` |
> | DSA (nếu cần optimize algo)      | `dsa_algorithms.md` |

---

## PHASE 0: PROBLEM INTAKE (Understanding Lock 🔒)

> ⚠️ KHÔNG CODE BẤT KỲ THỨ GÌ cho đến khi hoàn thành phase này.

### Step 0.1 — Đọc và Parse bài toán

Đặt các câu hỏi để làm rõ 5W1H:

```
WHAT:  Hệ thống cần làm gì? (core functionality)
WHO:   Users là ai? (end-users, admins, services, bots?)
WHY:   Business value là gì? (vấn đề đang giải quyết)
WHEN:  Timeline? MVP vs Full System?
WHERE: Deploy ở đâu? (cloud, on-prem, hybrid)
HOW:   Có constraints gì? (budget, team size, tech stack yêu cầu)
```

### Step 0.2 — Extract Requirements

```
FUNCTIONAL REQUIREMENTS:
  □ Core features (must-have)
  □ Secondary features (nice-to-have)
  □ Out of scope (explicitly)

NON-FUNCTIONAL REQUIREMENTS (NFRs):
  □ Scale: X users, Y requests/sec, Z data GB
  □ Availability: 99.x% SLA (4 nines = 52min/year downtime)
  □ Latency: < X ms p99
  □ Consistency: Strong vs Eventual
  □ Security: Auth requirements, compliance (GDPR, PCI-DSS)
  □ Cost: Budget constraints
```

### Step 0.3 — Understanding Lock ✅

Trước khi tiếp tục, **xác nhận** với người yêu cầu:

```
"Tôi hiểu bài toán như sau:
  - Functional: [list]
  - NFRs: [scale/latency/availability]
  - Out of scope: [list]
  - Timeline: [MVP/Full]

Có đúng không? Tôi sẽ bắt đầu design sau khi được confirm."
```

---

## PHASE 1: BACK-OF-ENVELOPE ESTIMATION (ByteByteGo)

### Step 1.1 — Traffic Estimation

```
Daily Active Users (DAU): X
Write QPS = DAU * writes_per_day / 86,400
Read QPS  = Write QPS * read:write_ratio

Peak QPS  = Avg QPS * 2~3x (spike factor)

Example:
  10M DAU, 1 write/day, 10 reads/write
  Write QPS = 10M * 1 / 86,400 = ~116 QPS
  Read  QPS = 116 * 10 = ~1,160 QPS
  Peak  QPS = 1,160 * 3 = ~3,500 QPS
```

### Step 1.2 — Storage Estimation

```
Storage per record = X KB
Records per day    = Write QPS * 86,400
5-year storage     = Records/day * 365 * 5 * record_size

Media/File storage: size * DAU * uploads_per_user * days
```

### Step 1.3 — Memory Estimation (Cache)

```
80-20 rule: 20% data handles 80% traffic
Cache size = 0.2 * daily_read_data_size
Cache Hit Rate target: > 80%
```

### Step 1.4 — Network Bandwidth

```
Incoming = Write QPS * avg_payload_size
Outgoing = Read QPS  * avg_response_size
CDN bandwidth = static_content_QPS * avg_static_size
```

### Step 1.5 — Server Count

```
Threads per server = CPU_cores * 2 + 1 (I/O-bound)
Servers needed     = Peak_QPS / requests_per_server
```

---

## PHASE 2: HIGH-LEVEL ARCHITECTURE DESIGN

### Step 2.1 — Choose Architecture Style

```
Đánh giá sử dụng DDD viability check:

IF (domain is simple + team is small + requirements are stable):
  → CRUD Monolith (start here, migrate later)

ELSE IF (domain has multiple bounded contexts + team is cross-functional):
  → Microservices (1 service per bounded context)

ELSE IF (event-heavy + async + decoupled):
  → Event-Driven Architecture (CQRS + Event Sourcing)

ELSE IF (mix of the above):
  → Modular Monolith (architect like microservices, deploy as one)
```

### Step 2.2 — Core Components Diagram

```
Draw the following components:
  □ Client(s): Browser / Mobile / 3rd-party API
  □ CDN: for static content
  □ API Gateway: entry point, rate limit, auth
  □ Load Balancer: distribute traffic
  □ Services: core business services
  □ Message Queue: async decoupling (Kafka/RabbitMQ)
  □ Databases: per service (polyglot persistence)
  □ Cache: Redis (session, hot data)
  □ Search: Elasticsearch (full-text)
  □ Storage: S3/MinIO (files/media)
  □ Monitoring: Prometheus + Grafana
  □ Service Mesh: Istio/Linkerd (if microservices)
```

### Step 2.3 — Data Flow

```
Happy Path (write):
  Client → Gateway → Service → DB + Cache invalidate + Event publish

Happy Path (read):
  Client → Gateway → Service → Cache hit? → return
                                          ↓ miss
                                          DB → populate cache → return

Async paths:
  Event → Consumer → Downstream service (eventual consistency)
```

### Step 2.4 — API Design (RESTful)

```
Naming:
  GET    /api/v1/resources          → list (paginated)
  GET    /api/v1/resources/{id}     → get one
  POST   /api/v1/resources          → create
  PUT    /api/v1/resources/{id}     → update (full)
  PATCH  /api/v1/resources/{id}     → update (partial)
  DELETE /api/v1/resources/{id}     → delete (soft preferred)

Response format (APIResponse<T> wrapper):
  {
    "status": 200,
    "message": "Success",
    "data": {...},
    "timestamp": "2024-01-15T10:30:00"
  }

Error format:
  {
    "status": 400,
    "error": "VALIDATION_ERROR",
    "message": "Input validation failed",
    "details": ["name: must not be blank"],
    "timestamp": "2024-01-15T10:30:00"
  }

Versioning: URI versioning (/api/v1/, /api/v2/)
Pagination: ?page=0&size=20&sort=createdAt,desc
```

---

## PHASE 3: DATA MODEL DESIGN

### Step 3.1 — Choose Database(s)

```
Decision matrix:

USE CASE                         → DATABASE
Structured relational data       → PostgreSQL / MySQL
Document/flexible schema         → MongoDB
High-speed cache/session         → Redis
Full-text search                 → Elasticsearch
Time-series (metrics/logs)       → InfluxDB / TimescaleDB
Graph relationships              → Neo4j
Wide-column (massive scale)      → Cassandra
Message queue                    → Kafka / RabbitMQ

Rule: Don't fight the database. Choose based on access patterns.
```

### Step 3.2 — Entity Relationship Design

```
For each entity:
  □ Define attributes (name, type, nullable, unique)
  □ Define relationships (1:1, 1:N, N:M)
  □ Define indexes (on foreign keys, search fields, sort fields)
  □ Define constraints (unique, not null, check)
  □ Define soft delete: deleted_at TIMESTAMP NULL

@Entity Design rules:
  □ Use IDENTITY generation for MySQL, SEQUENCE for PostgreSQL
  □ Always add: created_at, updated_at (audit fields)
  □ Enum → @Enumerated(EnumType.STRING) not ORDINAL
  □ Money → BigDecimal, never float/double
  □ Timezone → store in UTC, convert on display
```

### Step 3.3 — Sharding / Partitioning Strategy (if at scale)

```
When: > 10M rows or write > 10K QPS

Sharding strategies:
  1. Horizontal Sharding: by user_id % N (consistent hashing preferred)
  2. Range Sharding: by date (2024Q1, 2024Q2, ...)
  3. Geo Sharding: by region (US, EU, APAC)

Hotspot prevention:
  □ Don't shard on sequential IDs (causes hot shards)
  □ Use UUID v4 or Snowflake IDs
  □ Consistent hashing with virtual nodes
```

---

## PHASE 4: SECURITY DESIGN (Curity Framework)

### Step 4.1 — Authentication & Authorization

```
API Security Maturity Level? (Choose target):
  Level 2 (Standard):  Central OAuth + JWT + Scopes
  Level 3 (Advanced):  + Token Exchange + Zero Trust + JWKS
  Level 4 (Financial): + DPoP + mTLS + FAPI compliance

Flow:
  □ Central OAuth Authorization Server (Spring Authorization Server)
  □ JWT for internal services
  □ Opaque tokens for external clients (Phantom Token pattern)
  □ Scopes: coarse-grained (gateway)
  □ Claims: fine-grained (API level) → prevent BOLA (OWASP #1)
  □ Token Exchange for service-to-service
```

### Step 4.2 — Security Checklist per Service

```
□ HTTPS/TLS everywhere (no HTTP in production)
□ JWT validation: iss, aud, exp, signature (all must pass)
□ Rate limiting at gateway (per IP, per user, per API key)
□ Input validation: Bean Validation @Valid on all DTOs
□ SQL injection: use JPA/parameterized queries (never string concat)
□ XSS: escape HTML output, CSP headers
□ CSRF: disable for stateless APIs, enable for sessions
□ Sensitive data: BCrypt for passwords, env vars for secrets
□ Audit logging: who did what when (log user_id, action, resource_id)
□ Security headers: HSTS, X-Content-Type-Options, X-Frame-Options
```

### Step 4.3 — Zero Trust Validation

```
At each service (even internal):
  □ Validate JWT signature (JWKS endpoint)
  □ Check scopes + claims for authorization
  □ Deny by default, allow by explicit policy
  □ mTLS between services (Istio/Kubernetes)
```

---

## PHASE 5: SCALABILITY & PERFORMANCE DESIGN

### Step 5.1 — Caching Strategy

```
Cache layers:
  L1: Application cache (Caffeine/Guava, in-process)
      → Use for: static config, rarely-changing reference data
      → TTL: minutes to hours

  L2: Distributed cache (Redis)
      → Use for: session, hot entities, computed results
      → TTL: aligned to business TTL
      → Eviction: LRU or LFU

Cache patterns:
  □ Cache-Aside (Lazy): load on miss (most common)
  □ Write-Through: write to cache AND DB together
  □ Write-Behind: write to cache, async to DB (risky)
  □ Read-Through: cache sits in front of DB

@Cacheable + Redis config:
  spring.cache.type=redis
  spring.data.redis.cache.ttl=600s (10 min default)

Cache invalidation:
  □ @CacheEvict on update/delete
  □ Event-driven invalidation (cache-invalidation service)
  □ TTL-based (last resort)
```

### Step 5.2 — Database Optimization

```
Indexes (from anonystick):
  □ Add index on: foreign keys, WHERE fields, ORDER BY fields
  □ Composite index: column order matters (most selective first)
  □ Avoid: index on high-cardinality binary (bool, enum few values)
  □ Covering index: include all columns in query

Query optimization:
  □ SELECT only needed columns (avoid SELECT *)
  □ Paginate all list queries (LIMIT/OFFSET or cursor-based)
  □ @Transactional(readOnly=true) for read-only methods
  □ N+1 problem: use @EntityGraph or JOIN FETCH
  □ Batch operations: batch insert/update > individual

Count optimization:
  □ Avoid COUNT(*) on large tables → use counter table or Redis counter
  □ Use information_schema for approximate counts

Sharding/Read Replicas:
  □ Read replicas for read-heavy loads
  □ Master for writes, replicas for reads
  □ CQRS: separate read DB from write DB
```

### Step 5.3 — Async & Decoupling

```
When to use message queue:
  □ Fire-and-forget (email, notification, analytics)
  □ Heavy processing (image resize, PDF generation)
  □ Cross-service communication (order → inventory → shipping)
  □ Rate control (smooth out traffic spikes)

Kafka patterns:
  □ Topic naming: {service}.{entity}.{event} (orders.order.created)
  □ Consumer groups for parallel processing
  □ Idempotent consumers (handle duplicate messages)
  □ DLQ (Dead Letter Queue) for failed messages
  □ Saga: orchestration pattern for distributed transactions

Saga Design:
  □ Happy path: step1 → step2 → step3 → [DONE]
  □ Compensation: step3 fail → compensate step3 → compensate step2 → compensate step1
  □ Each step: idempotent + can be compensated
```

---

## PHASE 6: SPRING BOOT IMPLEMENTATION

### Step 6.1 — Project Structure

```
{service-name}/
├── src/main/java/com/{company}/{service}/
│   ├── config/           → Spring configs (@Configuration)
│   │   ├── SecurityConfig.java
│   │   ├── RedisConfig.java
│   │   └── KafkaConfig.java
│   ├── controller/       → REST controllers (routing only)
│   │   └── {Entity}Controller.java
│   ├── service/          → Business logic
│   │   ├── {Entity}Service.java (interface)
│   │   └── {Entity}ServiceImpl.java
│   ├── repository/       → Spring Data JPA
│   │   └── {Entity}Repository.java
│   ├── domain/           → Entities + Domain Objects
│   │   ├── entity/
│   │   └── event/
│   ├── dto/              → Request/Response DTOs
│   │   ├── request/
│   │   └── response/
│   ├── mapper/           → MapStruct mappers
│   ├── exception/        → Custom exceptions
│   │   ├── GlobalExceptionHandler.java
│   │   └── {Specific}Exception.java
│   ├── event/            → Kafka producers/consumers
│   └── util/             → Utility classes
├── src/main/resources/
│   ├── application.yml
│   ├── application-dev.yml
│   ├── application-prod.yml
│   └── db/migration/     → Flyway migrations
├── src/test/java/        → Unit + Integration tests
├── Dockerfile
├── docker-compose.yml
└── pom.xml
```

### Step 6.2 — Implementation Order (Always follow this order)

```
1. pom.xml           → Dependencies (Spring Boot Parent + Starters)
2. application.yml   → Config (datasource, redis, kafka, jwt)
3. Entity            → @Entity with proper annotations
4. Repository        → JpaRepository + custom queries
5. DTOs              → Request/Response + Bean Validation
6. Mapper            → MapStruct @Mapper
7. Service Interface → Define contract
8. ServiceImpl       → Business logic (@Transactional)
9. Controller        → Route to service (@Valid, pagination)
10. ExceptionHandler → @RestControllerAdvice
11. SecurityConfig   → JWT filter + authorization rules
12. Tests            → Unit (Mockito) + Integration (MockMvc)
13. Flyway           → DB migrations
14. Dockerfile       → Containerize
```

### Step 6.3 — Code Quality Gates

```
Before committing:
  □ All unit tests pass: `mvn test`
  □ No System.out.println → use @Slf4j log               [see: sonarqube_compliance.md S106]
  □ No field injection → use constructor injection        [see: springboot_best_practices.md]
  □ All public methods have @Valid on DTOs
  □ All endpoints return ResponseEntity<APIResponse<T>>
  □ No hardcoded secrets → use application.yml + env vars
  □ SonarLint shows 0 critical issues                    [see: sonarqube_compliance.md]
  □ Test coverage ≥ 80%                                  [see: unit_testing_best_practices.md]
  □ No Sonar violations: S2076 SQL Injection, S2259 NPE, S2142 InterruptedException
```

---

## PHASE 7: OBSERVABILITY DESIGN

### Step 7.1 — Logging

```yaml
# application.yml
logging:
  level:
    root: INFO
    com.company.app: DEBUG
  pattern:
    console: "%d{HH:mm:ss} %-5level [%thread] [%X{traceId}] %logger{36} - %msg%n"
```

```java
// Structured logging (JSON for production):
@Slf4j
public class OrderService {
    public void processOrder(String orderId) {
        log.info("Processing order: {}", orderId);           // INFO
        log.debug("Order detail: {}", order);                 // DEBUG (dev only)
        log.error("Order failed: {}", orderId, exception);   // ERROR + stack trace
    }
}

// Correlation IDs for distributed tracing:
// Use Spring Cloud Sleuth or Micrometer Tracing
// X-Trace-Id header passes across services
```

### Step 7.2 — Metrics

```java
// Micrometer + Prometheus + Grafana stack
@Bean
MeterRegistry meterRegistry() {
    return new PrometheusMeterRegistry(PrometheusConfig.DEFAULT);
}

// Custom metrics:
@Autowired MeterRegistry registry;
registry.counter("orders.created", "status", "success").increment();
registry.timer("orders.processing.time").record(() -> processOrder(order));
registry.gauge("orders.pending.count", pendingOrders, List::size);
```

### Step 7.3 — Health Checks

```yaml
# Spring Actuator:
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: always
  health:
    redis:
      enabled: true
    db:
      enabled: true
```

---

## PHASE 8: DEPLOYMENT DESIGN

### Step 8.1 — Dockerfile

```dockerfile
# Multi-stage build (smaller image)
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", \
  "-Xms256m", "-Xmx512m", \
  "-XX:+UseZGC", \
  "app.jar"]
```

### Step 8.2 — Docker Compose (Local Dev)

```yaml
version: '3.9'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=dev
      - DB_HOST=postgres
      - REDIS_HOST=redis
    depends_on:
      - postgres
      - redis
      - kafka

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    ports:
      - "9092:9092"
    environment:
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092

volumes:
  postgres_data:
```

### Step 8.3 — Kubernetes (Production)

```yaml
# Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {service-name}
spec:
  replicas: 3
  selector:
    matchLabels:
      app: {service-name}
  template:
    spec:
      containers:
      - name: {service-name}
        image: {registry}/{service-name}:latest
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8080
          initialDelaySeconds: 30
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 20
        env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: {service-name}-secrets
              key: db-password
```

---

## PHASE 9: DECISION LOG (ADR)

> Ghi lại mọi architectural decision quan trọng.

```markdown
## ADR-{number}: {Title}

**Date:** YYYY-MM-DD  
**Status:** Proposed / Accepted / Deprecated

### Context
Vấn đề cần giải quyết là gì?

### Decision
Quyết định chọn gì?

### Alternatives Considered
| Option | Pros | Cons |
|--------|------|------|
| Option A (chosen) | ... | ... |
| Option B | ... | ... |

### Consequences
- ✅ Lợi ích: ...
- ⚠️ Đánh đổi: ...
- 📋 Action items: ...
```

---

## QUICK CHECKLIST

```
PHASE 0: ✅ Hiểu đúng bài toán (Understanding Lock)
  □ Functional requirements extracted
  □ NFRs defined (scale/latency/availability)
  □ Out of scope defined
  □ Confirmed with requester

PHASE 1: ✅ Estimation
  □ QPS calculated (write + read + peak)
  □ Storage estimated (5-year)
  □ Cache size estimated
  □ Server count estimated

PHASE 2: ✅ Architecture
  □ Architecture style chosen (Monolith/Microservices/EDA)
  □ Core components diagrammed
  □ Data flow defined
  □ API contracts designed

PHASE 3: ✅ Data Model
  □ Database(s) chosen with justification
  □ Entity design (indexes, constraints, audit fields)
  □ Sharding strategy (if needed)

PHASE 4: ✅ Security
  □ Auth/AuthZ flow designed (OAuth Level 2+)
  □ JWT strategy (internal vs external)
  □ Security checklist reviewed

PHASE 5: ✅ Scalability
  □ Caching strategy defined
  □ DB optimization plan
  □ Async/queue strategy for heavy work

PHASE 6: ✅ Implementation
  □ Project structure follows convention
  □ Implementation order followed (entity first, tests last)
  □ Code quality gates passed

PHASE 7: ✅ Observability
  □ Structured logging with correlation ID
  □ Metrics (Micrometer/Prometheus)
  □ Health checks (Spring Actuator)

PHASE 8: ✅ Deployment
  □ Dockerfile (multi-stage)
  □ Docker Compose for local dev
  □ K8s manifests for production

PHASE 9: ✅ Documentation
  □ ADRs written for key decisions
  □ README with setup instructions
  □ API docs (Swagger/OpenAPI)
```

---

## SỬ DỤNG WORKFLOW NÀY

Khi nhận bài toán, chạy:
```
workflow: build-system
Problem: [mô tả bài toán]
```

Sau đó đi từ **PHASE 0 → PHASE 9** theo thứ tự.  
KHÔNG skip Phase 0 (Understanding Lock).  
KHÔNG bắt đầu code trước Phase 2 (Architecture).
