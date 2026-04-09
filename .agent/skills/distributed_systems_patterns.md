---
name: distributed_systems_patterns
description: |
  Distributed Systems Patterns toàn diện.
  Sources: Sairyss/system-design-patterns, Microsoft Architecture Patterns,
  Martin Fowler, microservices.io, CAP/PACELC theorems.
  Covers: Consistency, Resilience, Event-Driven, Distributed Transactions,
  Scalability patterns, Coupling reduction.
---

# Distributed Systems Patterns — Complete Guide

> 🔗 Source: https://github.com/Sairyss/system-design-patterns  
> + Microsoft Architecture Docs + microservices.io + Martin Fowler  
> Focus: Production-grade patterns cho Java/Spring Boot microservices

---

## PART 1: FOUNDATIONAL THEOREMS

### 1.1 CAP Theorem

```
CAP: Trong distributed system bị network partition, phải chọn 1 trong 2:

         Consistency (C)           Availability (A)
           Every read sees          Every request gets
           most recent write        a (non-error) response

                        \        /
                    Network Partition (P)
                    (ALWAYS happens in distributed systems)

Real-world choices:
  CP systems (Consistency + Partition tolerance):
    → Return error if can't guarantee latest data
    → Examples: HBase, Zookeeper, MongoDB (with writeConcern=majority), Redis Cluster
    → Use for: Financial transactions, inventory, auth (can't have stale data)

  AP systems (Availability + Partition tolerance):
    → Return potentially stale data but never error
    → Examples: CouchDB, Cassandra, DynamoDB, DNS
    → Use for: Social feeds, product catalogs, analytics (stale data OK)

  CA systems (Consistency + Availability):
    → Only possible without network partition → impossible in true distributed systems
    → Single-node PostgreSQL/MySQL is effectively CA (no partition)
```

### 1.2 PACELC Theorem (Extension of CAP)

```
PACELC = "If Partition → choose A or C; Else → choose L or C"

PAC: Same as CAP (during partition)
ELC: During NORMAL operation (no partition):
     Consistency (C) ←— trade-off —→ Latency (L)

Why ELC matters:
  Strong consistency = need to coordinate across replicas → HIGH LATENCY
  Eventual consistency = no coordination needed → LOW LATENCY

           PA/EL           PA/EC           PC/EL           PC/EC
         DynamoDB          ????          BigTable/HBase   Zookeeper
         Cassandra                                        (avoid)
          (most NoSQL)

Backend Decision:
  USE CASE                         CHOOSE
  Financial transactions (orders, payments) → PC (CP)
  Social media likes/views                  → PA/EL (AP + Low Latency)
  Config/service discovery                  → PC/EC (strong consistency)
  Product catalog, user profiles            → PA/EL (high availability)
```

### 1.3 Consistency Models

```
Models (strongest → weakest):

1. LINEARIZABILITY (Strong Consistency)
   → Every read sees the MOST RECENT write
   → System behaves as if single copy of data
   → Requires distributed coordination (Raft, Paxos)
   → HIGH latency, LOW throughput
   → Use: financial ledgers, inventory stock checks

2. CAUSAL CONSISTENCY
   → Causally related ops appear in order (reply AFTER post)
   → Unrelated ops can be in any order
   → Better performance than linearizability
   → Use: Collaborative editing (Google Docs-like), social threads

3. EVENTUAL CONSISTENCY
   → Given no new writes, ALL replicas eventually converge
   → Reads may return STALE data temporarily
   → HIGH throughput, LOW latency
   → Use: DNS, social media likes, product ratings, shopping cart
   → BASE (Basically Available, Soft state, Eventually consistent)

ACID vs BASE:
  ACID (SQL)            BASE (NoSQL/Distributed)
  ─────────────────     ─────────────────────────
  Atomic                Basically Available
  Consistent            Soft state (may be outdated)
  Isolated              Eventually consistent
  Durable

Fallacies of Distributed Computing (always assume these are FALSE):
  1. Network is reliable          → Design for network failures
  2. Latency is zero              → Add timeouts everywhere
  3. Bandwidth is infinite        → Optimize payload sizes
  4. Network is secure            → TLS + auth everywhere
  5. Topology doesn't change      → Use service discovery
  6. There is one administrator   → Multiple teams, infra as code
  7. Transport cost is zero       → Connection pooling, batching
  8. Network is homogeneous       → Handle different protocols
```

---

## PART 2: COMMUNICATION PATTERNS

### 2.1 Synchronous vs Asynchronous

```
SYNCHRONOUS (HTTP, gRPC):
  Client sends request → WAITS → Server responds
  
  ✓ Use for:
    → Client ↔ Backend communication (HTTP REST/GraphQL)
    → Need immediate response (user login, payment result)
    → Simple service-to-service queries
  
  ✗ Problems:
    → Temporal coupling: if Service B is down, Service A fails
    → Creates distributed monolith (chain of failures)
    → Slow if many downstream calls needed

ASYNCHRONOUS (Kafka, RabbitMQ):
  Producer sends message → doesn't wait → Consumer processes later
  
  ✓ Use for:
    → Microservice-to-microservice communication (PREFERRED)
    → Long processing (image resize, email, PDF)
    → Fan-out (1 event → N consumers)
    → Rate smoothing (handle traffic spikes)
  
  ✓ Benefits:
    → No temporal coupling (if consumer is down, message waits in queue)
    → Each service is truly autonomous
    → Scales independently

GOLDEN RULE:
  Sync:  Client ↔ API (user-facing)
  Async: Service ↔ Service (internal)
```

### 2.2 Data Serialization

```
Format comparison:

Format     Type        Pros                    Cons
──────────────────────────────────────────────────────────────────
JSON       Text        Human-readable, simple   Verbose, no schema
Protocol   Binary      2x smaller, fast,        Requires codegen
Buffers               schema enforced           Less human-readable
Apache     Binary      Schema evolution,        More complex setup
Avro                  compact, Kafka-native
Thrift     Binary      Multi-language RPC        Facebook legacy

Recommendations:
  Internal services (gRPC): Protocol Buffers
  Kafka events:             Apache Avro (with Schema Registry)
  REST JSON APIs:           JSON (with OpenAPI schema)
  Cross-language:           Protocol Buffers

Schema Evolution (critical for Kafka/Events):
  ALWAYS make new fields OPTIONAL with DEFAULT values
  NEVER remove or rename existing required fields
  Add new events (don't modify old ones) — Open/Closed Principle!
```

---

## PART 3: SCALABILITY PATTERNS

### 3.1 Database Scalability Hierarchy

```
Scale order (do in sequence, not all at once):

1. INDEXING (free performance)
   → B-Tree for most queries, GIN for full-text, BRIN for time-series
   → Partial index: ON orders(user_id) WHERE status = 'PENDING'
   → Covering index: include all SELECT columns, no table access
   → Remove unused indexes (they slow down writes!)

2. CONNECTION POOLING (free performance)
   → PostgreSQL: PgBouncer (transaction mode) vor der App
   → MySQL: ProxySQL or HikariCP (Spring default)
   → Never open 1 connection per request!

3. READ REPLICAS (scale reads)
   → Master: all writes
   → Replicas: all reads (@Transactional(readOnly=true))
   → Monitor replication lag → alert if > 5s

4. CACHING (reduce DB load)
   → L1: Caffeine (in-process, milliseconds)
   → L2: Redis (distributed, milliseconds)
   → CDN: Static content (seconds to hours)

5. PARTITIONING / SHARDING (scale writes)
   → Vertical: split tables by domain (users/orders/payments DB)
   → Horizontal: split by key (user_id % N)
   → Range: split by date (2024Q1, 2024Q2)
   → Consistent Hashing: minimize redistribution when nodes added

6. FEDERATION (functional split)
   → Separate DB per bounded context (User DB, Order DB, Payment DB)
   → Removes cross-service JOIN dependency

   ⚠️ WARNING: Don't jump to step 5-6 prematurely. 
   Indexing + Caching usually handles 10M+ users for most apps.
```

### 3.2 Denormalization & Materialized Views

```
DENORMALIZATION:
  Problem: JOINs are slow at scale; hard to shard when tables are related
  Solution: Store redundant data to avoid JOINs

  Example: Instead of JOIN users + orders on every request:
  → Store user_name, user_email directly in orders table
  → Trade: faster reads, harder to keep in sync (eventual consistency)

  When to use:
  ✓ Read-heavy workloads (>90% reads)
  ✓ Data needed frequently but rarely changes (user name)
  ✓ When sharding is needed (JOINs across shards = impossible)
  ✗ When data changes frequently (double-update complexity)

MATERIALIZED VIEWS:
  Pre-computed query result stored as a table
  
  CREATE MATERIALIZED VIEW daily_revenue AS
  SELECT DATE(created_at), SUM(total) FROM orders
  WHERE status = 'COMPLETED'
  GROUP BY DATE(created_at);

  -- Query uses pre-computed result (instant)
  SELECT * FROM daily_revenue WHERE date = '2024-04-01';

  -- Must refresh periodically:
  REFRESH MATERIALIZED VIEW CONCURRENTLY daily_revenue;  -- no lock!

  Use for: Analytics dashboards, daily reports, aggregation queries
  Avoid for: Real-time data (stale by design)
```

### 3.3 Data Temperature (Hot/Warm/Cold)

```
HOT DATA:    Accessed very frequently (last 24h activity)
             → Store: Redis (RAM) or SSD database
             → Example: Active user sessions, trending posts

WARM DATA:   Accessed occasionally (last 30 days)
             → Store: Primary DB on SSD
             → Example: Recent orders, user profiles

COLD DATA:   Rarely accessed (>30 days old)
             → Store: HDD storage, S3, archive DB
             → Example: Old logs, archived orders, audit history

Implementation in SQL (Time-based partitioning):
  → Hot: current_month partition on fast SSD
  → Warm: last_3_months partition on standard SSD
  → Cold: older partitions moved to cheaper storage

  CREATE TABLE orders_2024_q1 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01')
    TABLESPACE hot_tablespace;

  CREATE TABLE orders_2023 PARTITION OF orders
    FOR VALUES FROM ('2023-01-01') TO ('2024-01-01')
    TABLESPACE cold_tablespace;
```

### 3.4 Identifiers (ID Strategy)

```
DON'T use sequential integers for distributed systems:
  Problem 1: Global uniqueness across shards is hard
  Problem 2: Reveals business volume ("order #1001" tells competitors)
  Problem 3: Security (enumerable IDs → BOLA attacks)

ID Options:
  UUID v4:   Random. Global unique. NO index locality (scattered B-tree)
             → String: "550e8400-e29b-41d4-a716-446655440000"
             → ❌ Bad for PostgreSQL primary key (index fragmentation)

  UUID v7:   Time-ordered UUID. Global unique. GOOD index locality!
             → Includes timestamp prefix → sequential within same millisecond
             → ✅ Best of both worlds for PostgreSQL (Java 21 has UUID.randomUUID() v4
             → Use library: com.github.f4b6a3:uuid-creator)

  Snowflake: 64-bit integer. Twitter's format.
             [timestamp(41bit)][machineId(10bit)][sequence(12bit)]
             → Sortable, compact, DB-friendly
             → Need to manage machine IDs (K8s: use pod ordinal)

  ULID:      Universally Unique Lexicographically Sortable Identifier
             → Compatible with UUID but time-sortable
             → Human-readable

RECOMMENDATION for Spring Boot:
  Single DB: UUID v7 (sortable, globally unique)
  Multi-service Kafka events: Snowflake ID or UUID v7
  User-facing URLs: UUID v4 (non-enumerable) → map internally to Long ID
```

### 3.5 Consistent Hashing

```
Problem: Standard hash (key % N) — adding/removing node reshuffles ALL keys
  Old: key % 3 nodes → [node0, node1, node2]
  New: key % 4 nodes → EVERYTHING remaps (cache invalidation storm!)

Consistent Hashing Solution:
  - Place nodes on a "hash ring" (0 to 2^32 positions)
  - Each key maps to nearest node clockwise on the ring
  - Add/remove node: only affects ~1/N keys (not all!)

  node1 → position 100
  node2 → position 300
  node3 → position 700

  key "user:123" hashes to position 250 → goes to node2
  Add node4 at position 200: only keys 100→200 move from node2 to node4

Virtual Nodes (vNodes):
  Problem: Uneven distribution with few physical nodes
  Solution: Each physical node gets N virtual positions on ring
  → More even distribution
  → Better load balancing when nodes have different capacity

Used in: Redis Cluster, Cassandra, CDN routing, distributed caches
```

---

## PART 4: COUPLING REDUCTION PATTERNS

### 4.1 Types of Coupling (avoid all of these)

```
COUPLING TYPE          PROBLEM                    SOLUTION
─────────────────────────────────────────────────────────────────────
Location Coupling      Service A hardcodes URL    Service Discovery (K8s DNS)
                       of Service B               Message Broker
                       
Temporal Coupling      Service A fails if B       Async messaging (Kafka)
                       is down                    Message queue (RabbitMQ)
                       
Data/Logic Coupling    Service A reads B's DB     Event Carried State Transfer
                       directly                   Selective Data Replication
                       
Schema Coupling        Shared DTOs across         Separate schema per service
                       services                   AsyncAPI contract
```

### 4.2 Selective Data Replication (Anti-Pattern: Shared DB)

```
❌ BAD: Service A queries Service B's database directly
  → If B is down → A is down (temporal coupling)
  → Schema change in B breaks A (schema coupling)
  → A and B can't scale independently

✅ GOOD: Service A keeps local copy of data it needs from B
  
  Pattern:
  1. Subscribe to events from Service B (e.g., ProductPriceUpdated)
  2. Store relevant data in Service A's own database
  3. Service A reads from its own local copy (no runtime dependency on B!)
  4. If B goes down → A still works with potentially stale but available data

  Example:
  Order Service needs product prices:
  → Subscribe to ProductPriceUpdated events from Product Service
  → Store prices in order_service.product_price_cache table
  → Use local cache when creating orders (no HTTP call to Product Service!)

  Trade-off: Eventual consistency (price may be seconds/minutes old)
  Acceptable for: Most business scenarios (stale price = business decision)
  Not acceptable for: Inventory checks (need strong consistency)
```

### 4.3 Event-Driven Architecture (EDA)

```
Core Principle: Services publish events when state changes.
                Other services react to events.
                No direct service-to-service calls.

Event Types:
  Domain Event:       Something that happened in the domain
                      OrderCreated, PaymentProcessed, UserRegistered
  Integration Event:  Cross-service notification (published to message broker)
  Command:            Request to do something (CreateOrder, ProcessPayment)

Event Schema (CloudEvents standard):
  {
    "id": "uuid-v7",
    "type": "com.myapp.order.created",    // reverse domain
    "source": "//order-service",
    "time": "2024-04-04T10:00:00Z",
    "datacontenttype": "application/json",
    "data": {
      "orderId": "uuid",
      "userId": "uuid",
      "total": 99.99
    }
  }

Spring Boot Event Publishing:
  // Internal event (ApplicationEventPublisher)
  @Transactional
  public OrderDTO createOrder(CreateOrderRequest request) {
      Order order = orderRepository.save(new Order(request));
      // Published AFTER transaction commits (TransactionalEventListener)
      eventPublisher.publishEvent(new OrderCreatedEvent(order));
      return mapper.toDto(order);
  }

  // External event (Kafka)
  kafkaTemplate.send("orders.order.created", order.getId(), event);

  // Consumer
  @TransactionalEventListener(phase = AFTER_COMMIT)  // fires after TX commits!
  public void handleOrderCreated(OrderCreatedEvent event) {
      kafkaTemplate.send("orders.order.created", event.getOrderId(), event);
  }
```

---

## PART 5: DISTRIBUTED TRANSACTIONS & CONSISTENCY

### 5.1 Why 2PC Fails at Scale

```
Two-Phase Commit (2PC):
  Phase 1 (Prepare): Coordinator asks all participants "Can you commit?"
  Phase 2 (Commit):  If all say YES → Coordinator sends COMMIT to all

  Problems:
  ✗ BLOCKING: If coordinator crashes after prepare → participants stuck forever
  ✗ SLOW: Synchronous coordination across all nodes → high latency
  ✗ COUPLING: All services must support same transaction protocol
  ✗ SINGLE POINT OF FAILURE: Coordinator is critical path

  When to use 2PC:
  ✓ Single database with XA transactions (rare)
  ✓ Critical financial operations within same DB cluster
  ✗ Never across independent microservices
```

### 5.2 Saga Pattern (Distributed Transactions)

```
Saga = Sequence of LOCAL transactions with COMPENSATING actions

Each step:
  1. Execute local transaction (commit immediately)
  2. Publish event / send command to next step
  3. IF FAILURE: trigger compensation (undo) for each completed step

Example: E-Commerce Order Saga
  Step 1: OrderService.createOrder()     → OrderCreated event
  Step 2: InventoryService.reserve()     → InventoryReserved event
  Step 3: PaymentService.charge()        → PaymentCharged event
  Step 4: ShippingService.schedule()     → [COMPLETE]

  If Step 3 fails:
  Compensate Step 2: InventoryService.release()
  Compensate Step 1: OrderService.cancelOrder()
  → Saga ROLLBACK (eventual, NOT atomic)

CHOREOGRAPHY vs ORCHESTRATION:

  Choreography (Event-driven, decentralized):
  ┌──────────┐   OrderCreated    ┌───────────┐
  │  Order   │───────────────────│ Inventory │
  │ Service  │                   │  Service  │
  └──────────┘                   └─────┬─────┘
                                        │ InventoryReserved
                                  ┌──── ▼
                                ┌─┴────────┐
                                │ Payment  │
                                │ Service  │
                                └──────────┘
  ✓ Loose coupling, high autonomy
  ✗ Hard to track overall flow, debug, monitor
  ✗ "Where is my order?" requires querying multiple services

  Orchestration (Centralized coordinator):
  ┌────────────────────────────────────────────┐
  │            Saga Orchestrator               │
  │  1→OrderSvc  2→InvSvc  3→PaySvc  4→ShipSvc│
  └────────────────────────────────────────────┘
  ✓ Explicit flow in one place, easy to monitor
  ✓ Easy to add steps, handle errors, retry
  ✗ Orchestrator becomes complex (use Workflow Engine)
  ✗ Slightly more coupling

  RECOMMENDATION:
  Simple flows (< 3 steps): Choreography
  Complex flows (>= 3 steps with compensation): Orchestration/Workflow Engine
  Mix: Choreography between domains, Orchestration within domain

Workflow Engines (for complex Sagas):
  Temporal.io    → Java/Go/Python, stateful workflows, automatic retries
  Camunda        → BPMN-based, visual workflow designer
  Netflix Conductor → REST-based workflow orchestration
```

### 5.3 Dual Write Problem & Outbox Pattern

```
DUAL WRITE PROBLEM:
  ❌ UNSAFE:
  await database.save(order);
  await kafka.publish(OrderCreatedEvent);   // ← What if this fails?!?

  Result: DB has order, Kafka has NO event → downstream services never know!
  OR: DB fails → order not saved, but event published → phantom order!

  ✅ SOLUTION: OUTBOX PATTERN

  How it works:
  1. In SAME TRANSACTION: save order + save event to outbox table
     BEGIN TRANSACTION;
       INSERT INTO orders VALUES (...);
       INSERT INTO outbox (event_type, payload, status)
                   VALUES ('ORDER_CREATED', '{"orderId": ...}', 'PENDING');
     COMMIT;
     → Either both succeed or both fail (atomic!)

  2. Separate Message Relay process reads outbox table:
     - Polls every N seconds: SELECT * FROM outbox WHERE status = 'PENDING'
     - Publishes event to Kafka
     - Updates status to 'SENT'

  3. Optional: CDC with Debezium (more elegant):
     - Watch outbox table's WAL (Write-Ahead Log)
     - Auto-publish changes to Kafka without polling

  Spring Boot implementation:
  
  @Entity
  @Table(name = "outbox")
  public class OutboxEvent {
      @Id UUID id;
      String aggregateId;
      String eventType;        // "ORDER_CREATED"
      String payload;          // JSON payload
      OutboxStatus status;     // PENDING, PUBLISHED, FAILED
      LocalDateTime createdAt;
      LocalDateTime publishedAt;
  }

  @Service
  @RequiredArgsConstructor
  public class OrderService {
      private final OrderRepository orderRepo;
      private final OutboxRepository outboxRepo;

      @Transactional  // SINGLE transaction!
      public Order createOrder(CreateOrderRequest req) {
          Order order = orderRepo.save(new Order(req));
          
          // Save event in SAME transaction
          outboxRepo.save(OutboxEvent.builder()
              .id(UUID.randomUUID())
              .aggregateId(order.getId().toString())
              .eventType("ORDER_CREATED")
              .payload(toJson(new OrderCreatedEvent(order)))
              .status(OutboxStatus.PENDING)
              .build());
          
          return order;
      }
  }

  // Message Relay (separate component):
  @Scheduled(fixedDelay = 5000)  // Every 5 seconds
  @Transactional
  public void relayMessages() {
      List<OutboxEvent> pending = outboxRepo.findByStatus(PENDING);
      for (OutboxEvent event : pending) {
          kafkaTemplate.send(event.getEventType(), event.getAggregateId(), event.getPayload());
          event.setStatus(PUBLISHED);
          outboxRepo.save(event);
      }
  }
```

### 5.4 Idempotent Consumer

```
WHY NEEDED:
  Message brokers guarantee AT-LEAST-ONCE delivery
  → Same message CAN arrive multiple times (retry, rebalance, network issue)
  → Non-idempotent consumer = double-charge, double-email, duplicate records!

IDEMPOTENCY KEY PATTERN:

  // Store processed message IDs in DB with unique constraint
  @Entity
  @Table(uniqueConstraints = @UniqueConstraint(columnNames = "event_id"))
  public class ProcessedEvent {
      @Id Long id;
      @Column(unique = true) String eventId;  // Kafka offset key or event UUID
      LocalDateTime processedAt;
  }

  @KafkaListener(topics = "payments.payment.charged")
  @Transactional
  public void handlePaymentCharged(PaymentEvent event, Acknowledgment ack) {
      // Try to insert processed event marker
      if (processedEventRepo.existsByEventId(event.getEventId())) {
          log.info("Duplicate event {}, skipping", event.getEventId());
          ack.acknowledge();
          return;
      }
      
      // Process in SAME transaction as marker insertion
      try {
          processedEventRepo.save(new ProcessedEvent(event.getEventId()));
          orderService.markAsPaid(event.getOrderId());
          ack.acknowledge();
      } catch (DataIntegrityViolationException e) {
          // Race condition: another instance processed it simultaneously
          ack.acknowledge();  // Safe to acknowledge
      }
  }

Client-Side Idempotency (end-to-end):
  1. Client generates idempotency key (UUID) before sending request
  2. Sends key in header: Idempotency-Key: uuid-v4
  3. Server stores key + result after first processing
  4. Duplicate request: returns stored result (no reprocessing)
  
  Response header: Idempotency-Key: uuid (echo back)
  HttpStatus: 200 (same as first response, NOT 409)
```

### 5.5 Change Data Capture (CDC)

```
WHAT IS CDC:
  Track database changes in real-time using the database's WAL/transaction log
  → Every INSERT/UPDATE/DELETE is captured as an event stream

HOW IT WORKS (Debezium + Kafka):
  Database WAL → Debezium Connector → Kafka Topic → Consumers

  PostgreSQL WAL → debezium-postgres-connector → kafka topic "pgserver.public.orders"
  MySQL binlog  → debezium-mysql-connector   → kafka topic "mysql.mydb.users"

USE CASES:
  ✓ Outbox Pattern implementation (watch outbox table, auto-publish)
  ✓ Search index sync (DB → Elasticsearch)
  ✓ Cache invalidation (DB change → Redis delete/update)
  ✓ Analytics pipeline (DB → Data Warehouse)
  ✓ Audit log (capture every change)
  ✓ Microservice data replication (legit way to sync data across services)

Kafka topic message format (Debezium):
  {
    "before": { "id": 1, "status": "PENDING" },  // null for INSERT
    "after":  { "id": 1, "status": "PAID" },       // null for DELETE
    "op": "u",   // u=update, c=create, d=delete, r=read(snapshot)
    "ts_ms": 1234567890000
  }

Spring Boot consumer of CDC events:
@KafkaListener(topics = "dbserver.public.orders")
public void handleOrderChange(DebeziumEvent<Order> event) {
    switch (event.getOperation()) {
        case "c" -> searchIndexService.index(event.getAfter());
        case "u" -> searchIndexService.update(event.getAfter());
        case "d" -> searchIndexService.delete(event.getBefore().getId());
    }
}
```

---

## PART 6: RESILIENCE PATTERNS

### 6.1 Circuit Breaker

```
PROBLEM: Service A calls Service B → B is slow/down → A is stuck waiting
         → A's thread pool fills up → A goes down → CASCADE FAILURE!

CIRCUIT BREAKER states:
  CLOSED ──────(failures > threshold)──────→ OPEN
    ↑                                          │
    └──────(test request success)────── HALF-OPEN ←── (after timeout)

  CLOSED:    Normal operation. Count failures.
  OPEN:      Stop sending requests. Return fallback immediately.
             (Give downstream time to recover)
  HALF-OPEN: Allow 1 test request. If success → CLOSED. If fail → OPEN.

Spring Boot with Resilience4j:
@Bean
public CircuitBreaker orderServiceCircuitBreaker() {
    return CircuitBreaker.of("orderService",
        CircuitBreakerConfig.custom()
            .failureRateThreshold(50)          // OPEN when 50% fail
            .waitDurationInOpenState(Duration.ofSeconds(30))  // Wait 30s
            .permittedNumberOfCallsInHalfOpenState(5)  // Test 5 calls
            .slidingWindowSize(10)              // Count last 10 calls
            .build());
}

@Service
public class OrderClient {
    @CircuitBreaker(name = "orderService", fallbackMethod = "fallbackGetOrder")
    public OrderDTO getOrder(Long orderId) {
        return orderServiceClient.getOrder(orderId);
    }
    
    public OrderDTO fallbackGetOrder(Long orderId, Exception e) {
        log.warn("Order service unavailable, using fallback for {}", orderId);
        return OrderDTO.builder()
            .id(orderId)
            .status(OrderStatus.UNKNOWN)
            .message("Service temporarily unavailable, try again later")
            .build();
    }
}

Monitoring Circuit Breaker state (Actuator + Micrometer):
  /actuator/health → shows circuit breaker state
  resilience4j.circuitbreaker.calls.total → Prometheus metric
```

### 6.2 Retry with Exponential Backoff + Jitter

```
PROBLEM: Retry without backoff = RETRY STORM
  If N clients all retry at same time → overwhelm recovering service

EXPONENTIAL BACKOFF:
  Attempt 1: wait 1s
  Attempt 2: wait 2s
  Attempt 3: wait 4s
  Attempt 4: wait 8s
  Max: wait 30s (cap it!)

JITTER (randomization):
  Without jitter: all clients retry at same intervals → spikes
  With jitter: retry delay = random(0, min(cap, base * 2^attempt))
  → Distributed retries across time window

Spring Boot:
@Retry(name = "inventoryService", fallbackMethod = "fallbackReserve")
public void reserveInventory(ReservationRequest request) {
    inventoryClient.reserve(request);
}

// application.yml:
resilience4j:
  retry:
    instances:
      inventoryService:
        max-attempts: 3
        wait-duration: 1s
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        retry-exceptions:
          - java.io.IOException
          - org.springframework.web.client.ResourceAccessException
        ignore-exceptions:
          - com.myapp.exception.BusinessException   # Don't retry business errors!

Only retry on:
  ✓ Network timeouts (IOException)
  ✓ 503 Service Unavailable
  ✓ 429 Too Many Requests (with Retry-After header)
  ✗ 400 Bad Request (your bug, retry won't help)
  ✗ 404 Not Found (resource doesn't exist)
  ✗ Business exceptions (insufficient funds)
```

### 6.3 Bulkhead Pattern

```
PROBLEM: Shared thread pool → one slow dependency exhausts all threads → total failure

BULKHEAD: Isolate resources per dependency
  Thread pool for Service A:  10 threads
  Thread pool for Service B:  10 threads
  Thread pool for Service C:  10 threads
  
  If Service C hangs → its 10 threads fill up → A and B still work!

@Bulkhead(name = "paymentService", type = Bulkhead.Type.THREADPOOL)
public CompletableFuture<PaymentResult> processPayment(PaymentRequest request) {
    return paymentClient.process(request);
}

// application.yml:
resilience4j:
  thread-pool-bulkhead:
    instances:
      paymentService:
        max-thread-pool-size: 10      # Max threads for payment calls
        core-thread-pool-size: 5
        queue-capacity: 25            # Queue before rejecting
        
  bulkhead:       # Semaphore bulkhead (for reactive)
    instances:
      paymentService:
        max-concurrent-calls: 20

Use Thread Pool Bulkhead for: Blocking/synchronous calls to slow services
Use Semaphore Bulkhead for:   Fast services, reactive code
```

### 6.4 Rate Limiter & Timeout

```
RATE LIMITER (protect your service from overload):
@RateLimiter(name = "apiGateway")
public ResponseEntity<OrderDTO> createOrder(@RequestBody CreateOrderRequest request) { ... }

resilience4j:
  rate-limiter:
    instances:
      apiGateway:
        limit-for-period: 100         # Allow 100 calls
        limit-refresh-period: 1s      # Per 1 second
        timeout-duration: 500ms       # Wait up to 500ms for permit

TIMEOUT (don't wait forever):
@TimeLimiter(name = "slowService")
public CompletableFuture<Result> callSlowService() {
    return CompletableFuture.supplyAsync(() -> slowClient.call());
}

resilience4j:
  time-limiter:
    instances:
      slowService:
        timeout-duration: 5s          # Fail after 5s

RESILIENCE4J RECOMMENDED ORDER (wrap in this order):
  Retry(CircuitBreaker(RateLimiter(TimeLimiter(Bulkhead(function)))))
  
  Rationale: Retry outermost → retries after CB is closed
             CircuitBreaker protects downstream
             RateLimiter before bulkhead → rejected early
             TimeLimiter → cancel hanging calls before bulkhead times out
```

---

## PART 7: EVENT SOURCING & CQRS

### 7.1 Event Sourcing

```
TRADITIONAL (State Store):
  DB stores CURRENT state: { orderId: 1, status: "PAID", total: 99.99 }
  Problem: How did we get here? Who changed it? When? → NO AUDIT TRAIL

EVENT SOURCING (Event Store):
  DB stores HISTORY of events:
  1. OrderCreated   { orderId: 1, total: 99.99 }
  2. PaymentPending { orderId: 1, amount: 99.99 }
  3. PaymentCharged { orderId: 1, transactionId: "xyz" }
  4. OrderShipped   { orderId: 1, trackingId: "ABC-123" }

  Current state = replay all events (left-fold)
  State = events.reduce((state, event) → applyEvent(state, event))

Benefits:
  ✓ Complete audit trail (what happened, when, by whom)
  ✓ Time travel queries (state at any point in time)
  ✓ Rebuild read models from scratch (replay events)
  ✓ Debugging is trivial (replay the exact sequence)
  ✓ Natural fit for Event-Driven Architecture

Drawbacks:
  ✗ Higher complexity (unfamiliar concept)
  ✗ Eventual consistency for read models
  ✗ Event schema evolution is tricky
  ✗ Replaying many events can be slow (use snapshots!)

When to use:
  ✓ Financial systems (audit is mandatory)
  ✓ Reservations/bookings (complex state transitions)
  ✓ Document collaboration (Google Docs-style)
  ✗ Simple CRUD (overkill)
  ✗ Rapidly changing data without clear events

Snapshots (performance optimization):
  Don't replay 1M events every time!
  → Store occasional snapshot of state (every 100 events)
  → Replay = last snapshot + events since snapshot
```

### 7.2 CQRS (Command Query Responsibility Segregation)

```
PROBLEM: Single model optimized for writes ≠ optimized for reads
  → Complex aggregation queries slow down write performance
  → Write model's normalized structure makes reads complex

CQRS: Separate Command Model and Query Model

  Commands (Write Side):           Queries (Read Side):
  ┌──────────────────┐             ┌──────────────────────┐
  │ Create/Update/   │             │ Optimized read model  │
  │ Delete           │   events ──→│ (denormalized,        │
  │ Normalized DB    │             │  pre-aggregated)      │
  │ ACID guarantees  │             │ Redis / Elasticsearch │
  └──────────────────┘             └──────────────────────┘

Simple CQRS (without Event Sourcing):
  Write DB: PostgreSQL (ACID, normalized)
  Read DB:  PostgreSQL Read Replica (or Redis for hot data)
  How: @Transactional writes to primary, @Transactional(readOnly=true) to replica

Full CQRS + Event Sourcing:
  Write: Command → Domain Logic → Events stored → Published
  Read:  Subscribe to Events → Update read model (Projection)
  
  // Write side (Command Handler)
  public void handle(CreateOrderCommand cmd) {
      Order order = Order.create(cmd);     // Business logic, generates events
      eventStore.save(order.getEvents());   // Save events
      eventPublisher.publish(order.getEvents()); // Notify read side
  }

  // Read side (Projection/Event Handler)
  @EventHandler
  public void on(OrderCreatedEvent event) {
      orderSummaryRepo.save(new OrderSummaryView(
          event.getOrderId(),
          event.getUserId(),
          event.getTotal(),
          "CREATED"
      ));
  }

  // Query (uses read DB directly)
  public Page<OrderSummaryView> findByUser(Long userId, Pageable pageable) {
      return orderSummaryRepo.findByUserId(userId, pageable);
  }

Projections:
  Read-side view built from event stream
  Can have MULTIPLE projections of same data:
  → OrdersByUser (for user's order history page)
  → OrdersByStatus (for ops dashboard)
  → DailyRevenue (for analytics)
  Each optimized for its specific query pattern!
```

---

## PART 8: OBSERVABILITY IN DISTRIBUTED SYSTEMS

### 8.1 Distributed Tracing

```
PROBLEM: Request in microservices touches 5 services. Where is the bug?
  User → API Gateway → Order Service → Inventory Service → Payment Service

SOLUTION: Distributed Tracing
  Every request gets a Trace ID propagated through ALL services
  Each service creates a Span (unit of work within the trace)
  
  TraceId: abc123 (same across all services)
  ├── Span: api-gateway      [0ms → 150ms]
  ├── Span: order-service    [5ms → 120ms]
  │   ├── Span: postgres-query [10ms → 30ms]
  │   └── Span: kafka-publish  [80ms → 95ms]
  └── Span: inventory-service [25ms → 100ms]

Spring Boot + OpenTelemetry:
  # pom.xml
  <dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
  </dependency>
  <dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-zipkin</artifactId>
  </dependency>

  # application.yml
  management:
    tracing:
      sampling:
        probability: 1.0    # 100% in dev, 0.1 (10%) in prod
  spring:
    zipkin:
      base-url: http://zipkin:9411

  # Trace ID automatically propagated via HTTP headers:
  # traceparent: 00-abc123-span456-01  (W3C standard)
  # x-b3-traceid (B3 format, older)

  // Context propagation in Kafka:
  // Use spring-kafka's KafkaTracinghook (auto-propagated with Spring Boot 3+)

Popular backends:
  Zipkin     → Open source, simple, self-hosted
  Jaeger     → Open source, more features (Uber)
  Tempo      → Grafana ecosystem
  DataDog    → Commercial, SaaS

The Three Pillars of Observability:
  Logs    → What happened (structured JSON, correlation IDs)
  Metrics → How much/how fast (Prometheus/Micrometer)
  Traces  → Where it happened (OpenTelemetry/Zipkin)
```

### 8.2 Chaos Engineering

```
Principle: "Chaos in prod intentionally to find weaknesses BEFORE they cause incidents"

Steps:
  1. Define Steady State (normal system behavior, metrics baseline)
  2. Hypothesize (predict how system will behave under chaos)
  3. Introduce chaos (kill a service, add latency, etc.)
  4. Observe (did system maintain steady state? did circuit breakers fire?)
  5. Fix weaknesses found

Types of chaos:
  Service termination      → Kill random pods (K8s: kubectl delete pod)
  Latency injection        → Add 500ms to all requests to a service
  CPU pressure             → Stress test specific pods
  Network partition        → Block traffic between services
  Disk failure             → Fill up disk
  DB connection exhaustion → Max out connection pool

Tools:
  Chaos Monkey  → Netflix's pod killer
  Chaos Mesh    → K8s native, visual UI
  Gremlin       → Commercial, comprehensive

Start small:
  1. Run chaos in dev/staging first
  2. Start with non-critical services
  3. Always have a kill switch (stop chaos immediately)
  4. Run during business hours (when team is available to respond)

Chaos findings → fix → re-chaos → repeat until resilient
```

---

## PART 9: PATTERN SELECTION GUIDE

### When to Use Which Pattern?

```
PROBLEM                                 SOLUTION
──────────────────────────────────────────────────────────────────────────────────
Data sync across services               Outbox Pattern + CDC (Debezium)
Downstream service is flaky             Circuit Breaker (Resilience4j)
Retry without overloading               Exponential Backoff + Jitter
Thread pool exhaustion cascade          Bulkhead (separate pools per dependency)
Duplicate message processing            Idempotent Consumer (eventId unique key)
Distributed transaction                 Saga (Choreography or Orchestration)
Multiple writes to different DBs        Outbox Pattern only write to 1 DB!
Event replay / full audit trail         Event Sourcing
Read-write performance mismatch         CQRS (separate read/write models)
Service locating another service        Service Discovery / K8s DNS
Service A knows URL of Service B        Break with Message Broker
1 event → N consumers                   Kafka Topics (multiple consumer groups)
Strong consistency required             2PC (only within same DB) or avoid microservices
Eventual consistency acceptable         Saga + Idempotent Consumer
Find where bug is in 5 services         Distributed Tracing (OpenTelemetry)
Find system resilience weaknesses       Chaos Engineering
Large table slow queries                Partitioning + Indexing + Denormalization
Multiple DBs need same data             CDC (Debezium) + Kafka
Sequential IDs leaking info / sharding  UUID v7 or Snowflake IDs
Add/remove nodes with minimal rehashing Consistent Hashing

CONSISTENCY vs AVAILABILITY decision:
  Financial data (money, inventory)     → Strong Consistency (CP)
  Social data (likes, views, comments)  → Eventual Consistency (AP)
  Session/Auth tokens                   → Consistency (CP + Redis Cluster)
  Product catalog                       → Availability (AP + cache)
```

### Pattern Complexity vs Value Matrix

```
LOW COMPLEXITY, HIGH VALUE (always do):
  ✓ Idempotent Consumer       → Prevents duplicate processing
  ✓ Async Service Communication → Reduces coupling, improves resilience
  ✓ Retry with Backoff        → Handles transient failures
  ✓ Circuit Breaker           → Prevents cascade failures
  ✓ Distributed Tracing       → Essential for debugging

MEDIUM COMPLEXITY, HIGH VALUE (do when needed):
  ✓ Outbox Pattern            → Prevents dual-write problems
  ✓ Saga (Choreography)       → Simple distributed transactions
  ✓ CQRS (simple version)     → Read replica + different read model
  ✓ CDC with Debezium         → Real-time data sync across systems
  ✓ Consistent Hashing        → When sharding/caching at scale

HIGH COMPLEXITY, SPECIFIC VALUE (use carefully):
  ⚠ Event Sourcing            → Only when audit trail is critical
  ⚠ Saga (Orchestration)      → Complex workflows with many steps
  ⚠ Full CQRS + Event Sourcing → Complex domains needing temporal queries
  ⚠ CRDTs                     → Collaborative real-time apps
```
