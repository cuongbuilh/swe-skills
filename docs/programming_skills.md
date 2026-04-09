# 🔥 BỘ SKILLS LẬP TRÌNH (Tổng hợp từ @anonystick)

> **Nguồn:** YouTube @anonystick (Tips Javascript) + Blog anonystick.com  
> **Cập nhật:** 2026-04-03  
> **Mục tiêu:** Senior Backend Engineer Level (Java, System Design, Cloud)

---

## 📊 TỔNG QUAN KIẾN THỨC

| Domain | Số Videos | Mức độ | Status |
|--------|-----------|--------|--------|
| Java Advanced (JUC, DDD) | 50+ | ⭐⭐⭐⭐⭐ | Documented |
| System Design | 30+ | ⭐⭐⭐⭐⭐ | Documented |
| Database Optimization | 60+ | ⭐⭐⭐⭐⭐ | Documented |
| Spring Boot Architecture | 59 | ⭐⭐⭐⭐ | Documented |
| Kafka / Message Queue | 29 | ⭐⭐⭐⭐ | Documented |
| Redis (Level 1-5) | 37 | ⭐⭐⭐⭐⭐ | Documented |
| Node.js Backend | 114 | ⭐⭐⭐ | Reference |
| Go Backend | 72 | ⭐⭐⭐ | Reference |
| NestJS Backend | 48 | ⭐⭐⭐ | Reference |
| DevOps (Docker/K8S) | 20+ | ⭐⭐⭐⭐ | Documented |

---

## 🏆 SKILL TREE (Senior Backend Engineer)

```
SENIOR BACKEND ENGINEER
│
├── 💻 JAVA MASTERY
│   ├── JUC (Concurrency) → ThreadPool, CompletableFuture, Locks
│   ├── DDD → Entity, Aggregate, Repository, Domain Events
│   ├── Spring Boot 3.x → Security, JPA, Actuator, Observability
│   └── Performance → Excel streaming, Chunked upload, GC tuning
│
├── 🏛️ SYSTEM DESIGN
│   ├── Scalability → Horizontal scaling, Stateless services
│   ├── High Availability → SPOF elimination, Failover
│   ├── Rate Limiting → Token bucket, Redis-based
│   ├── Distributed Systems → Saga, CQRS, Event Sourcing
│   └── Microservices → API Gateway, Service Mesh, Decomposition
│
├── 🗄️ DATABASE MASTERY  
│   ├── MySQL → Indexing, Transactions (MVCC), Partitioning
│   ├── Redis → Data structures, Pipeline, Lua, Patterns
│   ├── Optimization → N+1, COUNT(*), Full-text search
│   └── Patterns → Cache-aside, Write-through, Connection pools
│
├── 📨 MESSAGING
│   ├── Kafka → Topic/Partition, consumer groups, scaling
│   ├── RabbitMQ → Routing, exchanges, DLQ
│   └── Patterns → Saga, Outbox, Event-driven
│
├── 🚀 DEVOPS
│   ├── Docker → Multi-stage builds, Compose
│   ├── Kubernetes → Deployment, HPA, Services
│   ├── Nginx → Load balancing, Rate limiting, SSL
│   └── Monitoring → Prometheus, Grafana, ELK
│
└── 💡 SENIOR MINDSET
    ├── Clean Code → Naming, Functions, SOLID
    ├── Trade-offs → Performance vs Cost vs Complexity
    ├── Interview Skills → System Design + Coding
    └── Architecture → Choose right tool for right job
```

---

## 🎯 REAL-WORLD PROJECTS (từ @anonystick)

### 1. vetautet.com - Train Booking System (DDD)
- **Stack:** Java + Spring Boot + Go + NestJS + MySQL + Redis
- **Patterns:** DDD, Master-Slave, Sentinel, Local Cache
- **Challenges:** Flash Sale (BOT prevention), High Concurrency
- **Key Learning:** Saga Pattern, Distributed Transactions, DDD structure

### 2. TRYBUY - Ecommerce Social Platform
- **Stack:** Vite + React + React Native + NestJS + Redis + Elasticsearch + AWS
- **Features:** Marketplace for developers, buy/sell equipment
- **Architecture:** Microservices, Event-driven

### 3. Ecommerce Microservices Series (48 episodes)
- API Gateway with Security OneToken
- Distributed services with Kafka
- Complete shopping flow

---

## 📚 SKILL FILES REFERENCE

| File | Nội dung |
|------|----------|
| `.agent/skills/java_advanced.md` | JUC, DDD, Spring Boot, Performance |
| `.agent/skills/system_design.md` | System Design, Microservices, Distributed |
| `.agent/skills/database_optimization.md` | MySQL, Redis, MongoDB optimization |
| `.agent/skills/backend_architecture.md` | Clean Architecture, API Design, Auth |
| `.agent/skills/devops_infra.md` | Docker, K8S, Kafka, Nginx, Monitoring |

---

## 🔑 KEY FORMULAS & RULES (Senior phải biết)

### Thread Pool Sizing
```
IO-intensive: N_threads = N_cpu × (1 + Wait_time / Compute_time)
CPU-intensive: N_threads = N_cpu
Connection pool: pool_size = (N_cpu × 2) + 1
```

### Redis Performance
```
100 commands sequential: ~100ms
100 commands pipeline:   ~1ms        → 100x faster!
```

### MySQL Optimization
```
SELECT COUNT(*) 13M rows: 4.2s → 0.002s  (counter table)
Full-text search 13M rows: 6s → 1s       (FULLTEXT index)
```

### Kafka Throughput
```
Scale partitions = Scale throughput (linear)
#consumers ≤ #partitions in consumer group
```

---

## 🏅 SENIOR INTERVIEW CHECKLIST

### Must-Know Topics (seen in JD 33M-80M jobs)
- [ ] **Java Multithreading** - Race condition, Deadlock, JMM
- [ ] **Redis data structures** - String, Hash, List, Set, ZSet, Stream
- [ ] **MySQL Transaction Isolation** - 4 levels, MVCC
- [ ] **Kafka ordering guarantee** - Per partition, same key = same partition
- [ ] **System Design: Feed System** - Fan-out on write vs read
- [ ] **Bloom Filter** - Use case, false positive rate
- [ ] **Saga Pattern** - Choreography vs Orchestration
- [ ] **Rate Limiting** - Token bucket, implementation
- [ ] **CAP Theorem** - Trade-offs, real use cases
- [ ] **Connection Pool** - Sizing, tuning, leak detection
- [ ] **JWT Security** - Refresh token rotation, storage
- [ ] **High Concurrency** - What happens at QPS 1M
- [ ] **SPOF** - Identify and eliminate
- [ ] **Database sharding** - Horizontal partitioning strategies
- [ ] **Distributed locking** - Redis SETNX, Lua script

---

## 💬 WISDOM FROM @anonystick

> "Senior không chỉ là code chạy được, mà còn phải nghĩ đến scale, cost, và người đến sau."

> "Đừng chỉ trả về `c.JSON(200, data)`. Hề thống lớn cần error codes rõ ràng."

> "Kẻ yếu phàn nàn về môi trường, kẻ mạnh tự thay đổi bản thân."

> "BOT không tấn công theo kiểu DDoS hay SQL Injection. Chúng giả làm user thật."

> "Connection pool too many = slower. Too few = bottleneck. Dùng công thức!"

> "Redis Pipeline là vũ khí bí mật - 100x performance improvement."

---

## 🗺️ LEARNING ROADMAP

```
Month 1: Java Foundation
  Week 1-2: JUC Concurrency (ThreadPool, locks, atomic)
  Week 3-4: Spring Boot 3 Senior structure

Month 2: Database & Caching  
  Week 1-2: MySQL deep dive (indexes, transactions)
  Week 3-4: Redis (all data structures + pipeline + Lua)

Month 3: System Design
  Week 1-2: Design patterns + Microservices
  Week 3-4: Kafka + Event-driven architecture

Month 4: Senior Level
  Week 1-2: Real project: Build ecommerce microservices
  Week 3-4: Performance optimization + Interview prep
```
