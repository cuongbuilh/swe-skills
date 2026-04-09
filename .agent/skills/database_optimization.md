---
name: database_optimization
description: Database optimization skills from @anonystick - MySQL, Redis, MongoDB, PostgreSQL optimization techniques for high-traffic systems
---

# Database Optimization Skills

## Nguồn: @anonystick (60+ videos về Database Optimization)

---

## 1. MYSQL OPTIMIZATION

### Indexing Strategy

#### N+1 Problem (từ anonystick - Facebook/Netflix scale)
```sql
-- BAD: N+1 queries
SELECT * FROM posts LIMIT 10;
-- Then for each post:
SELECT * FROM users WHERE id = ?  -- 10 separate queries!

-- GOOD: JOIN
SELECT p.*, u.name, u.avatar 
FROM posts p 
JOIN users u ON p.user_id = u.id 
LIMIT 10;

-- EVEN BETTER: Denormalization + Caching
-- Cache user data in Redis, join in application layer
-- Facebook/Netflix approach: Cache > DB join
```

#### SELECT COUNT(*) Optimization (từ anonystick)
**Scenario:** COUNT(*) 4.2s vs 0.002s với 13 triệu records
```sql
-- SLOW (4.2s): InnoDB full table scan
SELECT COUNT(*) FROM products;

-- FAST (0.002s): Use covering index
SELECT COUNT(*) FROM products WHERE status = 1;
-- With index on status

-- Why the difference?
-- InnoDB stores row count approximately (not exact)
-- MyISAM stores exact count → instant
-- InnoDB needs to scan to count

-- Solutions:
-- 1. Approximate count (acceptable in most cases)
SELECT TABLE_ROWS FROM information_schema.TABLES 
WHERE TABLE_SCHEMA = 'mydb' AND TABLE_NAME = 'products';

-- 2. Counter table (exact, very fast)
CREATE TABLE table_counts (
    table_name VARCHAR(50) PRIMARY KEY,
    count BIGINT DEFAULT 0
);
-- Trigger or application-level increment/decrement

-- 3. Redis counter
-- INCR products:count on insert
-- DECR products:count on delete
```

#### Full-Text Search Optimization (từ anonystick)
**Scenario:** 13 triệu records, 4GB → tìm kiếm từ 6s còn 1s (không dùng Elasticsearch)
```sql
-- BAD: Wildcard prefix
SELECT * FROM products WHERE name LIKE '%keyword%';  -- No index, 6s

-- BETTER: Prefix search can use index
SELECT * FROM products WHERE name LIKE 'keyword%';  -- Uses index!

-- BEST: Full-text index
ALTER TABLE products ADD FULLTEXT INDEX ft_name (name, description);
SELECT * FROM products WHERE MATCH(name, description) AGAINST('keyword' IN BOOLEAN MODE);
-- Result: ~1s for 13M records

-- When to use Elasticsearch instead:
-- > 50M records
-- Complex relevance scoring needed
-- Multi-language support required
-- Real-time indexing needed
```

#### Table Partitioning (từ anonystick "bí kíp" blog)
**Trick:** Table lưu trữ và truy vấn nhanh với hàng trăm triệu dữ liệu
```sql
-- Partition by date range (common for logs/transactions)
CREATE TABLE orders (
    id BIGINT,
    user_id BIGINT,
    created_at DATETIME,
    status VARCHAR(20),
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);

-- Query pruning: only scans relevant partition
SELECT * FROM orders WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01';
```

### MySQL Transaction Isolation Levels (từ anonystick)

#### 4 Levels (SQL Standard):
```sql
-- Level 1: READ UNCOMMITTED (Dirty Read possible)
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
-- Can read uncommitted changes from other transactions
-- Fastest, most inconsistent

-- Level 2: READ COMMITTED (Default in PostgreSQL/Oracle)
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
-- Each read sees committed data at that moment
-- Non-repeatable reads possible

-- Level 3: REPEATABLE READ (Default in MySQL InnoDB)
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
-- Same read within transaction always returns same data
-- Phantom reads possible (MySQL solves this with gap locks)

-- Level 4: SERIALIZABLE (Slowest, most consistent)
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
-- Complete isolation, as if transactions run serially

-- MVCC (Multi-Version Concurrency Control)
-- MySQL InnoDB implements REPEATABLE READ using MVCC
-- Snapshot at start of transaction
-- No read locks needed
```

#### Real scenario (từ anonystick):
```
User X xem giá và số lượng sản phẩm Z (READ)
User Y đang order sản phẩm Z và giảm tồn kho (WRITE)

→ With REPEATABLE READ:
  X sees consistent snapshot even while Y modifies
  X's read won't block Y's write
  
→ With SERIALIZABLE:
  X's read locks the row
  Y must wait
  Risk of deadlock
```

### MySQL Recovery (từ anonystick interview question)
```
Câu hỏi: Nếu MySQL gặp sự cố trong khi thực hiện transaction, 
         điều gì xảy ra khi restore?

Answer:
1. InnoDB uses Write-Ahead Logging (WAL)
2. On crash: Check undo log and redo log
3. Committed transactions: Redo (replay redo log)
4. Uncommitted transactions: Undo (rollback using undo log)

ACID guarantee:
- Atomicity: Undo log ensures all-or-nothing
- Durability: Redo log ensures committed data survives crash

Recovery Process:
1. Read redo log → replay committed transactions
2. Identify incomplete transactions
3. Use undo log → rollback incomplete transactions
```

---

## 2. REDIS OPTIMIZATION

### Redis for Cart Storage (từ anonystick)
**Problem:** String hay Hash cho shopping cart?
```java
// Option A: String (JSON)
// Key: cart:{userId}
// Value: JSON string
redisTemplate.opsForValue().set("cart:123", objectMapper.writeValueAsString(cartItems));

// Option B: Hash ← BETTER
// Key: cart:{userId}
// Field: productId, Value: quantity
redisTemplate.opsForHash().put("cart:123", "product:456", "2");
redisTemplate.opsForHash().put("cart:123", "product:789", "1");

// Why Hash is better:
// - Partial updates: only update one field
// - No serialize/deserialize whole cart
// - HGETALL for full cart, HGET for single item
// - Memory efficient for small hashes (ziplist encoding)
```

### Redis Pipeline (từ anonystick NestJS series)
```java
// "Redis Pipeline là vũ khí bí mật" - anonystick

// BAD: Sequential commands (N round trips)
for (String key : keys) {
    redisTemplate.opsForValue().get(key);  // N network round trips!
}

// GOOD: Pipeline (1 round trip)
List<Object> results = redisTemplate.executePipelined(connection -> {
    for (String key : keys) {
        connection.get(key.getBytes());
    }
    return null;
});

// Performance: 100x faster for N=100 commands
// Tradeoff: Results available only after all commands sent
```

### Redis Lua Scripts (từ anonystick)
```java
// Atomic operations with Lua
// Use case: Rate limiting, stock deduction, unique ID generation

String checkStockScript = """
    local stock = tonumber(redis.call('GET', KEYS[1]))
    if stock == nil or stock <= 0 then
        return 0
    end
    redis.call('DECR', KEYS[1])
    return 1
    """;

DefaultRedisScript<Long> script = new DefaultRedisScript<>(checkStockScript, Long.class);
Long result = redisTemplate.execute(script, 
    Collections.singletonList("stock:product:123"));
```

### Redis Architecture Patterns (từ anonystick)
```
Level 1: Single Redis
  - Dev/Test only
  - No HA

Level 2: Redis Sentinel (HA)
  - 3 Sentinels monitor 1 Master + N Slaves
  - Auto failover
  - Good for: Consistency-first

Level 3: Redis Cluster (Scale-out)
  - 16384 hash slots
  - N Master nodes
  - Each master has replicas
  - Good for: Large datasets

vetautet.com uses: Master-Slave + Sentinel + Local cache
```

### Cache-aside vs Write-through vs Write-behind
```java
// Cache-aside (most common)
public Product getProduct(Long id) {
    Product cached = redis.get("product:" + id);
    if (cached != null) return cached;
    
    Product fromDb = productRepo.findById(id);
    redis.setex("product:" + id, 3600, fromDb);  // TTL 1 hour
    return fromDb;
}

// Cache invalidation on update
public void updateProduct(Product product) {
    productRepo.save(product);
    redis.delete("product:" + product.getId());
    // Next read will repopulate cache
}

// Common bug! Redis & MySQL consistency (from anonystick interview)
// Don't update cache after DB update → stale data race condition!
// ALWAYS delete cache, let next read repopulate
```

### Avoiding Cache Problems
```
1. Cache Penetration
   Problem: Query for non-existent key → always hits DB
   Solution: Cache null result with short TTL (60s)
             OR Bloom Filter to check before querying

2. Cache Stampede (Thundering Herd)
   Problem: Cache expires → 1000 requests all hit DB simultaneously
   Solution: Mutex lock on cache miss
             OR Probabilistic early expiration
             OR Background refresh

3. Cache Avalanche
   Problem: Many keys expire simultaneously
   Solution: Random TTL jitter (3600 + random(0, 300))
             OR Redis Cluster to distribute load
```

---

## 3. DATABASE OPTIMIZATION PATTERNS

### Connection Pool Optimization (từ anonystick Java + Go)
```java
// Formula: pool_size = (cpu_cores * 2) + effective_spindle_count
// For SSD: assume 1 effective spindle
// Example: 4 CPU cores → pool_size = 4*2+1 = 9

// HikariCP settings
HikariConfig config = new HikariConfig();
config.setMaximumPoolSize(10);       // Don't exceed formula
config.setMinimumIdle(5);
config.setConnectionTimeout(30000);  // 30s timeout
config.setIdleTimeout(600000);       // 10min idle
config.setMaxLifetime(1800000);      // 30min max lifetime
config.setLeakDetectionThreshold(2000); // Detect leaks

// Too many connections = slower (context switching overhead)
// Too few = bottleneck
```

### MySQL Master-Slave Optimization (từ anonystick vetautet.com)
```java
// Route reads to slave, writes to master
@Service
public class ProductService {
    @Autowired
    @Qualifier("masterDataSource")
    private DataSource masterDs;
    
    @Autowired
    @Qualifier("slaveDataSource") 
    private DataSource slaveDs;
    
    // Reads from slave
    @Transactional(readOnly = true)
    public Product findById(Long id) { ... }
    
    // Writes to master
    @Transactional
    public Product save(Product product) { ... }
}

// Using AbstractRoutingDataSource
public class DynamicDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        return TransactionSynchronizationManager.isCurrentTransactionReadOnly() 
            ? "slave" : "master";
    }
}
```

### Query Optimization Checklist
```
1. EXPLAIN every slow query
   EXPLAIN SELECT * FROM orders WHERE user_id = 123 AND status = 'pending';
   
2. Check key_len (how much of index is used)
3. Check possible_keys vs key (is index being used?)
4. Check rows (lower = better)
5. Check Extra: "Using filesort" is bad, "Using index" is good

Common Index Mistakes:
- Index on low cardinality columns (gender, status)
  → Better: composite index with status as prefix
- Too many indexes: slows down writes
- Index not used with LIKE '%prefix%' (need FULLTEXT)
- Index not used with functions: WHERE YEAR(created_at) = 2024
  → Rewrite: WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31'
```

---

## 4. MONGODB OPTIMIZATION

### Document Design Patterns
```javascript
// Embedding (1-to-few, read-heavy)
{
  _id: ObjectId("..."),
  userId: "123",
  cartItems: [                    // Embedded
    { productId: "456", qty: 2 },
    { productId: "789", qty: 1 }
  ]
}

// Referencing (1-to-many, large sub-documents)
// orders collection
{ _id: ObjectId("..."), userId: "123" }
// order_items collection  
{ orderId: ObjectId("..."), productId: "456", qty: 2 }
```

### Aggregation Pipeline Optimization
```javascript
// Match and project early to reduce document size
db.orders.aggregate([
  { $match: { status: "pending", createdAt: { $gte: new Date("2024-01-01") } } },
  { $project: { userId: 1, total: 1, _id: 0 } },  // Project early!
  { $group: { _id: "$userId", totalSpent: { $sum: "$total" } } },
  { $sort: { totalSpent: -1 } },
  { $limit: 10 }
]);
```

---

## Performance Benchmarks (từ anonystick thực tế)

| Scenario | Before | After | Technique |
|----------|--------|-------|-----------|
| SELECT COUNT(*) 13M rows | 4.2s | 0.002s | Counter table + covering index |
| Full-text search 13M rows 4GB | 6s | 1s | FULLTEXT index |
| Excel import 1M rows | 2 min | 10s | Streaming + parallel batch |
| Redis 100 commands | 100ms | 1ms | Pipeline |
| API read throughput | baseline | 10x | Read replica + Redis |
