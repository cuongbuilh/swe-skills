---
name: bytebytego_system_design
description: |
  World-class System Design knowledge synthesized from ByteByteGo (by Alex Xu).
  Covers: Back-of-envelope estimation, Consistent Hashing, Database Sharding, 
  Caching strategies, API design patterns, real-world case studies (Netflix, Discord, 
  Uber, Twitter, WhatsApp). Essential for FAANG-level system design interviews.
---

# ByteByteGo System Design Skills

## Nguồn: https://bytebytego.com | https://blog.bytebytego.com
## Author: Alex Xu (System Design Interview book series)

---

## 1. SYSTEM DESIGN INTERVIEW FRAMEWORK

### Bước 1: Làm rõ yêu cầu (5 phút)
```
Functional Requirements (What it must do):
  - Who are the users?
  - What are the core features? (List top 3-5)
  - Read-heavy or write-heavy?

Non-Functional Requirements (How it must behave):
  - Scale: DAU? QPS?
  - Availability: 99.9%? 99.99% (four-nines)?
  - Latency: p99 < 100ms?
  - Consistency: Strong or Eventual?
  - Durability: Data loss tolerance?
```

### Bước 2: Back-of-Envelope Estimation (5 phút)

#### Số cần nhớ (ByteByteGo cheat sheet)
```
Time:         Seconds in a day ≈ 86,400 (round to 100,000)
              1 year = ~31.5 million seconds

Data units:   1 KB = 10^3 bytes
              1 MB = 10^6 bytes
              1 GB = 10^9 bytes
              1 TB = 10^12 bytes
              1 PB = 10^15 bytes

Latency:      L1 cache:     1 ns
              L2 cache:     4 ns
              RAM:          100 ns
              SSD:          100 μs
              HDD:          10 ms
              Network:      150 ms (cross-continent)

Throughput:   1 Gbps NIC → ~125 MB/s
              SSD:          500 MB/s (read)
```

#### QPS Calculation Formula
```
Total requests/day = DAU × requests_per_user
Average QPS = Total requests / 86,400
Peak QPS = Average QPS × 2~3 (peak multiplier)

Example (Twitter):
  DAU = 150M (= 300M MAU × 50%)
  Each user: 2 tweets/day, 10 reads/day
  
  Write QPS = 150M × 2 / 86,400 ≈ 3,500 QPS
  Read QPS  = 150M × 10 / 86,400 ≈ 17,500 QPS
  Peak Read = 17,500 × 2.5 ≈ 44,000 QPS
```

#### Storage Calculation Formula
```
Storage/day = records_per_day × avg_record_size
Total = storage/day × retention_days × replication_factor

Example (Twitter media):
  Posts with media = 300M × 10% = 30M posts/day
  Avg media size = 1 MB
  Storage/day = 30M × 1 MB = 30 TB/day
  5-year storage = 30 TB × 365 × 5 ≈ 55 PB
```

### Bước 3: High-Level Design (10 phút)
```
Standard components to draw:
  Client → DNS → CDN (for static assets)
        ↓
  Load Balancer (Multiple AZs)
        ↓
  API Gateway (Auth, Rate Limit, Routing)
        ↓
  ┌──────────────────────────────────┐
  │         Microservices            │
  │  Service A | Service B | ...     │
  └──────────────────────────────────┘
        ↓               ↓
  Message Queue     Cache (Redis)
  (Kafka)               ↓
        ↓           Database (Primary)
  Workers               ↓ Replication
                    Database (Replica)
                        ↓
                  Object Storage (S3)
```

### Bước 4: Deep Dive (15-20 phút)
Focus on 2-3 hardest parts. Common deep dives:
- Database schema design + sharding strategy
- Caching strategy (what to cache, eviction policy)
- Message queue design (ordering, exactly-once)
- API design (pagination, rate limiting)

---

## 2. CONSISTENT HASHING

### Problem with Naive Hashing
```
serverIndex = hash(key) % N

Problem: If N changes (server added/removed), 
almost ALL keys need to be remapped!
Example: hash("user_123") % 4 = 2 (Server 2)
         hash("user_123") % 5 = 3 (Server 3) ← different!
```

### Consistent Hashing Solution
```
Algorithm:
1. Map servers onto a circular "hash ring" (0 → 2^32-1)
2. Map each key to the ring
3. Move clockwise → first server encountered = responsible server

When server added:   only ~1/N keys remapped
When server removed: only ~1/N keys remapped

Virtual Nodes:
- Each physical server has K virtual nodes
- Ensures even distribution even if servers have different capacities
- More virtual nodes = better balance, more memory overhead

Java Implementation:
TreeMap<Integer, String> ring = new TreeMap<>();

void addServer(String server, int virtualNodes) {
    for (int i = 0; i < virtualNodes; i++) {
        int hash = hash(server + "#" + i);
        ring.put(hash, server);
    }
}

String getServer(String key) {
    int hash = hash(key);
    Map.Entry<Integer, String> entry = ring.ceilingEntry(hash);
    if (entry == null) entry = ring.firstEntry(); // wrap around
    return entry.getValue();
}

Used by: Amazon DynamoDB, Apache Cassandra, Memcached
```

---

## 3. DATABASE SHARDING (7 Strategies to Scale)

### Strategy 1: Read Replicas
```
Write → Master
Read  → Replica(s)

Best for: Read-heavy workloads (10:1 read:write ratio)
Scale: Up to ~10x read capacity
Limitation: Still single-write bottleneck
```

### Strategy 2: Vertical Scaling
```
Bigger machine: More CPU, RAM, SSD
Best for: Quick fix, small to medium scale
Limitation: Hardware ceiling, single point of failure
Cost: Exponential (2x CPU ≠ 2x cheaper)
```

### Strategy 3: Sharding (Horizontal Partitioning)

#### Hash-based Sharding
```
shardId = hash(userId) % numShards

Pros: Even distribution
Cons: Hard to add shards (rehashing), cross-shard queries
Best for: User data, session data
```

#### Range-based Sharding
```
Shard 0: userId 1 – 1,000,000
Shard 1: userId 1,000,001 – 2,000,000
...

Pros: Simple, good for range queries
Cons: Hot shards (active users in latest range)
Best for: Time-series data (logs, events)
```

#### Directory-based Sharding
```
Lookup service maps key → shard
Flexible: Can move data between shards
Cons: Lookup service becomes SPOF
Best for: Complex routing needs
```

### Strategy 4: Caching Layer
```
L1: Application cache (Caffeine/Guava) - in-process
L2: Distributed cache (Redis/Memcached) - shared
L3: CDN - geographic distribution

Cache what: Hot data (20% data = 80% traffic - Pareto)
Cache size: Typically cache ~20% of total data
```

### Strategy 5: Denormalization
```
Trade storage for query speed
Join at write time, not read time

Example: Store userName in posts table
instead of joining users table every query

Tradeoff: Data duplication, consistency complexity
```

### Strategy 6: Database Federation
```
Split by function:
- Users DB
- Products DB  
- Orders DB
- Analytics DB (data warehouse)

Each has its own DB → independent scaling
Cons: Cross-database joins impossible
```

### Strategy 7: CQRS
```
Command Query Responsibility Segregation:
- Write path → optimized write model (normalized)
- Read path → optimized read model (denormalized/materialized views)

Example:
WRITE: Update user profile in Users table
READ: Pre-computed user profile view with all fields

Sync: Event-driven (Kafka publishes changes)
```

---

## 4. REAL-WORLD CASE STUDIES (ByteByteGo Blog)

### Discord: Storing Trillions of Messages
```
Challenge: 
  - Trillions of messages (growing)
  - Discord servers can have millions of members
  - Messages must be fast to query by channel + time
  
Solution: ScyllaDB (Cassandra-compatible)
  - Partition key: (channel_id, bucket) where bucket = month
  - Clustering key: message_id (Snowflake ID)
  - Reads: time-range queries within a bucket
  
Snowflake ID (64-bit):
  timestamp (41 bits) | datacenter (5) | machine (5) | sequence (12)
  = ~4100 years | 32 DCs | 32 machines | 4096/ms
```

### Netflix: Live Streaming to 100M Devices
```
Architecture:
  1. Ingest: Live feed → Kafka (buffer)
  2. Transcoding: 20+ quality levels (4K → 360p) via AWS EC2
  3. Packaging: HLS/DASH segments
  4. Distribution: AWS CloudFront CDN (edge caching)
  5. Adaptive Bitrate: Client adjusts quality based on network

Scale numbers:
  - 100 million simultaneous viewers
  - < 60 seconds to stream worldwide
  - 3 AWS regions active simultaneously (failover)
```

### OpenAI: Scaling to 800M Users with Postgres
```
Strategy:
  - Postgres as primary (proven reliability)
  - Read replicas for scale
  - PgBouncer for connection pooling
  - Partitioning for large tables
  - Redis for caching hot data
  - Vector store (pgvector extension) for AI embeddings

Key insight: "Use boring technology" first
  PostgreSQL handled 800M users before NoSQL was needed
```

### Uber: Access Control for Microservices
```
Challenge: 100s of microservices, all need auth

Solution: Zanzibar-inspired model (Google's authorization system)
  - Relationships stored as: (user, relation, object)
  - Example: (user:123, viewer, document:456)
  - Check: Can user:123 view document:456?
  
Implementation:
  - Centralized auth service
  - Cached relationship data
  - SpiceDB / OPA (Open Policy Agent)
```

### Google Zanzibar: Trillions of Authorizations
```
Scale: 10^12 (trillion) Access Control Lists
       10M queries per second

Design:
  - Global distributed ACL store
  - Consistency via Spanner (global ACID)
  - Zookies: Consistency tokens for causality
  - Leopard: Indexing system for group membership
  
Tuple: object#relation@user
Example: document:readme#viewer@user:alice
         folder:A#parent@folder:B
         folder:B#viewer@group:eng
         → alice can view folder:A (transitive)
```

### Reddit: Petabyte-scale Kafka on Kubernetes
```
Migration: EC2 → Kubernetes (Kafka operators)
Scale: Petabytes of data
Keys: 
  - Kafka operator (Strimzi) for K8S management
  - PersistentVolumeClaims for stateful storage
  - Node affinity for data locality
```

### Cloudflare: Zero Cold Starts for Serverless
```
Traditional serverless: Cold start = 100-500ms delay
Cloudflare Workers v8 isolates: ~0ms cold start

Key insight: V8 isolates vs containers
  - Container: Full OS, ~100-500ms startup
  - V8 isolate: JS engine context, ~1ms startup
  - Trade-off: Can only run JS/WASM
```

---

## 5. CLASSIC SYSTEM DESIGN PROBLEMS

### URL Shortener (TinyURL)
```
API:
  POST /api/v1/shorten    { longUrl: "..." } → { shortUrl: "..." }
  GET  /{shortCode}       → 301/302 redirect

Key Decisions:
  1. Short code generation:
     Option A: Hash (MD5) → take first 7 chars
               Risk: collision
     Option B: Base62(auto-increment ID) ← BETTER
               ID 1000000 → "4c92"
               Guaranteed unique

  2. Redirect type:
     301 Permanent: Browser caches → less server load
     302 Temporary: Each redirect hits server → better analytics

  3. Storage: KV store (Redis + Cassandra)
     Key: shortCode, Value: longUrl
  
  4. Scale: 100M URLs created daily
     QPS write: 100M / 86400 ≈ 1200 QPS
     QPS read: 10:1 → 12,000 QPS
     Storage: 100M × 365 × 100 bytes = 3.65 TB/year
```

### Chat System (WhatsApp)
```
Core Components:
  1. WebSocket servers (stateful, real-time)
  2. Chat service (business logic)
  3. Message storage (Cassandra - append only)
  4. Presence service (online/offline)
  5. Push notification service (offline users)

Message Flow:
  User A → WebSocket → Chat Service → 
    Store in DB (Cassandra, partitioned by conversation_id)
    Push to User B if online (WebSocket)
    Push notification if offline (APNs/FCM)

Message ID:
  Must be: Ordered within channel
  Use: Snowflake ID or message sequence per channel

Scale (WhatsApp 2B users):
  - 60 billion messages/day
  - 1,000 WebSocket servers
  - Consistent hashing to assign users to servers
  - ZooKeeper for server discovery
```

### News Feed (Twitter/Instagram)
```
Two flows:

Feed Publishing:
  User posts → Post Service → stores post
           → Fan-out service (Kafka)
           → Push to followers' feed cache (Redis)

Feed Reading:
  User opens app → Feed Service
               → Fetch from Redis feed cache
               → If cache miss: Build from DB

Fan-out Models:
  Push (fan-out on write):
    ✓ Fast reads (pre-computed)
    ✗ Slow writes (fan to all followers)
    ✗ Wastes resources for celebrity with 100M followers
    Best for: Normal users

  Pull (fan-out on read):
    ✓ Fast writes
    ✗ Slow reads (compute on request)
    Best for: Celebrities (Lady Gaga, Obama)

  Hybrid (ByteByteGo recommendation):
    - < 1000 followers: Push model
    - > 1000 followers: Pull model (on feed retrieval)

Storage:
  Posts: MySQL (structured) + media on S3
  Feed cache: Redis (sorted set, key: userId, value: postIds)
  User graph: Graph DB (Neo4j) or adjacency list in MySQL
```

### Google Drive
```
Core Features: Upload, Download, Sync, Share

Upload flow:
  Drive Client → Resumable upload API
  → Chunk files (4MB chunks)
  → Object storage (S3-like)
  → Metadata in DB (DynamoDB)
  → Notify other devices via WebSocket/SSE

Sync:
  Client maintains local state
  Server sends delta updates (only changes)
  Conflict resolution: Last-write-wins

Storage:
  Files: Object storage (S3)  
  Metadata: Document DB (MongoDB/DynamoDB)
  Cache: Redis (hot files)

Deduplication:
  Hash file → if hash exists → store reference, not new file
  Saves storage for shared files
```

---

## 6. KEY ARCHITECTURAL PATTERNS

### Load Balancer Algorithms
```
1. Round Robin: Requests rotate through servers
   Simple, works when servers are equal capacity

2. Weighted Round Robin: Servers get % of traffic
   Server A: 50%, Server B: 30%, Server C: 20%

3. Least Connections: Route to server with fewest connections
   Best for: Long-lived connections (WebSocket)

4. IP Hash: hash(IP) % servers → sticky sessions
   User always goes to same server

5. Consistent Hashing: Minimize remapping when capacity changes
   Best for: Distributed caches
```

### HTTP 1 vs 2 vs 3
```
HTTP/1.1:
  - One request per TCP connection (or connection reuse)
  - Head-of-line blocking
  - Text headers (large overhead)

HTTP/2:
  + Multiplexing: Multiple requests on 1 TCP connection
  + Header compression (HPACK)
  + Server push
  - Still TCP head-of-line blocking at transport layer

HTTP/3 (QUIC):
  + Built on UDP, not TCP
  + No head-of-line blocking (streams are independent)
  + 0-RTT connection (faster reconnects)
  + Built-in TLS 1.3
  - Newer, less support
```

### API Protocols Comparison (Top 9)
```
REST:       Standard, stateless HTTP, JSON
            Good for: Public APIs, CRUD

GraphQL:    Client specifies exact data needed
            Good for: Complex data fetching, mobile (bandwidth)
            Watch out: N+1 problem, complexity

gRPC:       Binary (Protobuf), HTTP/2, streaming
            Good for: Internal microservices, high-perf

WebSocket:  Bidirectional, persistent connection
            Good for: Chat, real-time, gaming

SSE:        Server-to-client push over HTTP
            Good for: Live feeds, notifications (simpler than WS)

Webhook:    HTTP callback when event happens
            Good for: External integrations, notifications

SOAP:       XML-based, enterprise-grade, strict contract
            Good for: Banking, legacy systems

AMQP:       Message queue protocol (RabbitMQ)
            Good for: Async messaging

MQTT:       Lightweight pub/sub (IoT)
            Good for: IoT sensors, mobile
```

---

## 7. FAULT TOLERANCE (8 Tips)

```
1. Design for failure, not just success
   → Every service will fail eventually

2. Redundancy everywhere
   → No SPOF (Single Point of Failure)
   → N+1 redundancy minimum

3. Circuit Breakers
   → Stop calling failing services
   → Let them recover

4. Timeouts + Bulkheads
   → Don't wait forever
   → Isolate failure domains

5. Retry with exponential backoff
   → Retry: wait 1s, 2s, 4s, 8s... with jitter
   → Avoid retry storms

6. Idempotency
   → Retrying same request = safe
   → Use idempotency keys

7. Graceful degradation
   → If recommendation service fails, show default items
   → Not a total failure

8. Chaos Engineering
   → Intentionally kill services (Netflix Chaos Monkey)
   → Find weaknesses before users do
```

---

## 8. NUMBERS EVERY PROGRAMMER SHOULD KNOW (ByteByteGo)

```
Latency Comparison:
  L1 cache ref:       1 ns
  L2 cache ref:       4 ns
  Mutex lock:         17 ns
  RAM access:         100 ns
  Compress 1K bytes:  3 μs
  SSD random 4K read: 150 μs
  Read 1 MB from RAM: 250 μs
  Read 1 MB from SSD: 1 ms
  RTT same DC:        500 μs
  RTT same continent: 150 ms
  Read 1 MB from HDD: 20 ms

Availability SLA:
  99%   = 3.65 days/year downtime
  99.9% = 8.7 hours/year
  99.99% = 52 minutes/year (four nines)
  99.999% = 5 minutes/year (five nines) ← carriers target

  Components in series: multiply availabilities
  2 services at 99.9%: 99.9% × 99.9% = 99.8%
  Parallel (redundant): 1 - (1-0.999)^2 = 99.9999%
```

---

## 9. STATELESS vs STATEFUL Architecture

```
Stateless:
  - No session data stored on server
  - Any request can go to any server
  - Easy to scale horizontally
  - State in external store (Redis, DB)
  - JWT-based auth is stateless
  ✓ Horizontal scaling, load balancing

Stateful:
  - Session/state on specific server
  - Client must reconnect to same server
  - Sticky sessions needed
  - Examples: WebSocket connections, game servers
  - Harder to scale, SPOF risk
  ✓ Lower latency (local state), real-time
```

---

## 10. BYTEBYTEGO INTERVIEW FRAMEWORK

### FAANG System Design Interview Structure (45 min)
```
[0-5 min]   Step 1: Understand the problem & scope
[5-10 min]  Step 2: Propose high-level design (agree with interviewer)
[10-30 min] Step 3: Design deep dive (critical components)
[30-35 min] Step 4: Wrap-up (trade-offs, bottlenecks, improvements)

Remember:
  - Don't solve the wrong problem
  - Ask: Read-heavy vs write-heavy?
  - Start simple, add complexity gradually
  - Always discuss trade-offs
  - Know the "why" behind every choice
```

### Trade-offs Framework (ByteByteGo signature)
```
Every design decision = trade-off

SQL vs NoSQL:
  SQL: ACID, structured, slow to shard
  NoSQL: Scale easily, eventual consistency, flexible schema

Push vs Pull (Fan-out):
  Push: Fast reads, slow writes, storage overhead
  Pull: Fast writes, slow reads

Cache-aside vs Write-through:
  Cache-aside: Lazy loading, possible stale data
  Write-through: Always fresh, write penalty

Strong vs Eventual Consistency:
  Strong: Correct data, higher latency
  Eventual: Lower latency, possible stale reads
  
  "You can't have everything. Pick 2."
```
