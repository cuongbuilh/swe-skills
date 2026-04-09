---
name: sonarqube_compliance
description: |
  Hướng dẫn đầy đủ để pass SonarQube Quality Gate cho Java/Spring Boot.
  Covers: Quality Gate conditions, 4 issue types, Java rules catalog,
  fix patterns cho từng loại violation, Maven/CI integration, JaCoCo coverage.
  Sources: docs.sonarsource.com, community best practices
---

# SonarQube Compliance Guide (Java/Spring Boot)

> Goal: Pass SonarQube Quality Gate = 0 Bugs + 0 Vulnerabilities + Coverage ≥ 80% + Duplication ≤ 3%

---

## 1. QUALITY GATE — "SONAR WAY" (Default Gate)

```
Default Quality Gate conditions (must ALL pass):

┌─────────────────────────────────────────────────────┐
│  Condition                    │ Threshold             │
├─────────────────────────────────────────────────────┤
│  New Issues (Bugs)            │ = 0                  │
│  New Security Hotspots        │ All reviewed          │
│  New Code Coverage            │ ≥ 80.0%              │
│  New Code Duplication         │ ≤ 3.0%               │
└─────────────────────────────────────────────────────┘

Philosophy: "Clean as You Code"
→ Focus on NEW code in PRs/branches, not legacy debt
→ Don't try to fix everything at once
→ Every new code must meet the threshold
```

---

## 2. 4 ISSUE TYPES (Hiểu rõ từng loại)

```
┌──────────────────┬─────────────────┬───────────────────────────────────┐
│ Type             │ Severity        │ Description                       │
├──────────────────┼─────────────────┼───────────────────────────────────┤
│ 🐛 Bug           │ Blocker→Info    │ Code sai, chắc chắn gây lỗi      │
│ 🔒 Vulnerability │ Blocker→Info    │ Code có thể bị exploit            │
│ 🔥 Security      │ N/A             │ Code nhạy cảm, cần review thủ công│
│   Hotspot        │ (không severity)│ (không chắc là vulnerability)     │
│ 🔧 Code Smell    │ Blocker→Info    │ Code smells, dễ gây misunderstand  │
└──────────────────┴─────────────────┴───────────────────────────────────┘

Priority fix order:
  1. Bugs (Blocker) → fix ngay, ảnh hưởng production
  2. Vulnerabilities → fix ngay, security risk
  3. Security Hotspots → review + mark as "Safe" hoặc fix
  4. Code Smells → fix theo thời gian, ảnh hưởng maintainability
```

---

## 3. TOP SONAR JAVA RULES & FIX PATTERNS

### 🐛 BUG RULES

#### S2142 — "InterruptedException" should not be ignored
```java
// ❌ Sai (losing interrupt signal)
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    log.error("Interrupted", e); // BUG: interrupt signal lost!
}

// ✅ Fix: restore interrupt flag
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // restore flag
    log.error("Thread interrupted", e);
    throw new RuntimeException("Thread interrupted", e); // hoặc rethrow
}
```

#### S2093 — Try-with-resources should be used
```java
// ❌ Sai (resource leak if exception happens)
InputStream is = new FileInputStream(file);
try {
    // process
} finally {
    is.close(); // might not execute if exception in try block
}

// ✅ Fix: try-with-resources
try (InputStream is = new FileInputStream(file)) {
    // process - auto closed even on exception
}
```

#### S2259 — Null pointers should not be dereferenced
```java
// ❌ Sai (NPE risk)
String name = user.getName(); // user might be null!
System.out.println(name.toUpperCase()); // NPE if name is null

// ✅ Fix: Optional + null checks
Optional.ofNullable(user)
    .map(User::getName)
    .map(String::toUpperCase)
    .ifPresent(System.out::println);

// Hoặc explicit null check:
if (user != null && user.getName() != null) {
    System.out.println(user.getName().toUpperCase());
}
```

#### S3655 — Optional value should only be accessed after calling isPresent()
```java
// ❌ Sai
Optional<User> opt = userRepo.findById(id);
User user = opt.get(); // NoSuchElementException if empty!

// ✅ Fix:
User user = userRepo.findById(id)
    .orElseThrow(() -> new NotFoundException("User", id));
```

#### S2589 — Boolean expressions should not be gratuitous
```java
// ❌ Sonar flags: always true/false conditions
if (list != null && list != null) { ... }          // duplicate check
if (user != null || user == null) { ... }           // always true

// ✅ Fix: simplify conditions
if (list != null) { ... }
// (second case: remove entirely)
```

#### S1854 — Unused assignments should be removed
```java
// ❌ Sai (value never used)
int count = 0;          // assigned but overwritten immediately
count = getCount();     // original assignment lost → dead code

// ✅ Fix:
int count = getCount(); // assign directly
```

#### S3776 — Cognitive Complexity should not be too high (> 15)
```java
// ❌ Sai: deeply nested logic, complexity = 20+
public String process(Request req) {
    if (req != null) {
        if (req.getUser() != null) {
            if (req.getUser().isActive()) {
                for (String item : req.getItems()) {
                    if (item != null) {
                        if (item.startsWith("A")) {
                            // nested 6 levels!
                        }
                    }
                }
            }
        }
    }
}

// ✅ Fix: extract methods, early returns
public String process(Request req) {
    if (!isValidRequest(req)) return null;           // guard clause
    User user = req.getUser();
    if (!user.isActive()) return null;                // guard clause
    return processItems(req.getItems());              // delegate
}

private boolean isValidRequest(Request req) {
    return req != null && req.getUser() != null;
}

private String processItems(List<String> items) {
    return items.stream()
        .filter(Objects::nonNull)
        .filter(item -> item.startsWith("A"))
        .collect(Collectors.joining());
}
```

---

### 🔒 VULNERABILITY RULES

#### S2076 — SQL queries should not be vulnerable to injection attacks
```java
// ❌ CRITICAL: SQL Injection
String query = "SELECT * FROM users WHERE name = '" + name + "'";
// Attacker input: "'; DROP TABLE users; --"
Statement stmt = conn.createStatement();
stmt.execute(query); // VULNERABLE!

// ✅ Fix: PreparedStatement / JPA
// Option 1: PreparedStatement
PreparedStatement ps = conn.prepareStatement(
    "SELECT * FROM users WHERE name = ?");
ps.setString(1, name); // parameterized

// Option 2: JPA / Spring Data (preferred)
userRepository.findByName(name); // safe by default!

// Option 3: @Query với named param
@Query("SELECT u FROM User u WHERE u.name = :name")
User findByName(@Param("name") String name);
```

#### S2077 — Values passed to SQL commands should be sanitized
```java
// ❌ String interpolation in native query
@Query(value = "SELECT * FROM users WHERE status = '" + status + "'",
       nativeQuery = true) // VULNERABLE if status is user input

// ✅ Fix: Named params
@Query(value = "SELECT * FROM users WHERE status = :status",
       nativeQuery = true)
List<User> findByStatus(@Param("status") String status);
```

#### S2278 — Cipher algorithms should be robust
```java
// ❌ Weak cipher
Cipher cipher = Cipher.getInstance("DES");       // Vulnerable
Cipher cipher = Cipher.getInstance("DES/ECB/PKCS5Padding"); // Vulnerable

// ✅ Fix: Strong cipher
Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");    // Strong
// For passwords: BCrypt (not AES!)
PasswordEncoder encoder = new BCryptPasswordEncoder(12);
```

#### S2245 — Using pseudorandom number generators (PRNGs) is security-sensitive
```java
// ❌ Not cryptographically secure
Random random = new Random();
String token = String.valueOf(random.nextLong()); // predictable!

// ✅ Fix: SecureRandom for tokens
SecureRandom secureRandom = new SecureRandom();
byte[] bytes = new byte[32];
secureRandom.nextBytes(bytes);
String token = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);

// Or use UUID v4:
String uuid = UUID.randomUUID().toString(); // OK for non-crypto tokens
```

#### S5131 — Endpoints should not be vulnerable to reflected XSS attacks
```java
// ❌ Reflects user input into HTML response
@GetMapping("/search")
public String search(@RequestParam String q, Model model) {
    model.addAttribute("query", q); // if q = "<script>alert(1)</script>"
    return "results"; // XSS if template doesn't escape!
}

// ✅ Fix: HTML escape output (Thymeleaf does this automatically with th:text)
// In Thymeleaf: <p th:text="${query}">...</p>  ← SAFE (auto-escaped)
// NEVER: <p th:utext="${query}">...</p>         ← UNSAFE (raw HTML)

// For APIs (JSON): JSON is not HTML, XSS not applicable to REST APIs
// Ensure Content-Type: application/json is set
```

#### S4787 — Encrypting data is security-sensitive (Hotspot)
```java
// Sonar flags: crypto code needs review
// Action: Review and mark as "Safe" if properly implemented

// ✅ Standard pattern for passwords:
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12); // strength 12 = good
}

// ✅ Standard pattern for data encryption:
// Use Spring Security Crypto or Jasypt library
// Never roll your own crypto!
```

---

### 🔥 SECURITY HOTSPOTS (Review Required)

```
Hotspot ≠ Vulnerability. Sonar flags for HUMAN REVIEW.
After review: mark as "Safe" (no action) or "Fixed" (after fixing).

Common Java Hotspots:
  RSPEC-2092: Cookie httpOnly / secure flags
  RSPEC-2612: File permission settings
  RSPEC-3330: HTTP request redirect
  RSPEC-4507: Exposing server-side stack traces
  RSPEC-5122: CORS configuration
  RSPEC-6703: Spring Security disabled
```

```java
// ✅ How to handle common hotspots:

// RSPEC-2092: Cookie security flags
@Bean
public CookieSerializer cookieSerializer() {
    DefaultCookieSerializer serializer = new DefaultCookieSerializer();
    serializer.setUseHttpOnlyCookie(true);               // prevent JS access
    serializer.setUseSecureCookie(true);                 // HTTPS only
    serializer.setSameSite("Strict");                    // CSRF protection
    return serializer;
}

// RSPEC-5122: CORS (flag if too permissive)
// ❌ Too permissive:
.allowedOrigins("*").allowedMethods("*") // Sonar will flag this

// ✅ Explicit origins:
.allowedOrigins("https://app.example.com", "https://admin.example.com")
.allowedMethods("GET", "POST", "PUT", "DELETE")
.allowedHeaders("Authorization", "Content-Type")

// RSPEC-4507: Don't expose stack traces to clients
// ❌ Bad: return exception.getMessage() directly to API client
// ✅ Good: log internally, return generic message to client
@ExceptionHandler(Exception.class)
public ResponseEntity<ErrorResponse> handleGenericException(Exception ex) {
    log.error("Unexpected error", ex);    // log stack trace server-side
    return ResponseEntity.status(500).body(
        ErrorResponse.of("An unexpected error occurred") // generic to client
    );
}
```

---

### 🔧 CODE SMELL RULES

#### S1135 — Track uses of "TODO" tags
```java
// ❌ Sonar flags all TODO comments
// TODO: implement this later

// ✅ Fix: implement it, or create a ticket and reference it
// Tracked in JIRA-123: https://jira.company.com/browse/JIRA-123
// Or just implement the TODO before merging
```

#### S1192 — String literals should not be duplicated
```java
// ❌ Same string literal in 3+ places
if (role.equals("ADMIN")) { ... }
log.info("Role: ADMIN");
throw new Exception("Not an ADMIN");

// ✅ Fix: extract constant
public static final String ROLE_ADMIN = "ADMIN";

if (role.equals(ROLE_ADMIN)) { ... }
log.info("Role: {}", ROLE_ADMIN);
throw new Exception("Not an " + ROLE_ADMIN);

// Or Spring Security enum:
// hasRole("ADMIN") → Spring prepends ROLE_ automatically
```

#### S1066 — Collapsible "if" statements should be merged
```java
// ❌ Sonar flags: nested if that can be merged
if (user != null) {
    if (user.isActive()) {
        // ...
    }
}

// ✅ Fix: merge with &&
if (user != null && user.isActive()) {
    // ...
}
```

#### S1874 — Deprecated code should not be used
```java
// ❌ Sonar flags usage of @Deprecated APIs
Date date = new Date(year, month, day);   // Date(int,int,int) is deprecated!
new Thread(runnable).start();             // might be deprecated context

// ✅ Fix: use modern equivalents
LocalDate date = LocalDate.of(year, month + 1, day);
Thread.ofVirtual().start(runnable);      // Java 21
```

#### S1168 — Empty arrays and collections should be returned instead of null
```java
// ❌ Sonar flags: returning null for collections
public List<User> getUsers() {
    if (noData) return null; // caller must null-check!
}

// ✅ Fix: empty collection
public List<User> getUsers() {
    if (noData) return Collections.emptyList();
}
```

#### S2325 — "private" methods that don't access instance data should be "static"
```java
// ❌ Code smell: private method doesn't use 'this'
private String formatName(String first, String last) {
    return first + " " + last; // no instance data used
}

// ✅ Fix: make it static
private static String formatName(String first, String last) {
    return first + " " + last;
}
```

#### S112 — Generic exceptions should never be thrown
```java
// ❌ Bad: too generic
throw new Exception("Something went wrong");         // AVOID
throw new RuntimeException("Database error", e);    // better but can be better

// ✅ Fix: specific exception
throw new DatabaseException("Failed to save user", e);
throw new ResourceNotFoundException("User", userId);
throw new ValidationException("Email format invalid");
```

#### S106 — Standard outputs should not be used directly to log anything
```java
// ❌ Sonar flags: System.out / System.err
System.out.println("Processing order: " + orderId);
System.err.println("Error: " + e.getMessage());

// ✅ Fix: use SLF4J
@Slf4j // Lombok
public class OrderService {
    public void processOrder(String orderId) {
        log.info("Processing order: {}", orderId);  // NOT System.out!
        log.error("Error processing: {}", orderId, e);
    }
}
```

#### S2095 — Resources should be closed
```java
// ❌ Sonar detects unclosed resource
Connection conn = dataSource.getConnection();
// ... use conn ... (if exception, conn never closed → connection leak!)

// ✅ Fix: try-with-resources
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    // auto-closed
}
```

---

## 4. COVERAGE — ĐẠT ≥ 80% (JaCoCo)

### Maven Setup

```xml
<!-- pom.xml -->
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.12</version>
    <executions>
        <!-- Prepare agent BEFORE tests -->
        <execution>
            <id>prepare-agent</id>
            <goals><goal>prepare-agent</goal></goals>
        </execution>
        <!-- Generate report AFTER tests -->
        <execution>
            <id>report</id>
            <phase>verify</phase>
            <goals><goal>report</goal></goals>
        </execution>
        <!-- Enforce minimum coverage -->
        <execution>
            <id>check</id>
            <goals><goal>check</goal></goals>
            <configuration>
                <rules>
                    <rule>
                        <element>BUNDLE</element>
                        <limits>
                            <limit>
                                <counter>LINE</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.80</minimum> <!-- 80% -->
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### Exclude Từ Coverage (Hợp lệ)

```xml
<!-- application.yml hoặc sonar-project.properties -->
sonar.coverage.exclusions=\
  **/config/**,\
  **/dto/**,\
  **/entity/**,\
  **/*Application.java,\
  **/exception/**,\
  **/mapper/**

<!-- Hoặc Java annotation để exclude class cụ thể -->
```

```java
// Exclude bằng annotation:
@lombok.Generated  // Lombok-generated code tự động excluded
public class MyDTO { ... }

// Hoặc dùng @ExcludeFromJacocoGeneratedReport (custom annotation):
@ExcludeFromJacocoGeneratedReport
public class SomeConfig { ... }
```

### Chiến lược tăng Coverage

```
Tăng coverage từ 60% → 80%:

1. Test Service layer đầu tiên (most impact):
   - happy path (1 test)
   - validation errors (multiple tests)
   - not found cases
   - authorization failures

2. Test Controller layer:
   - happy path với MockMvc
   - 401 Unauthorized
   - 403 Forbidden
   - 400 Validation error

3. Đừng test (không cần):
   - Getter/Setter (Lombok generated → auto excluded)
   - Equals/HashCode (Lombok generated)
   - @Entity classes
   - @Configuration classes (hard to test, exclude)
   - main() method

4. Parameterized tests (test nhiều cases):
@ParameterizedTest
@ValueSource(strings = {"", " ", "  "})       // test blank inputs
void createItem_WithBlankName_ShouldFail(String name) { ... }

@ParameterizedTest
@CsvSource({"1,100", "2,200", "3,300"})       // test multiple combos
void calculateTotal_ShouldBeCorrect(int qty, int expected) { ... }
```

---

## 5. DUPLICATION — ĐẠT ≤ 3%

### Detect Duplication

```bash
# SonarQube tự detect, nhưng có thể dùng CPD (Copy Paste Detector):
mvn sonar:sonar  # Sonar sẽ report duplication

# Threshold: default là 10 token lines duplicated = "duplicate block"
```

### Fix Duplication Patterns

```java
// ❌ Duplication: same validation logic in multiple places
// UserController:
if (request.getName() == null || request.getName().isBlank()) {
    throw new ValidationException("Name required");
}

// ProductController (same code!):
if (request.getName() == null || request.getName().isBlank()) {
    throw new ValidationException("Name required");
}

// ✅ Fix 1: Bean Validation (eliminate validation code entirely)
public class CreateUserRequest {
    @NotBlank(message = "Name is required")
    private String name;  // validation annotation, no imperative code
}

// ✅ Fix 2: Utility method
public class ValidationUtils {
    public static void requireNotBlank(String value, String fieldName) {
        if (value == null || value.isBlank()) {
            throw new ValidationException(fieldName + " is required");
        }
    }
}

// ✅ Fix 3: Extract to base class / abstract method
public abstract class BaseController {
    protected void validateName(String name) {
        if (name == null || name.isBlank())
            throw new ValidationException("Name required");
    }
}

// ❌ Duplication: similar repository query in 3 services
userRepository.findAll(PageRequest.of(page, size, Sort.by("createdAt").descending()));
productRepository.findAll(PageRequest.of(page, size, Sort.by("createdAt").descending()));
orderRepository.findAll(PageRequest.of(page, size, Sort.by("createdAt").descending()));

// ✅ Fix: utility method
public class PageUtils {
    public static Pageable defaultPage(int page, int size) {
        return PageRequest.of(page, size, Sort.by("createdAt").descending());
    }
}
// Usage: repository.findAll(PageUtils.defaultPage(page, size));
```

---

## 6. SONARQUBE INTEGRATION

### Maven Plugin

```xml
<!-- pom.xml -->
<plugin>
    <groupId>org.sonarsource.scanner.maven</groupId>
    <artifactId>sonar-maven-plugin</artifactId>
    <version>4.0.0.4121</version>
</plugin>
```

```bash
# Run SonarQube analysis:
mvn clean verify sonar:sonar \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=${SONAR_TOKEN} \
  -Dsonar.projectKey=my-project \
  -Dsonar.projectName="My Project"

# Must run 'verify' first to generate JaCoCo reports!
# 'test' is not enough — need 'verify' for jacoco:check
```

### application.yml / sonar-project.properties

```properties
# sonar-project.properties (root of project)
sonar.projectKey=com.company:my-service
sonar.projectName=My Service
sonar.projectVersion=1.0.0

# Source + Test paths
sonar.sources=src/main/java
sonar.tests=src/test/java
sonar.java.binaries=target/classes

# JaCoCo report
sonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml

# Exclusions (adjust to your project)
sonar.coverage.exclusions=\
  **/config/**,\
  **/dto/**,\
  **/entity/**,\
  **/*Application.java,\
  **/constant/**,\
  **/exception/*Exception.java

sonar.cpd.exclusions=**/dto/**,**/entity/**
```

### CI/CD Integration (GitHub Actions)

```yaml
# .github/workflows/sonar.yml
name: SonarQube Analysis

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  sonar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Full history for blame info

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: maven

      - name: Build + Test + Sonar
        run: |
          mvn clean verify sonar:sonar \
            -Dsonar.host.url=${{ secrets.SONAR_HOST_URL }} \
            -Dsonar.token=${{ secrets.SONAR_TOKEN }} \
            -Dsonar.pullrequest.key=${{ github.event.pull_request.number }} \
            -Dsonar.pullrequest.branch=${{ github.head_ref }} \
            -Dsonar.pullrequest.base=${{ github.base_ref }}

      - name: Check Quality Gate
        uses: sonarsource/sonarqube-quality-gate-action@master
        timeout-minutes: 5
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
```

### Docker Compose (Local SonarQube)

```yaml
# docker-compose.sonar.yml
version: '3.9'
services:
  sonarqube:
    image: sonarqube:community
    ports:
      - "9000:9000"
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://sonar-db:5432/sonarqube
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonar
    depends_on:
      - sonar-db
    volumes:
      - sonar_data:/opt/sonarqube/data
      - sonar_logs:/opt/sonarqube/logs

  sonar-db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar
      POSTGRES_DB: sonarqube
    volumes:
      - sonar_db:/var/lib/postgresql/data

volumes:
  sonar_data:
  sonar_logs:
  sonar_db:
```

```bash
# Start SonarQube locally:
docker compose -f docker-compose.sonar.yml up -d

# Wait ~2 minutes, then:
# Open: http://localhost:9000
# Default login: admin / admin (change immediately)
# Create project → Get token → Run mvn command
```

---

## 7. SONARLINT (IDE - Real-time)

```
SonarLint = SonarQube in your IDE (free, same rules)
Install: IntelliJ IDEA → Plugins → "SonarLint"

Features:
  ✓ Highlights issues as you type
  ✓ Quick fixes for common issues
  ✓ Rule explanation in panel
  ✓ Connected Mode: sync rules from SonarQube server

Connected Mode setup (IntelliJ):
  1. Settings → Tools → SonarLint
  2. Add SonarQube server connection
  3. Bind project to SonarQube project
  → Same rules as CI pipeline!
```

---

## 8. ANNOTATION SUPPRESSIONS (Use Sparingly)

```java
// SonarQube issue suppression (last resort)
// Use only when: false positive, or intentionally written that way

// Suppress ONE rule:
@SuppressWarnings("java:S2142")  // rule ID from SonarQube
public void runTask() {
    try {
        process();
    } catch (InterruptedException e) {
        // intentionally ignoring interrupt in this context
        log.warn("Task interrupted, continuing...");
    }
}

// Suppress with comment (NOSONAR):
String query = "SELECT * FROM " + tableName; // NOSONAR - tableName is validated enum

// Suppress in pom.xml (exclusion patterns):
sonar.issue.ignore.multicriteria=e1
sonar.issue.ignore.multicriteria.e1.ruleKey=java:S106
sonar.issue.ignore.multicriteria.e1.resourceKey=**/LegacyClass.java
```

---

## 9. SONARQUBE METRIC TARGETS

```
Target metrics cho production-grade Java project:

┌─────────────────────────┬──────────┬──────────┬──────────┐
│ Metric                  │ Minimum  │ Good     │ Excellent│
├─────────────────────────┼──────────┼──────────┼──────────┤
│ Coverage                │ 70%      │ 80%      │ 90%+     │
│ Duplication             │ < 5%     │ < 3%     │ < 1%     │
│ New Bugs                │ 0        │ 0        │ 0        │
│ New Vulnerabilities     │ 0        │ 0        │ 0        │
│ Security Hotspots       │ Reviewed │ Reviewed │ Reviewed │
│ Technical Debt Ratio    │ < 10%    │ < 5%     │ < 2%     │
│ Reliability Rating      │ B        │ A        │ A        │
│ Security Rating         │ B        │ A        │ A        │
│ Maintainability Rating  │ B        │ A        │ A        │
└─────────────────────────┴──────────┴──────────┴──────────┘

Ratings:
  A: 0 Bugs / 0 Vulnerabilities
  B: At least 1 Minor Bug/Vulnerability
  C: At least 1 Major Bug/Vulnerability
  D: At least 1 Critical Bug/Vulnerability
  E: At least 1 Blocker Bug/Vulnerability
```

---

## 10. QUICK FIX CHEATSHEET

```
Sonar Issue                        → Fix
──────────────────────────────────────────────────────────────
System.out.println                 → @Slf4j + log.info()
Null pointer dereference           → Optional.ofNullable() + orElseThrow
Generic exception thrown           → Create specific Exception class
Unused variable                    → Delete it
Cognitive complexity > 15          → Extract private methods
String literal duplicated          → Extract constant / use annotation
catch (InterruptedException e) {}  → Thread.currentThread().interrupt()
Resource not closed                → try-with-resources
SQL concatenation                  → PreparedStatement / JPA @Query
Random() for security              → SecureRandom
Weak cipher (DES, ECB)             → AES/GCM/NoPadding
TODO comment                       → Implement it or create ticket
Collapsible if                     → Merge with &&
Return null for collection         → Return Collections.emptyList()
Private non-static utility method  → Make static
Empty catch block                  → Handle or rethrow
```

---

## 11. PRE-COMMIT SONAR CHECK

```bash
#!/bin/bash
# scripts/sonar-check.sh
# Run before commit to catch issues early

echo "🔍 Running SonarLint check..."

# Option 1: SonarLint CLI (if installed)
sonarlint analyze --rule-key java:S106,java:S2259,java:S1192 \
  src/main/java/**/*.java

# Option 2: Maven with quality gate
mvn clean verify -q
if [ $? -ne 0 ]; then
    echo "❌ Build/tests failed"
    exit 1
fi

mvn sonar:sonar \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=${SONAR_TOKEN} \
  -q

echo "✅ Sonar check complete. Check http://localhost:9000 for results"
```
