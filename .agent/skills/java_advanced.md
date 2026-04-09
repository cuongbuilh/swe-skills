---
name: java_advanced
description: Advanced Java programming skills including JUC concurrency, DDD, Spring Boot architecture, performance optimization - synthesized from @anonystick channel
---

# Java Advanced Skills

## Nguồn học: @anonystick YouTube Channel

---

## 1. JAVA CONCURRENCY (JUC - Java Util Concurrency)

### Core Concepts
- **Thread vs Runnable vs Callable**: Sự khác biệt và khi nào dùng cái nào
- **ExecutorService & ThreadPoolExecutor**: Quản lý thread pool hiệu quả
- **CompletableFuture**: Async programming, chaining operations
- **ReentrantLock vs synchronized**: Trade-offs và use cases
- **Atomic classes**: AtomicInteger, AtomicReference, AtomicLong
- **ConcurrentHashMap vs Collections.synchronizedMap**: Performance comparison
- **CountDownLatch, CyclicBarrier, Semaphore, Phaser**: Coordination primitives
- **BlockingQueue**: LinkedBlockingQueue, ArrayBlockingQueue
- **volatile keyword**: Memory visibility, happens-before relationship
- **ThreadLocal**: Per-thread state management

### Real-world Patterns (từ anonystick)
```java
// Pattern: Thread pool sizing formula
// CPU-intensive: N_threads = N_cpu
// IO-intensive: N_threads = N_cpu * (1 + W/C) where W=wait time, C=compute time

// Pattern: Connection pool optimization
int optimalConnections = (cpuCores * 2) + effectiveSpindleCount;
// Thường là: CPU cores * 2 + 1

// Pattern: CompletableFuture cho async parallel
CompletableFuture<User> userFuture = CompletableFuture.supplyAsync(() -> userService.getUser(id));
CompletableFuture<Order> orderFuture = CompletableFuture.supplyAsync(() -> orderService.getOrders(id));
CompletableFuture.allOf(userFuture, orderFuture).join();
```

### Senior Interview Topics (từ anonystick)
- Giải mã JD Java 33M-80M: Multithread/Concurrency requirements
- **Deadlock**: Điều kiện xảy ra và cách phòng tránh
- **Race Condition**: Detection và prevention strategies
- **Memory Model**: JMM (Java Memory Model), happens-before
- **False Sharing**: Cache line padding với @Contended
- **ABA Problem**: AtomicStampedReference solution

---

## 2. DOMAIN-DRIVEN DESIGN (DDD)

### Core Building Blocks
- **Entity**: Objects with identity (e.g., User, Order)
- **Value Object**: Immutable objects without identity (e.g., Money, Address)
- **Aggregate**: Cluster of entities/VOs treated as a unit
- **Aggregate Root**: Single entry point to aggregate
- **Repository**: Data access abstraction per aggregate
- **Domain Service**: Operations not belonging to entity/VO
- **Application Service**: Orchestration, transaction boundaries
- **Domain Event**: Something that happened in the domain

### Bounded Context
```
vetautet.com (Dự án thực tế từ anonystick):
├── User Context (Auth, Profile)
├── Booking Context (Flash Sale logic)
├── Inventory Context (Stock management)
├── Payment Context (Transaction handling)
└── Notification Context (Events)
```

### DDD + Microservices Pattern (anonystick series)
```java
// Domain Event example
public class OrderCreatedEvent extends DomainEvent {
    private final OrderId orderId;
    private final UserId userId;
    private final Money totalAmount;
    // ...
}

// Application Service
@Transactional
public OrderId createOrder(CreateOrderCommand cmd) {
    Order order = Order.create(cmd.userId(), cmd.items());
    orderRepository.save(order);
    eventPublisher.publish(new OrderCreatedEvent(order.id()));
    return order.id();
}
```

### Anti-patterns to Avoid
- **Anemic Domain Model**: Plain getters/setters, logic in services
- **God Object**: Too many responsibilities
- **Feature Envy**: Object using data from another object too much

---

## 3. SPRING BOOT 3.x ARCHITECTURE (59 lessons từ anonystick)

### Project Structure (Senior level từ anonystick)
```
project/
├── application/         # Application services, DTOs
│   ├── command/
│   ├── query/
│   └── service/
├── domain/             # Core business logic
│   ├── model/          # Entities, Value Objects
│   ├── repository/     # Interfaces
│   └── service/        # Domain services
├── infrastructure/     # Technical implementations
│   ├── persistence/    # JPA repositories
│   ├── messaging/      # Kafka producers
│   └── cache/          # Redis implementations
└── interfaces/         # Controllers, APIs
    ├── rest/
    └── event/
```

### Key Spring Boot Concepts
```java
// 1. Response Result Pattern (từ anonystick blog)
// "Đừng chỉ trả về c.JSON(200, data)"
@Getter
public class ApiResponse<T> {
    private final int code;
    private final String message;
    private final T data;
    private final long timestamp;
    
    public static <T> ApiResponse<T> success(T data) {
        return new ApiResponse<>(200, "success", data, System.currentTimeMillis());
    }
    
    public static <T> ApiResponse<T> error(int code, String message) {
        return new ApiResponse<>(code, message, null, System.currentTimeMillis());
    }
}

// 2. Connection Pool (HikariCP)
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.idle-timeout=600000
```

### Spring Security (OAuth2 + JWT)
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated());
        return http.build();
    }
}
```

### Spring Boot 4.0 Upgrade Notes (từ anonystick blog)
- Requires Java 21+ (Virtual Threads support)
- Native compilation improvements
- Observability enhancements
- Security defaults tightened

---

## 4. JAVA PERFORMANCE OPTIMIZATION

### Excel Import/Export at Scale (từ anonystick)
**Problem:** 1,000,000 rows, 50MB file → 2 phút → phải giảm xuống ≤ 10 seconds
```java
// Solution: Streaming + Batch processing
// Instead of XSSFWorkbook (memory), use SXSSFWorkbook (streaming)
try (SXSSFWorkbook workbook = new SXSSFWorkbook(100)) { // 100 row window
    workbook.setCompressTempFiles(true);
    // Process in batches
    List<List<DataRow>> batches = partition(data, 10000);
    batches.parallelStream().forEach(batch -> processBatch(workbook, batch));
}

// Async import with thread pool
@Async("excelExecutor")
public CompletableFuture<ImportResult> importExcel(MultipartFile file) {
    // Process in chunks
    return CompletableFuture.completedFuture(result);
}
```

### Large File Upload (từ anonystick blog)
**Problem:** 100MB → 5s OK, 1GB → 50s không chấp nhận được
```java
// Solution: Chunked Upload + Parallel Processing
// Frontend: Split 1GB into 10MB chunks
// Backend: Receive chunks → merge → process

@PostMapping("/upload/chunk")
public ResponseEntity<ChunkResponse> uploadChunk(
        @RequestParam("chunk") MultipartFile chunk,
        @RequestParam("chunkIndex") int index,
        @RequestParam("totalChunks") int total,
        @RequestParam("fileId") String fileId) {
    chunkService.saveChunk(fileId, index, chunk);
    if (chunkService.isComplete(fileId, total)) {
        chunkService.mergeChunks(fileId, total);
    }
    return ResponseEntity.ok(new ChunkResponse(index, "uploaded"));
}
```

---

## 5. JAVA + GENERICS & REFLECTION

### Advanced Generics
```java
// Bounded wildcards
public <T extends Comparable<T>> T max(List<T> list) { ... }

// Generic method with multiple bounds
public <T extends Serializable & Comparable<T>> void process(T item) { ... }

// Wildcard capture
public void swap(List<?> list, int i, int j) {
    swapHelper(list, i, j);
}
private <T> void swapHelper(List<T> list, int i, int j) {
    T temp = list.get(i);
    list.set(i, list.get(j));
    list.set(j, temp);
}
```

---

## Key Senior Interview Questions (từ anonystick)

1. **Multithread/Concurrency** - Most asked in JD 33M-80M positions
2. **Transaction handling** - Especially for Banking systems
3. **Redis & MySQL consistency** - Data consistency patterns
4. **MySQL transaction isolation** - 4 levels (READ UNCOMMITTED → SERIALIZABLE)
5. **Bloom Filters** - For Big Data deduplication
6. **Connection pools** - Sizing formula and management
7. **High concurrency** - What does QPS=1,000,000 require?
