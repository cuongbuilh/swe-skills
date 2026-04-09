---
name: backend_architecture
description: Backend architecture patterns from @anonystick - Clean Architecture, DDD project structure, API design, authentication patterns, response design
---

# Backend Architecture Skills

## Nguồn: @anonystick (Node.js 114 lessons, Spring Boot 59, NestJS 48, Go 72)

---

## 1. BACKEND ARCHITECTURE EVOLUTION

### MVC → Feature-based → DDD (từ anonystick)
```
Evolution Path (Dự án cũ → tái hiện):

Phase 1: MVC (Layered)
project/
├── controllers/    # HTTP handlers
├── services/       # Business logic  
├── repositories/   # Data access
└── models/         # Data models

Problems:
- God services (thousands of lines)
- Tight coupling
- Hard to test

Phase 2: Feature-based
project/
├── user/
│   ├── user.controller.ts
│   ├── user.service.ts
│   └── user.repository.ts
├── order/
│   └── ...
└── product/
    └── ...

Better: Organized by domain, easier to navigate

Phase 3: DDD (Domain-Driven)
project/
├── domain/              # Pure business logic (no dependencies)
│   ├── user/
│   │   ├── User.java              # Entity
│   │   ├── UserId.java            # Value Object
│   │   ├── UserRepository.java    # Interface
│   │   └── UserService.java       # Domain service
│   └── order/
├── application/         # Use cases, orchestration
│   ├── CreateOrderUseCase.java
│   └── GetUserProfileUseCase.java
├── infrastructure/      # Technical details
│   ├── persistence/     # JPA implementations
│   ├── messaging/       # Kafka
│   └── cache/           # Redis
└── interfaces/          # Entry points
    ├── rest/            # REST controllers  
    └── event/           # Event handlers
```

---

## 2. API DESIGN BEST PRACTICES

### Response Result Pattern (từ anonystick blog)
```java
// "Đừng chỉ trả về c.JSON(200, data)"
// Graceful API response design

@Getter
@AllArgsConstructor
public class ApiResponse<T> {
    private final int code;
    private final String message;
    private final T data;
    private final long timestamp;
    private final String requestId;  // For tracking
    
    public static <T> ApiResponse<T> success(T data) {
        return new ApiResponse<>(
            200, "success", data, 
            System.currentTimeMillis(),
            MDC.get("requestId")
        );
    }
    
    public static ApiResponse<Void> error(ErrorCode errorCode) {
        return new ApiResponse<>(
            errorCode.getCode(), 
            errorCode.getMessage(), 
            null,
            System.currentTimeMillis(),
            MDC.get("requestId")
        );
    }
}

// Error codes enum
public enum ErrorCode {
    USER_NOT_FOUND(40401, "User not found"),
    INSUFFICIENT_STOCK(40901, "Insufficient stock"),
    DUPLICATE_ORDER(40902, "Duplicate order"),
    RATE_LIMIT_EXCEEDED(42901, "Rate limit exceeded");
    
    private final int code;
    private final String message;
}

// Controller usage
@GetMapping("/users/{id}")
public ResponseEntity<ApiResponse<UserDTO>> getUser(@PathVariable Long id) {
    return ResponseEntity.ok(ApiResponse.success(userService.findById(id)));
}
```

### API Versioning Strategies
```java
// Option 1: URL versioning (most common)
@RequestMapping("/api/v1/users")
@RequestMapping("/api/v2/users")

// Option 2: Header versioning
@GetMapping(value = "/users", headers = "API-Version=1")
@GetMapping(value = "/users", headers = "API-Version=2")

// Option 3: Accept header
@GetMapping(value = "/users", produces = "application/vnd.company.v1+json")

// Recommendation: URL versioning for simplicity
// anonystick recommendation: /api/v1/... for REST APIs
```

### RPC vs gRPC (từ anonystick blog)
```
REST: 
  + Human-readable JSON
  + Easy to debug
  + Browser friendly
  - Larger payload
  - HTTP 1.1 overhead

gRPC:
  + Binary Protobuf (smaller, faster)
  + HTTP/2 streaming
  + Strong typing via .proto files
  + Auto-generated clients
  - Not browser friendly (needs proxy)
  - Binary is hard to debug

When to use:
  REST: Public APIs, simple CRUD, browser access
  gRPC: Internal microservices, high-throughput, streaming
```

---

## 3. AUTHENTICATION & SECURITY

### Login System Design (từ anonystick "moz xẻ" blog)
```
"Thằng nào vào nhà mình, đi bằng cửa nào?"

Complete Login Flow:
1. Request Validation
   - Input sanitization
   - Rate limiting (prevent brute force)
   - CAPTCHA (if suspicious)

2. Identity Verification
   - Username/Email + Password (bcrypt hash)
   - MFA (TOTP via Google Authenticator)
   
3. Token Generation
   - Access Token: JWT (short-lived, 15min)
   - Refresh Token: Opaque (24h, stored in Redis)

4. Audit Logging
   - IP address, device, timestamp, geo-location
   - "dấu vân tay" - security analysis

5. Anomaly Detection
   - Login from new device/location → email alert
   - Multiple failed attempts → account lock
   
6. Bot Prevention
   - Behavioral analysis (mouse movement patterns)
   - Device fingerprinting
   - Progressive challenges
```

### JWT Implementation Pattern
```java
@Service
public class JwtService {
    @Value("${jwt.secret}")
    private String secret;
    
    @Value("${jwt.access-token-expiry:900}") // 15 minutes
    private long accessTokenExpiry;
    
    public String generateAccessToken(UserDetails user) {
        Map<String, Object> claims = new HashMap<>();
        claims.put("roles", user.getAuthorities().stream()
            .map(GrantedAuthority::getAuthority)
            .collect(Collectors.toList()));
        
        return Jwts.builder()
            .setClaims(claims)
            .setSubject(user.getUsername())
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + accessTokenExpiry * 1000))
            .signWith(getSigningKey(), SignatureAlgorithm.HS256)
            .compact();
    }
    
    // Always validate: signature, expiry, issuer
    public Claims validateToken(String token) {
        return Jwts.parserBuilder()
            .setSigningKey(getSigningKey())
            .build()
            .parseClaimsJws(token)
            .getBody();
    }
}
```

### Refresh Token Rotation (Security Best Practice)
```java
// Refresh token stored in Redis (can invalidate on logout)
public RefreshTokenResult refresh(String refreshToken) {
    // 1. Validate token from Redis
    String userId = redisTemplate.opsForValue().get("refresh:" + refreshToken);
    if (userId == null) throw new InvalidTokenException();
    
    // 2. Rotate: delete old, create new
    redisTemplate.delete("refresh:" + refreshToken);
    
    String newRefreshToken = UUID.randomUUID().toString();
    redisTemplate.opsForValue().set(
        "refresh:" + newRefreshToken, userId, 
        24, TimeUnit.HOURS
    );
    
    // 3. Generate new access token
    String accessToken = jwtService.generateAccessToken(userId);
    
    return new RefreshTokenResult(accessToken, newRefreshToken);
}
```

---

## 4. CLEAN CODE PRINCIPLES (từ anonystick)

### 10 Clean Code Principles
```java
// 1. Meaningful names
// BAD:
int d; // elapsed time in days
// GOOD:
int elapsedTimeInDays;

// 2. Functions should do ONE thing
// BAD: God function
public void processUserRegistration(User user) {
    validate(user);
    saveToDb(user);
    sendEmail(user);
    updateAnalytics(user);
    logAudit(user);
}
// GOOD: Separate concerns, orchestrate in service

// 3. No magic numbers
// BAD:
if (users.size() > 100) { // What is 100?
// GOOD:
private static final int MAX_BATCH_SIZE = 100;
if (users.size() > MAX_BATCH_SIZE) {

// 4. Don't repeat yourself (DRY)
// Extract common logic into shared utilities

// 5. Error handling: Fail fast, don't hide errors
// BAD:
try { ... } catch (Exception e) { } // swallowing exception!
// GOOD:
try { ... } catch (Exception e) { 
    log.error("Failed to process order", e);
    throw new OrderProcessingException("...", e);
}

// 6. Comments explain WHY, not WHAT
// BAD: Explaining obvious code
// Add 1 to counter
counter++;

// GOOD: Explaining business logic
// Increment before validation to prevent race condition
// See JIRA-1234 for context
counter++;
```

### Senior vs Junior Thinking (từ anonystick)
```
Junior:
- Focus on making code work
- Copy-paste solutions
- Don't think about scale
- Single approach to problems

Senior:
- Think about trade-offs
- Consider edge cases
- Plan for failure
- Multiple approaches, choose best
- Think about next developer
- Consider cost (compute, memory, latency)
```

---

## 5. PERFORMANCE OPTIMIZATION SERIES (10 scenarios từ anonystick)

### Scenario 1: Slow API Response
```
Diagnosis:
1. Profile: Find the slow part (DB? Network? CPU?)
2. Use APM tool: Prometheus + Spring Actuator
3. Check: N+1 queries, missing indexes, no caching

Solutions:
A. Add Redis caching (most impactful)
B. Fix N+1 with joins or batch loading
C. Add database indexes
D. Async processing for heavy tasks
```

### Scenario 2: High Memory Usage
```
Causes:
- Memory leaks (unclosed connections)
- Too large objects in memory
- JVM heap too small

Solutions:
- Use -Xmx and -Xms appropriately
- Enable GC logging to analyze
- Use streaming for large datasets
- Check for ThreadLocal leaks
```

### Scenario 3: Database Bottleneck
```
Diagnosis:
- SHOW PROCESSLIST → see running queries
- slow_query_log = 1 in MySQL config
- long_query_time = 1 (log queries > 1s)

Solutions:
A. Read replica → route reads there
B. Cache hot queries in Redis
C. Index optimization
D. Query rewrite
E. Partitioning for large tables
```

---

## 6. GO BACKEND (72 lessons - Key Concepts)

### Goroutines vs Java Threads
```go
// Goroutine: lightweight (2KB stack vs 1MB for Java thread)
// Can run millions of goroutines
go func() {
    // concurrent task
}()

// Channel for communication
ch := make(chan int, 100) // buffered
go producer(ch)
go consumer(ch)

// Java equivalent: Virtual Threads (Java 21)
Thread.ofVirtual().start(() -> {
    // lightweight thread
});
```

### Go Project Structure (3 patterns từ anonystick)
```
Pattern 1: Standard (Small projects)
cmd/
  main.go
internal/
  handler/
  service/
  repository/
pkg/
  utils/

Pattern 2: Feature-based (Medium)
internal/
  user/
    handler.go
    service.go
    repository.go
  order/
    handler.go
    ...

Pattern 3: DDD (Large projects)
domain/
  user/
    entity.go
    repository.go
application/
  user/
    usecase.go
infrastructure/
  persistence/
interfaces/
  http/
```

---

## Freelancing Knowledge (2026 - từ anonystick)

### Top 3 Languages for Freelance
```
1. JavaScript/TypeScript (Highest demand)
   - Full-stack capability
   - React, Next.js, Node.js
   
2. Java (Enterprise/Banking)
   - Spring Boot
   - Higher pay per project
   
3. Python (AI/ML era)
   - Data processing
   - AI integration

Freelance Strategy:
- Build portfolio with real projects
- Specialize in a niche (e.g., Java + Fintech)
- Price by value, not hours
- Focus on problem-solving skills
```
