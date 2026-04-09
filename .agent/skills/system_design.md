---
name: system_design
description: System Design knowledge synthesized from @anonystick - covering microservices, distributed systems, scalability patterns, API design
---

# System Design Skills

## Nguồn: @anonystick YouTube + Blog

---

## 1. SYSTEM DESIGN FUNDAMENTALS

### Master System Design Series (từ anonystick)

#### Key Topics:
- **SPOF (Single Point of Failure)** - "Gót chân Achilles" của kiến trúc
- **Rate Limiting** - Chiến lược giới hạn request
- **CAP Theorem** - Consistency, Availability, Partition tolerance
- **High Concurrency** - QPS = 1,000,000 req/second
- **Load Balancing** - Nginx Round Robin / Weighted strategies

### SPOF - Single Point of Failure (Master System Design #6)
```
Problem: Một điểm lỗi → cả hệ thống sập

Solutions:
1. Redundancy (Replication)
   - Database: Master-Slave / Master-Master
   - Service: Multiple instances behind Load Balancer
   - Cache: Redis Sentinel / Redis Cluster

2. Failover Mechanisms
   - Active-Passive: backup takes over on failure
   - Active-Active: all nodes handle traffic

3. Health Checks + Circuit Breakers
   - Resilience4j for Java
   - Hystrix (legacy)

4. Chaos Engineering
   - Test failure scenarios proactively
```

### Rate Limiting Strategies (từ anonystick)
```java
// 1. Token Bucket (most common)
// 2. Sliding Window Counter
// 3. Leaky Bucket
// 4. Fixed Window Counter

// Redis-based rate limiting
public boolean isAllowed(String userId, int limit, int windowSeconds) {
    String key = "rate_limit:" + userId;
    Long count = redisTemplate.opsForValue().increment(key);
    if (count == 1) {
        redisTemplate.expire(key, windowSeconds, TimeUnit.SECONDS);
    }
    return count <= limit;
}

// Lua script for atomic rate limiting
String luaScript = """
    local key = KEYS[1]
    local limit = tonumber(ARGV[1])
    local window = tonumber(ARGV[2])
    local count = redis.call('INCR', key)
    if count == 1 then
        redis.call('EXPIRE', key, window)
    end
    return count <= limit
    """;
```

---

## 2. MICROSERVICES ARCHITECTURE

### Ecommerce Microservices (48 videos series từ anonystick)

#### Service Decomposition:
```
Ecommerce System:
├── API Gateway (Spring Cloud Gateway / Nginx)
│   ├── Authentication (JWT validation)
│   ├── Rate Limiting
│   ├── Load Balancing
│   └── Request Routing
├── User Service
│   ├── Registration/Login
│   ├── Profile Management
│   └── OAuth2 Integration
├── Product Service
│   ├── Catalog Management
│   ├── Search (Elasticsearch)
│   └── Inventory tracking
├── Order Service
│   ├── Order Creation
│   ├── Flash Sale handling
│   └── Distributed Transactions
├── Payment Service
│   ├── Payment Processing
│   └── Saga Pattern
├── Notification Service
│   └── Email/SMS/Push via Kafka
└── Cart Service (Redis)
```

### API Gateway - 7 Key Functions (từ anonystick blog)
```
1. Authentication & Authorization
   - JWT validation at gateway level
   - OneToken strategy for microservices
   
2. Rate Limiting
   - Per user / per IP / per route
   
3. Load Balancing
   - Round Robin, Weighted, Least Connection
   
4. SSL Termination
   - Handle TLS at gateway, services use HTTP internally
   
5. Request/Response Transformation
   - Protocol translation (REST → gRPC)
   
6. Logging & Monitoring
   - Centralized request logging
   
7. Circuit Breaking
   - Prevent cascade failures
```

### Monolith → Microservices Migration (từ anonystick)
```
Phase 1: Identify Bounded Contexts
  - Map domain model
  - Find natural seams in the code

Phase 2: Strangler Fig Pattern
  - New features as microservices
  - Gradually extract old monolith features

Phase 3: Database Decomposition
  - Separate DB per service
  - Shared DB → Anti-pattern, avoid

Phase 4: Event-driven Communication
  - Replace direct DB calls with events
  - Kafka/RabbitMQ for async communication
```

---

## 3. DISTRIBUTED SYSTEMS

### Distributed Transactions - Saga Pattern (từ anonystick)
```
Problem: Spanning transactions across services

Choreography Saga (Event-based):
OrderService → publishes OrderCreated
  → InventoryService listens → reserves stock → publishes StockReserved
  → PaymentService listens → charges → publishes PaymentCompleted
  → OrderService updates status

Orchestration Saga:
SagaOrchestrator:
  step1: call InventoryService.reserve()
  step2: call PaymentService.charge()
  step3: call ShippingService.arrange()
  
  compensation on failure:
  compensate3: ShippingService.cancel()
  compensate2: PaymentService.refund()
  compensate1: InventoryService.release()
```

### Flash Sale System (từ anonystick DDD project vetautet.com)
```
Problem: BOT tấn công Flash Sale - giả làm user thật

Solution Architecture:
1. Pre-validation (Bot Detection)
   - CAPTCHA / Behavioral analysis
   - IP rate limiting (Redis)
   - Device fingerprinting

2. Queue-based Order Processing
   - Accept request → Queue → Process sequentially
   - Prevents overselling

3. Inventory Pre-check (Redis)
   - Stock count in Redis (atomic DECR)
   - Only query DB when Redis = 0
   
4. 3 Inventory Deduction Scenarios:
   Scenario A: Deduct immediately, rollback on payment failure
   Scenario B: Reserve stock, confirm after payment
   Scenario C: Deduct only after payment confirmed

5. Lua Script for Atomic Stock Check:
```
```lua
local stock = redis.call('GET', KEYS[1])
if tonumber(stock) <= 0 then
    return -1  -- out of stock
end
redis.call('DECR', KEYS[1])
return 1  -- success
```

### High Concurrency Design (từ anonystick)
```
QPS = 1,000,000 req/second requirements:

1. Horizontal Scaling
   - Multiple service instances
   - Stateless design
   - External session storage (Redis)

2. Async Processing
   - Message queues for heavy tasks
   - Event-driven architecture
   
3. Caching Strategy
   - L1: Local cache (Caffeine/Guava)
   - L2: Distributed cache (Redis)
   - L3: CDN for static assets
   
4. Database Optimization
   - Read replicas for scale
   - Sharding for writes
   - Connection pooling

5. Service Mesh
   - Istio for traffic management
   - Circuit breakers
   - Retry policies
```

---

## 4. REALTIME SYSTEMS (Chat Application)

### Chat System Architecture (từ anonystick blog series)

#### Online Status Tracking:
```
Problem: User X login → Y, Z biết X đang Online?

Solution:
1. WebSocket connection established
2. Store in Redis: SET user:online:{userId} 1 EX 300
3. Heartbeat every 60s to refresh TTL
4. Publish event: "user.online" → Kafka
5. Friend service subscribes → WebSocket push to friends
```

#### Group Chat (10,000 members):
```
Problem: 1 message → 8,000 online members = 8,000 DB writes

Solutions:
Option A: Fan-out on Write (Push)
  - Write to each member's inbox
  - Good for small groups
  - Bad for 10K members

Option B: Fan-out on Read (Pull)  ← Better
  - Store message once in group_messages table
  - Each user fetches on demand
  - Use last_read_message_id per user

Option C: Hybrid
  - Small groups: Fan-out on Write
  - Large groups (>1K): Fan-out on Read
```

### Message Encryption Pattern:
```
Problem: Hacker bắt được Payload vẫn không đọc được

Symmetric: AES-256-GCM (fast, same key both sides)
  - Key exchange via RSA or Diffie-Hellman

End-to-End: Signal Protocol (WhatsApp style)
  - Double Ratchet Algorithm
  - Perfect Forward Secrecy
  
For simple chat: AES + HMAC
  - Encrypt: AES-256-GCM
  - Authenticate: HMAC-SHA256
```

---

## 5. DESIGN PATTERNS (Senior Level)

### Creational
```java
// Singleton (thread-safe)
public class DatabasePool {
    private static volatile DatabasePool instance;
    
    private DatabasePool() {}
    
    public static DatabasePool getInstance() {
        if (instance == null) {
            synchronized (DatabasePool.class) {
                if (instance == null) {
                    instance = new DatabasePool();
                }
            }
        }
        return instance;
    }
}
```

### Structural
- **Facade**: API Gateway pattern
- **Decorator**: Middleware/Filter chains
- **Adapter**: Protocol adapters (REST→gRPC)

### Behavioral
- **Observer**: Event-driven with Kafka
- **Strategy**: Payment strategy (Stripe, PayPal, VNPay)
- **Chain of Responsibility**: Filter pipelines

### Architecture Patterns
- **CQRS**: Command Query Responsibility Segregation
- **Event Sourcing**: Audit log, time travel
- **Outbox Pattern**: Reliable event publishing

---

## 6. BLOOM FILTERS (Big Data)

```
Use case: Vì sao Bloom Filters phổ biến trong Big Data?

Problem: Check if element exists in set of billions
Traditional: HashMap → 100GB memory
Bloom Filter → 1GB memory, 1% false positive rate

Applications:
- Prevent cache penetration (check before DB query)
- Deduplication in streaming
- Spell checkers
- Safe browsing (Chrome uses Bloom Filter)

Java Implementation (Guava):
BloomFilter<String> filter = BloomFilter.create(
    Funnels.stringFunnel(Charset.defaultCharset()),
    1_000_000,  // expected insertions
    0.01        // desired false positive probability
);
filter.put("user-id-123");
boolean mightExist = filter.mightContain("user-id-123");
```

---

## Senior Interview Topics Mastery Checklist

- [ ] System Design: Design Twitter/Instagram Feed
- [ ] System Design: Design a Chat System
- [ ] System Design: Design Rate Limiter
- [ ] System Design: Design URL Shortener
- [ ] Distributed Transaction: Saga Pattern implementation
- [ ] API Gateway: Design and implementation
- [ ] High Concurrency: Strategies for QPS 1M
- [ ] SPOF: How to eliminate in your system
- [ ] CAP Theorem: Choose 2, explain trade-offs
- [ ] Bloom Filter: When and how to use
