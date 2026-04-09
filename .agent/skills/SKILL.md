---
name: senior_backend_skills
description: |
  Bộ skills Senior Backend Engineering tổng hợp từ nhiều nguồn chất lượng cao.
  Bao gồm: Java Advanced, System Design, Security, DSA, Design Patterns,
  Unit Testing, SonarQube, Spring Boot Best Practices.
  Dùng SKILL ROUTER bên dưới để biết ngay cần đọc file nào.
---

# 🧠 Senior Backend Engineering — SKILL INDEX

> Version: 3.0 | Updated: 2026-04-04  
> Workspace: `d:\ai-workspace\learn_java`
> Skills: 18 files | Workflows: 2

---

## 🚦 SKILL ROUTER — Dùng file nào khi gặp bài toán gì?

```
BÀI TOÁN / TASK                          → ĐỌC SKILL FILE
─────────────────────────────────────────────────────────────────────────────
🏗️ Thiết kế hệ thống mới                 → /build-system workflow
⚡ Phát triển tính năng mới              → /feature-dev workflow

📐 DESIGN & ARCHITECTURE
  Chọn architecture (Monolith vs Micro)  → system_design.md
  DDD / CQRS / Event Sourcing            → distributed_systems_patterns.md (Part 7)
  API Design (REST, versioning)          → backend_architecture.md
  FAANG-level design (ByteByteGo)        → bytebytego_system_design.md
  Clean Architecture, Hexagonal          → backend_architecture.md
  CAP Theorem, PACELC, BASE              → distributed_systems_patterns.md (Part 1)
  Coupling types + reduction patterns    → distributed_systems_patterns.md (Part 4)

☕ JAVA CODE
  Java 21 features (Virtual Thread, etc) → java_official_curriculum.md
  Java Advanced (JUC, Lock, Async)       → java_advanced.md
  Spring Boot setup & best practices     → springboot_best_practices.md
  Spring + Java learning path            → java_spring_curriculum.md

📦 DESIGN PATTERNS & PRINCIPLES
  SOLID, DRY, KISS, YAGNI, GRASP        → programming_principles_patterns.md
  23 GoF Patterns (Strategy, Observer..) → programming_principles_patterns.md
  Refactoring Code Smells                → programming_principles_patterns.md
  Anti-patterns to avoid                 → programming_principles_patterns.md

🗄️ DATABASE & PERFORMANCE
  MySQL optimization, Indexes             → database_optimization.md
  Redis (cache, pipeline, Lua)           → database_optimization.md
  COUNT(*) optimization                  → database_optimization.md
  Sharding, Read Replicas                → database_optimization.md

🔒 SECURITY
  OAuth2, JWT, OpenID Connect            → api_security_best_practices.md
  Zero Trust, Token Exchange             → api_security_best_practices.md
  OWASP Top 10, BOLA, BFLA              → api_security_best_practices.md
  API Security Maturity Level            → api_security_best_practices.md

🔬 CODE QUALITY
  SonarQube Quality Gate                 → sonarqube_compliance.md
  Bug/Vulnerability fix patterns         → sonarqube_compliance.md
  JaCoCo coverage setup                  → sonarqube_compliance.md
  Quick Fix Cheatsheet                   → sonarqube_compliance.md

🧪 TESTING
  Unit Test best practices               → unit_testing_best_practices.md
  JUnit 5 / Mockito / AssertJ            → unit_testing_best_practices.md
  @WebMvcTest, @DataJpaTest, Testcontainers → unit_testing_best_practices.md
  F.I.R.S.T principles, Test Pyramid    → unit_testing_best_practices.md

🔢 ALGORITHMS & DATA STRUCTURES
  Big-O complexity analysis              → dsa_algorithms.md
  Array, LinkedList, Tree, Graph, Heap   → dsa_algorithms.md
  Two Pointers, Sliding Window, DP       → dsa_algorithms.md
  LeetCode patterns, Binary Search       → dsa_algorithms.md
  Java Collections performance           → dsa_algorithms.md

🚀 DEVOPS & INFRA (existing)
  Docker, Kubernetes, Helm               → devops_infra.md
  Kafka (producer, consumer, Saga)       → devops_infra.md
  CI/CD, Monitoring (Prometheus/Grafana) → devops_infra.md

🌐 NETWORKING & INFRASTRUCTURE (Deep Dive)
  OSI Model, TCP vs UDP                 → infrastructure_deep_dive.md
  DNS (A/CNAME/MX, TTL, nslookup)      → infrastructure_deep_dive.md
  HTTP/HTTPS, TLS handshake, headers    → infrastructure_deep_dive.md
  Docker (Dockerfile, Compose, Network) → infrastructure_deep_dive.md
  Kubernetes (Deployment/Service/Ingress/HPA) → infrastructure_deep_dive.md
  Kafka deep dive (partition/consumer group/DLQ) → infrastructure_deep_dive.md
  RabbitMQ (exchange types, routing)    → infrastructure_deep_dive.md
  Redis advanced (eviction/Sentinel/Cluster/Streams) → infrastructure_deep_dive.md
  Nginx (reverse proxy/LB/rate limit/SSL) → infrastructure_deep_dive.md
  PostgreSQL/MySQL tuning               → infrastructure_deep_dive.md
  Infrastructure decision matrix        → infrastructure_deep_dive.md (Part 8)

🔧 DISTRIBUTED SYSTEMS PATTERNS (Deep Dive)
  CAP Theorem, PACELC, consistency models → distributed_systems_patterns.md (Part 1)
  Sync vs Async communication           → distributed_systems_patterns.md (Part 2)
  Data serialization (JSON/Protobuf/Avro) → distributed_systems_patterns.md (Part 2)
  DB scalability hierarchy              → distributed_systems_patterns.md (Part 3)
  Denormalization, Materialized Views   → distributed_systems_patterns.md (Part 3)
  Hot/Warm/Cold data tiering            → distributed_systems_patterns.md (Part 3)
  UUID v7 / Snowflake ID strategy       → distributed_systems_patterns.md (Part 3)
  Consistent Hashing, Hash Ring         → distributed_systems_patterns.md (Part 3)
  Location/Temporal/Schema coupling     → distributed_systems_patterns.md (Part 4)
  Selective Data Replication            → distributed_systems_patterns.md (Part 4)
  Event-Driven Architecture (EDA)       → distributed_systems_patterns.md (Part 4)
  Saga (Choreography vs Orchestration)  → distributed_systems_patterns.md (Part 5)
  Dual Write + Outbox Pattern           → distributed_systems_patterns.md (Part 5)
  Idempotent Consumer                   → distributed_systems_patterns.md (Part 5)
  Change Data Capture (CDC/Debezium)    → distributed_systems_patterns.md (Part 5)
  Circuit Breaker (Resilience4j)        → distributed_systems_patterns.md (Part 6)
  Retry + Exponential Backoff + Jitter  → distributed_systems_patterns.md (Part 6)
  Bulkhead Pattern                      → distributed_systems_patterns.md (Part 6)
  Rate Limiter + Timeout                → distributed_systems_patterns.md (Part 6)
  Event Sourcing                        → distributed_systems_patterns.md (Part 7)
  CQRS + Projections                    → distributed_systems_patterns.md (Part 7)
  Distributed Tracing (OpenTelemetry)   → distributed_systems_patterns.md (Part 8)
  Chaos Engineering                     → distributed_systems_patterns.md (Part 8)
  Pattern Selection Guide               → distributed_systems_patterns.md (Part 9)

🤖 AGENTIC WORKFLOW
  How to design agents/workflows         → awesome_skills_patterns.md
  Brainstorming, ADR, Debugging          → awesome_skills_patterns.md
```

---

## 📁 SKILL FILES CATALOG

### 🏛️ Core Architecture & System Design

#### @anonystick — Vietnam Senior Backend
| Skill | File | Size |
|-------|------|------|
| Java Advanced (JUC, DDD, Spring) | `java_advanced.md` | 8KB |
| System Design (Microservices, Distributed) | `system_design.md` | 9KB |
| Database Optimization (MySQL, Redis) | `database_optimization.md` | 12KB |
| Backend Architecture (Clean Arch, API, Auth) | `backend_architecture.md` | 11KB |
| DevOps Infrastructure (Docker, K8S, Kafka) | `devops_infra.md` | 13KB |

> 🔗 Source: https://www.youtube.com/@anonystick  
> Focus: Performance, scalability, Java interview prep Vietnam

#### ByteByteGo — FAANG-level System Design
| Skill | File | Size |
|-------|------|------|
| ByteByteGo System Design | `bytebytego_system_design.md` | 18KB |

> 🔗 Source: bytebytego.com (Alex Xu)  
> Key: Back-of-envelope estimation, Consistent Hashing, Sharding, FAANG interview framework

---

### ☕ Java & Spring

#### Java Official Curriculum (Oracle/OpenJDK)
| Skill | File |
|-------|------|
| Java Official Curriculum (Beginner→JVM) | `java_official_curriculum.md` |

> 🔗 Source: https://dev.java/learn/ (Java 26)  
> Key: Records, Sealed Classes, Pattern Matching, Virtual Threads (Java 21), GC tuning

#### Java + Spring Learning Path
| Skill | File |
|-------|------|
| Java + Spring 7-Chapter Curriculum | `java_spring_curriculum.md` |

> 🔗 Source: https://github.com/simantaturja/Learn-Java-Spring  
> Key: OOP, Collections, Streams, Concurrency, SOLID, Spring Data JPA, Spring Security

#### Spring Boot Best Practices (25 practices)
| Skill | File |
|-------|------|
| Spring Boot 25 Best Practices | `springboot_best_practices.md` |

> 🔗 Source: https://github.com/arsy786/springboot-best-practices  
> Key: Packaging, Constructor Injection, Slf4j, Bean Validation, Exception Handling, Caching, Pagination

---

### 🔐 Security

#### Curity API Security Best Practices
| Skill | File |
|-------|------|
| API Security 16 Best Practices | `api_security_best_practices.md` |

> 🔗 Source: https://curity.io/resources/learn/api-security-best-practices/  
> Key: Gateway, Central OAuth, JWT internal vs external, Token Exchange, Phantom Token Pattern,  
> Scopes/Claims, Zero Trust, JWKS rotation, Token Handler (BFF), Maturity Level 0→4

---

### 📐 Principles & Patterns

#### Programming Principles + 23 GoF Design Patterns
| Skill | File |
|-------|------|
| Principles + 23 GoF Design Patterns | `programming_principles_patterns.md` |

> 🔗 Source: refactoring.guru + GoF Book  
> **Principles:** SOLID (5), DRY, KISS, YAGNI, Law of Demeter, GRASP (9)  
> **Patterns:** Creational (5) · Structural (7) · Behavioral (11)  
> **Anti-patterns:** God Class, Spaghetti, Anemic Model, Feature Envy  
> **Refactoring:** Code Smells, Extract Method, Guard Clause

---

### 🔬 Code Quality & Testing

#### SonarQube Compliance Guide
| Skill | File |
|-------|------|
| SonarQube Compliance (Java/Spring Boot) | `sonarqube_compliance.md` |

> 🔗 Source: docs.sonarsource.com  
> Key: Quality Gate (0 Bugs, 0 Vulns, Coverage ≥80%, Duplication ≤3%),  
> Bug/Vuln/Hotspot/CodeSmell fix patterns, JaCoCo, Maven plugin, Quick Fix Cheatsheet

#### Unit Testing Best Practices
| Skill | File |
|-------|------|
| Unit Testing Guide (Java/Spring Boot) | `unit_testing_best_practices.md` |

> 🔗 Source: JUnit 5 docs + Baeldung + dev.to + rieckpil.de  
> **Stack:** JUnit 5 + Mockito + AssertJ + Testcontainers  
> **Key:** F.I.R.S.T · Test Pyramid · @WebMvcTest · @DataJpaTest · BDDMockito  
> **Patterns:** Object Mother · WireMock · Clock injection · Awaitility

---

### 🔢 Data Structures & Algorithms

#### DSA Complete Guide (Java)
| Skill | File |
|-------|------|
| DSA Complete Guide | `dsa_algorithms.md` |

> 🔗 Source: bigocheatsheet.com + GeeksforGeeks + CLRS  
> **Complexity:** Big-O rules (time + space)  
> **Data Structures:** Array, LinkedList, Stack, Queue, HashMap, BST, Heap, Graph, Trie  
> **Sorting:** Merge Sort, Quick Sort, Heap Sort, Counting Sort  
> **Techniques:** Two Pointers · Sliding Window · Binary Search on Answer · DP (10 patterns) ·  
>   Greedy · Divide&Conquer · Backtracking · Union-Find · Monotonic Stack · Prefix Sum  
> **Recognition:** Problem → Technique mapping table  
> **Java Tips:** int[] vs Integer[], StringBuilder, bit tricks, Collections choice

---

### 🤖 Agentic Workflow Patterns

#### Antigravity Awesome Skills
| Skill | File |
|-------|------|
| Awesome Skills Meta-Patterns | `awesome_skills_patterns.md` |

> 🔗 Source: https://github.com/sickn33/antigravity-awesome-skills  
> Key: Brainstorming Framework, Architecture ADRs, Debugging Strategies,  
> Security Auditor (OWASP), DDD Router, CQRS, Saga Orchestration, API Design Standards

---

### 🔧 Distributed Systems Patterns

#### Sairyss System Design Patterns + Research
| Skill | File |
|-------|------|
| Distributed Systems Complete Patterns | `distributed_systems_patterns.md` |

> 🔗 Source: github.com/Sairyss/system-design-patterns + microservices.io + Martin Fowler  
> **Theorems:** CAP, PACELC, BASE, ACID, Consistency Models (Linearizability/Causal/Eventual)  
> **Comm:** Sync vs Async, gRPC, Protobuf/Avro schema evolution  
> **Scalability:** DB hierarchy, Denormalization, Materialized Views, Hot/Warm/Cold, Consistent Hashing  
> **Coupling:** Location/Temporal/Schema coupling, Selective Data Replication, EDA  
> **Transactions:** 2PC (why it fails), Saga (Choreography + Orchestration), Workflow Engines  
> **Data Consistency:** Outbox Pattern, Idempotent Consumer, CDC (Debezium)  
> **Resilience:** Circuit Breaker, Retry+Backoff+Jitter, Bulkhead, Rate Limiter (Resilience4j)  
> **Advanced:** Event Sourcing, CQRS+Projections, Distributed Tracing (OpenTelemetry), Chaos Engineering  
> **ID Strategy:** UUID v7 vs Snowflake vs ULID

---

### 🌐 Networking & Infrastructure

#### Infrastructure Deep Dive
| Skill | File |
|-------|------|
| Infrastructure Deep Dive (Networking→DB) | `infrastructure_deep_dive.md` |

> 🔗 Source: nginx.org + redis.io + kafka.apache.org + kubernetes.io  
> **Networking:** OSI/TCP-IP, TCP 3-way handshake, DNS records, HTTP/1.1/2/3  
> **Docker:** Multi-stage builds, layer caching, Compose, KRaft Kafka, JVM container flags  
> **Kubernetes:** Pod/Deployment/Service/Ingress, HPA, ConfigMap/Secret, kubectl cheatsheet  
> **Kafka:** Partition/Consumer Group/Offset/DLQ, Spring Kafka producer/consumer  
> **Redis:** All data structures, cache strategies, eviction policies, Sentinel vs Cluster  
> **Nginx:** Production reverse proxy config, rate limiting, SSL termination, upstream keepalive  
> **Database:** ACID isolation levels, B-tree/covering/partial indexes, EXPLAIN ANALYZE, PgBouncer

---


### Performance Numbers to Remember
| Scenario | Result | Source |
|----------|--------|--------|
| Redis Pipeline vs Sequential | **100x faster** | anonystick |
| Optimal thread pool (I/O-bound) | **CPU × 2 + 1** | anonystick |
| COUNT(*) optimization | **4.2s → 0.002s** | anonystick |
| Full-text search 13M rows | **6s → 1s** | anonystick |
| Excel 1M rows import | **2min → 10s** | anonystick |
| Unit test execution target | **< 100ms each** | JUnit best practice |
| Test Pyramid split | **70/20/10 %** | Martin Fowler |
| SonarQube coverage target | **≥ 80%** | SonarQube |
| Circuit Breaker: open when | **≥ 50% failure rate** | Resilience4j default |
| Retry max attempts (prod) | **3 attempts + backoff** | Best practice |
| Outbox polling interval | **1-5 seconds** | Best practice |
| K8s HPA CPU trigger | **70% utilization** | Best practice |
| Redis Sentinel quorum min | **3 sentinels** | Redis docs |
| PostgreSQL shared_buffers | **25% of RAM** | PostgreSQL docs |
| MySQL innodb_buffer_pool | **50-80% of RAM** | MySQL docs |
| Replication lag alert | **> 5 seconds** | SRE best practice |

### Big-O Cheatsheet (DSA)
| Complexity | Name | Example |
|-----------|------|---------|
| O(1) | Constant | HashMap.get(), array access |
| O(log n) | Logarithmic | Binary search, BST |
| O(n) | Linear | Loop, Kadane's |
| O(n log n) | Linearithmic | Merge sort, Heap sort |
| O(n²) | Quadratic | Nested loops → use HashMap |
| O(2ⁿ) | Exponential | Naive recursion → use DP |

### Pattern Recognition (DSA)
| Problem type | Use this |
|-------------|---------|
| Subarray sum/max | Sliding Window or Prefix Sum |
| Pairs with target | Two Pointers or HashSet |
| Sorted + search | Binary Search |
| Top-K elements | PriorityQueue (Heap) |
| "Number of ways" | Dynamic Programming |
| Islands/Components | BFS/DFS / Union-Find |
| Dependency order | Topological Sort |
| Next greater element | Monotonic Stack |

### Distributed Systems Quick Pick
| Problem | Pattern | File |
|---------|---------|------|
| DB + Kafka sync | **Outbox Pattern** | distributed_systems_patterns.md Part 5 |
| Duplicate messages | **Idempotent Consumer** | distributed_systems_patterns.md Part 5 |
| Distributed transaction | **Saga** (simple: Choreography, complex: Orchestration) | Part 5 |
| Downstream service flaky | **Circuit Breaker** | distributed_systems_patterns.md Part 6 |
| Retry without storm | **Exponential Backoff + Jitter** | distributed_systems_patterns.md Part 6 |
| Thread pool exhaustion | **Bulkhead** | distributed_systems_patterns.md Part 6 |
| Full audit trail needed | **Event Sourcing** | distributed_systems_patterns.md Part 7 |
| Read/write perf mismatch | **CQRS** | distributed_systems_patterns.md Part 7 |
| Find bug across services | **Distributed Tracing** | distributed_systems_patterns.md Part 8 |
| DB sync → Kafka | **CDC (Debezium)** | distributed_systems_patterns.md Part 5 |
| Cache key distribution | **Consistent Hashing** | distributed_systems_patterns.md Part 3 |
| Service calls service URL | Break with **Message Broker** | distributed_systems_patterns.md Part 4 |

---

## 🎯 SENIOR MINDSET RULES

```
1. 📏 Measure before optimize    → Profile first, don't guess
2. 🧱 Choose boring technology  → Proven > cutting-edge in production
3. 💨 Fail fast                 → Surface errors early, don't swallow exceptions
4. 🛡️ Design for failure        → Circuit breakers, retries, timeouts, Bulkheads
5. 🗂️ Cache is not free         → Invalidation is hard, TTL carefully, watch evictions
6. 🔄 Eventual consistency OK   → For most non-financial features
7. 📝 Document trade-offs       → Not WHAT but WHY
8. 🧪 Test the behavior         → Not the implementation (fragile tests)
9. 🔒 Security by design        → Zero Trust, not bolted-on auth
10. 🌱 YAGNI                    → Build only what's needed NOW
11. 📦 Prefer Async over Sync   → Between services: async = resilient; sync = fragile
12. 🔑 Design Idempotent APIs   → Clients retry, your system must handle it
13. 🚨 One write at a time       → Never dual-write; use Outbox Pattern
14. 📊 Strong consistency costs  → CAP: choose the right trade-off for each data type
15. 🔍 Observe everything        → Logs + Metrics + Traces are non-negotiable in prod
```
