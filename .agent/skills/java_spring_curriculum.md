---
name: java_spring_curriculum
description: |
  Curated Java + Spring learning path (7 chapters, Beginner → Advanced).
  Source: https://github.com/simantaturja/Learn-Java-Spring
---

# Java + Spring Curriculum (7 Chapters)

> Source: https://github.com/simantaturja/Learn-Java-Spring

---

## CHAPTER 1: JAVA FUNDAMENTALS

### Primitives
```java
byte(8), short(16), int(32), long(64L), float(32f), double(64), char('A'), boolean
int num = 1_000_000;   // underscores OK (Java 7+)
Integer a = 127; Integer b = 127; // a==b true (cached pool)
Integer c = 128; Integer d = 128; // c==d FALSE! use .equals()
```

### OOP 4 Pillars
```java
// ENCAPSULATION: private fields + public methods
// INHERITANCE: extends (single), implements (multiple interfaces)
// POLYMORPHISM: same method, different behavior at runtime
// ABSTRACTION: interface/abstract class hides implementation

// Composition over Inheritance (prefer):
public class OrderService {
    private final PaymentGateway gateway;  // HAS-A (not IS-A)
    private final NotificationService notifier;
}
```

### Strings (Immutable!)
```java
String s = "hello";
s.concat(" world"); // returns NEW string, s unchanged
"".isBlank();       // true (Java 11+)
"  hi  ".strip();   // "hi" (Unicode-aware, Java 11+)
String.join(", ", "a","b","c"); // "a, b, c"
"abc".repeat(3);    // "abcabcabc" (Java 11+)
```

### Exception Best Practices
```java
// Checked: IOException (must declare/catch) - recoverable
// Unchecked: RuntimeException (NullPointer, IllegalArgument) - programming errors
try (var conn = ds.getConnection()) {  // auto-close with try-with-resources
} catch (IOException | SQLException e) { // multi-catch
    throw new AppException("DB error", e); // always chain root cause!
}
// NEVER: catch(Exception e) {} // swallowing exceptions
```

---

## CHAPTER 2: INTERMEDIATE JAVA

### Collections Big-O
```
ArrayList:  get O(1),  add O(1)*, remove O(n), contains O(n)
LinkedList: get O(n),  add O(1),  remove O(1)** - slow random access
HashSet:    add O(1),  remove O(1), contains O(1) - unordered
TreeSet:    all O(log n) - sorted
HashMap:    get/put/remove O(1) - unordered
TreeMap:    all O(log n) - sorted by key
ConcurrentHashMap: thread-safe HashMap alternative
```

### Stream API
```java
// filter → map → collect (most common pipeline)
List<String> result = names.stream()
    .filter(n -> n.length() > 3)
    .map(String::toUpperCase)
    .sorted()
    .collect(Collectors.toList());

// groupingBy:
Map<String, Long> byCity = users.stream()
    .collect(Collectors.groupingBy(User::getCity, Collectors.counting()));

// flatMap (flatten nested):
List<String> flat = nested.stream().flatMap(Collection::stream).toList();

// Reduce:
int sum = numbers.stream().reduce(0, Integer::sum);

// anyMatch / allMatch / findFirst:
boolean hasAdmin = users.stream().anyMatch(User::isAdmin);
Optional<User> first = users.stream().filter(User::isActive).findFirst();
```

### Optional (Avoid NPE)
```java
Optional<User> opt = repo.findById(id);
User user = opt.orElseThrow(() -> new NotFoundException("User", id)); // most common
String name = opt.map(User::getName).orElse("Unknown");
opt.ifPresent(u -> log.info("Found: {}", u.getName()));
```

---

## CHAPTER 3: ADVANCED JAVA

### CompletableFuture (Async)
```java
CompletableFuture<UserProfile> profile = CompletableFuture
    .supplyAsync(() -> userService.findById(id))      // async start
    .thenApply(user -> enrichWithProfile(user))        // transform
    .thenCompose(user -> loadPermissions(user))        // chain async op
    .exceptionally(ex -> UserProfile.anonymous());     // error recovery

// Combine:
CompletableFuture<String> combined = user.thenCombine(orders,
    (u, o) -> u.getName() + " has " + o.size() + " orders");

// Wait for all:
CompletableFuture.allOf(userFuture, orderFuture).join();
```

### Virtual Threads (Java 21)
```java
// Create:
Thread.ofVirtual().start(() -> doWork());

// With executor:
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 100_000; i++) executor.submit(() -> processRequest());
}
// Spring Boot 3.2+: spring.threads.virtual.enabled=true
```

---

## CHAPTER 4: BUILD TOOLS (MAVEN)
```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.0</version>
</parent>
<properties>
    <java.version>21</java.version>
</properties>
```
```bash
mvn clean package           # build JAR
mvn spring-boot:run         # run locally
mvn test                    # run tests
mvn dependency:tree         # show dep tree
mvn -DskipTests package     # skip tests
```

---

## CHAPTER 5: CLEAN CODE & DESIGN PATTERNS

### SOLID
```
S: Single Responsibility - one class, one job
O: Open/Closed - extend without modifying existing code (use interfaces)
L: Liskov Substitution - subclass must be usable as superclass
I: Interface Segregation - many small interfaces > one big interface
D: Dependency Inversion - depend on abstractions, not concretions
```

### Key Patterns (Spring)
```java
// Strategy (inject Map of strategies):
@Service public class PaymentService {
    private final Map<String, PaymentProcessor> processors; // Spring injects
    public PaymentResult pay(String method, Payment payment) {
        return processors.get(method).process(payment);
    }
}

// Observer (Spring Events):
eventPublisher.publishEvent(new OrderCreatedEvent(order));
@EventListener @Async
public void onOrderCreated(OrderCreatedEvent e) { notifyCustomer(e.getOrder()); }

// Builder (Lombok @Builder):
Order order = Order.builder().customerId("c1").items(items).build();

// Decorator (wrapping beans):
public class LoggingPaymentProcessor implements PaymentProcessor {
    private final PaymentProcessor delegate;
    public PaymentResult process(Payment p) {
        log.info("Processing: {}", p.getId());
        return delegate.process(p);
    }
}
```

### Uncle Bob Clean Code Rules
```
Functions:  do ONE thing, < 20 lines, max 3 params
Naming:     descriptive nouns for classes, verbs for methods
Comments:   comment WHY not WHAT; self-documenting code is best
DRY:        Don't Repeat Yourself
KISS:       Keep It Simple, Stupid
YAGNI:      You Aren't Gonna Need It
Law of Demeter: a.doSomething() not a.getB().getC().doSomething()
```

---

## CHAPTER 6: SPRING FRAMEWORK & SPRING BOOT

### Spring Core
```java
// Stereotypes:
@Service    // business logic
@Repository // data access (+ exception translation)
@Component  // generic
@RestController // = @Controller + @ResponseBody

// DI - always constructor injection:
@Service @RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository; // final + constructor
    private final PaymentService paymentService;
}

// Profiles:
@Profile("prod") // only active in prod profile
@ConditionalOnProperty(name = "feature.cache", havingValue = "true")
```

### Spring Data JPA
```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
    Page<User> findByStatus(UserStatus status, Pageable pageable);
    boolean existsByEmail(String email);

    @Query("SELECT u FROM User u WHERE u.active = true AND u.role = :role")
    List<User> findActiveByRole(@Param("role") Role role);
}

// Entity:
@Entity @Table(name = "users")
@Data @Builder @NoArgsConstructor @AllArgsConstructor
public class User {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String email;

    @Enumerated(EnumType.STRING)
    private UserStatus status;

    @CreationTimestamp
    @Column(updatable = false)
    private LocalDateTime createdAt;
}
```

### Spring Security (JWT)
```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    return http
        .csrf(CsrfConfigurer::disable)
        .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/auth/**", "/actuator/health").permitAll()
            .requestMatchers("/api/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated()
        )
        .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
        .build();
}

// Method security:
@PreAuthorize("hasRole('ADMIN') or #userId == authentication.principal.id")
public UserDTO updateUser(Long userId, UpdateUserRequest request) { ... }
```

### Testing Pyramid
```java
// Unit Test (70%): mock dependencies, fast
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    @Mock UserRepository repository;
    @InjectMocks UserServiceImpl service;

    @Test void findById_WhenExists_ShouldReturn() {
        when(repository.findById(1L)).thenReturn(Optional.of(new User()));
        assertThat(service.findById(1L)).isNotNull();
    }
}

// Integration Test (20%): real Spring context
@SpringBootTest @AutoConfigureMockMvc @Transactional
class UserControllerIntegrationTest {
    @Autowired MockMvc mockMvc;

    @Test void getUser_ShouldReturn200() throws Exception {
        mockMvc.perform(get("/api/users/1"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.email").exists());
    }
}
```

---

## KEY RESOURCES (from the repo)
| Topic | Link |
|-------|------|
| Java OOP | https://www.baeldung.com/java-oop |
| Collections | https://www.baeldung.com/java-collections-complexity |
| Stream API | https://www.baeldung.com/java-8-streams |
| Optional | https://www.baeldung.com/java-optional |
| Exceptions | https://www.baeldung.com/java-exceptions |
| HashMap | https://www.baeldung.com/java-hashmap-advanced |
| Spring Data | https://www.baeldung.com/spring-data-jpa-query |
| Design Patterns | https://refactoring.guru/design-patterns/java |
