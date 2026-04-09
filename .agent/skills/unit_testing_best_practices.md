---
name: unit_testing_best_practices
description: |
  Hướng dẫn đầy đủ về Unit Testing cho Java/Spring Boot.
  Covers: F.I.R.S.T principles, Test Pyramid, Test Doubles, JUnit 5, Mockito,
  AssertJ, BDDMockito, Spring Test Slice (@WebMvcTest, @DataJpaTest),
  Testcontainers, TDD, naming conventions, anti-patterns.
  Sources: JUnit 5 docs, Baeldung, dev.to, rieckpil.de
---

# Unit Testing Best Practices (Java/Spring Boot)

> Tech Stack: JUnit 5 + Mockito + AssertJ + Spring Boot 3.x + Testcontainers  
> Sources: junit.org + Baeldung + dev.to

---

## PART 1: FOUNDATIONS

### 1.1 F.I.R.S.T Principles (Đặc điểm của good unit test)

```
F — Fast
    Tests phải chạy trong milliseconds, không phải seconds.
    Nếu test chạy chậm → developer sẽ không chạy thường xuyên.
    Rule: Unit test < 100ms. Integration test < 10s.

I — Independent / Isolated
    Mỗi test không phụ thuộc vào test khác.
    Chạy theo bất kỳ thứ tự nào cũng cho cùng kết quả.
    Không share state giữa tests.

R — Repeatable
    Same test → same result mọi lúc, mọi môi trường.
    Không phụ thuộc: system clock, random numbers, external APIs, file system.
    Mock tất cả external dependencies.

S — Self-Validating
    Pass or Fail rõ ràng, không đọc log để biết kết quả.
    Dùng assertions, không dùng System.out.println.

T — Timely (Thorough)
    Viết test TRƯỚC hoặc CÙNG LÚC với production code (TDD).
    Hoặc ít nhất: ngay sau khi code xong, chưa làm thứ khác.
```

### 1.2 Test Pyramid

```
                    /\
                   /  \
                  / E2E \        5-10%  → Slow, brittle, expensive
                 /  Tests \             → Selenium, RestAssured, Playwright
                /──────────\
               / Integration \  15-20% → Medium speed
              /    Tests      \         → @SpringBootTest, Testcontainers
             /─────────────────\
            /    Unit Tests     \ 70-80% → Fast, isolated, cheap
           /____________________\        → JUnit + Mockito, no Spring context

Rule: More tests at the bottom (fast, cheap) → fewer at the top (slow, expensive)
Anti-pattern: Ice Cream Cone (too many E2E, too few unit tests)
```

### 1.3 Test Doubles (Vocabulary - Biết để nói chuyện đúng)

```
Test Double = bất kỳ object nào thay thế real dependency trong test

TYPE        WHAT IT DOES                            MOCKITO EQUIVALENT
──────────────────────────────────────────────────────────────────────
Dummy       Object passed but never used            new Object(), null
Stub        Returns pre-defined responses           @Mock + when().thenReturn()
Mock        Verifies interactions (calls)           @Mock + verify()
Spy         Wraps real object, tracks calls         @Spy
Fake        Simplified working implementation       InMemoryRepository, H2 DB

In practice (Mockito):
  @Mock → creates a stub AND mock (verify + stub)
  @Spy  → uses real object but can stub specific methods
```

---

## PART 2: JUNIT 5 CORE

### 2.1 Lifecycle Annotations

```java
@BeforeAll    // static method, runs ONCE before all tests in class
@BeforeEach   // runs before EACH test method
@AfterEach    // runs after EACH test method
@AfterAll     // static method, runs ONCE after all tests

@Test         // marks a test method
@DisplayName("Human readable test name")  // appears in reports
@Disabled("reason why disabled")          // skip test
@Tag("slow")  // categorize tests, run by tag

// Lifecycle order:
// @BeforeAll → [@BeforeEach → @Test → @AfterEach] → @AfterAll
```

```java
@ExtendWith(MockitoExtension.class)  // for Mockito integration
class OrderServiceTest {

    @BeforeAll
    static void setupAll() {
        // Expensive setup done ONCE: DB connections, test data loading
    }

    @BeforeEach
    void setUp() {
        // Reset state before EACH test
        // Don't share mutable state between tests!
    }

    @AfterEach
    void tearDown() {
        // Cleanup after each test
    }
}
```

### 2.2 Assertions (JUnit 5 built-in)

```java
import static org.junit.jupiter.api.Assertions.*;

// Basic:
assertEquals(expected, actual);
assertEquals(expected, actual, "failure message");
assertNotEquals(unexpected, actual);
assertTrue(condition);
assertFalse(condition);
assertNull(value);
assertNotNull(value);

// Arrays & Collections:
assertArrayEquals(expectedArr, actualArr);

// Exceptions:
assertThrows(NullPointerException.class, () -> method(null));

Exception ex = assertThrows(BusinessException.class, () -> {
    service.createOrder(invalidRequest);
});
assertEquals("Order total must be positive", ex.getMessage());

// Multiple assertions (all run, report all failures):
assertAll("user properties",
    () -> assertEquals("John", user.getName()),
    () -> assertEquals("john@email.com", user.getEmail()),
    () -> assertTrue(user.isActive())
);

// Timeout:
assertTimeout(Duration.ofMillis(100), () -> service.process(data));

// Not recommended (prefer AssertJ):
// JUnit assertions are OK but AssertJ is more readable
```

### 2.3 Parameterized Tests

```java
// Test same logic with multiple inputs → DRY in tests!
@ParameterizedTest
@ValueSource(strings = {"", "  ", "\t", "\n"})
void createUser_WithBlankName_ShouldFail(String name) {
    assertThrows(ValidationException.class,
        () -> service.createUser(new CreateUserRequest(name, "email@test.com")));
}

@ParameterizedTest
@ValueSource(ints = {-1, 0, -100})
void createOrder_WithNegativeAmount_ShouldFail(int amount) {
    assertThrows(ValidationException.class,
        () -> service.createOrder(new CreateOrderRequest(amount)));
}

// CSV source (multiple parameters):
@ParameterizedTest
@CsvSource({
    "John,  john@email.com, true",
    "Jane,  jane@email.com, true",
    "Admin, admin@company.com, false"    // not customer
})
void findUser_ShouldReturnCorrectStatus(String name, String email, boolean isCustomer) {
    User user = new User(name, email, isCustomer);
    assertEquals(isCustomer, userService.isCustomer(user));
}

// CSV from file source:
@ParameterizedTest
@CsvFileSource(resources = "/test-data/users.csv", numLinesToSkip = 1) // skip header
void findAllUsers_FromCsv(String name, String email) { ... }

// Enum source:
@ParameterizedTest
@EnumSource(OrderStatus.class)
void order_AllStatuses_ShouldBeHandled(OrderStatus status) { ... }

// Enum source (only some values):
@ParameterizedTest
@EnumSource(value = OrderStatus.class, names = {"PENDING", "PROCESSING"})
void order_InProgressStatuses(OrderStatus status) { ... }

// MethodSource (complex objects):
@ParameterizedTest
@MethodSource("provideInvalidRequests")
void createOrder_InvalidRequests_ShouldFail(CreateOrderRequest request, String expectedMessage) {
    Exception ex = assertThrows(ValidationException.class, () -> service.createOrder(request));
    assertThat(ex.getMessage()).contains(expectedMessage);
}

static Stream<Arguments> provideInvalidRequests() {
    return Stream.of(
        Arguments.of(new CreateOrderRequest(null, 100), "Customer ID required"),
        Arguments.of(new CreateOrderRequest("c1", -1), "Amount must be positive"),
        Arguments.of(new CreateOrderRequest("c1", 0), "Amount must be positive")
    );
}
```

### 2.4 Nested Tests (Organize by scenario)

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Nested
    @DisplayName("Given order creation")
    class CreateOrder {

        @Test
        @DisplayName("should succeed when customer exists and has balance")
        void shouldSucceed_WhenValid() { ... }

        @Test
        @DisplayName("should fail when customer not found")
        void shouldFail_WhenCustomerNotFound() { ... }

        @Nested
        @DisplayName("And payment fails")
        class PaymentFailure {

            @Test
            @DisplayName("should rollback inventory reservation")
            void shouldRollbackInventory() { ... }
        }
    }

    @Nested
    @DisplayName("Given order cancellation")
    class CancelOrder {
        @Test
        void shouldSucceed_WhenOrderIsPending() { ... }
        @Test
        void shouldFail_WhenOrderIsShipped() { ... }
    }
}
```

---

## PART 3: ASSERTJ (Fluent Assertions — PREFER OVER JUNIT)

```java
import static org.assertj.core.api.Assertions.*;

// Primitive + String:
assertThat(actual).isEqualTo(expected);
assertThat(name).isNotNull().isNotBlank().startsWith("John").hasSize(4);
assertThat(price).isPositive().isGreaterThan(BigDecimal.ZERO).isLessThan(new BigDecimal("1000"));

// Collections:
assertThat(list).isNotEmpty().hasSize(3).contains("Alice", "Bob").doesNotContain("Charlie");
assertThat(list).extracting(User::getName).containsExactlyInAnyOrder("Alice", "Bob", "Charlie");
assertThat(list).filteredOn(User::isActive).hasSize(2);
assertThat(list).allSatisfy(user -> assertThat(user.getEmail()).contains("@"));
assertThat(list).anySatisfy(user -> assertThat(user.getName()).isEqualTo("Admin"));
assertThat(list).noneMatch(User::isDeleted);

// Maps:
assertThat(map).containsKey("name").containsEntry("age", 30).hasSize(2);

// Optional:
assertThat(optional).isPresent().contains(expectedValue);
assertThat(optional).isEmpty();

// Exceptions:
assertThatThrownBy(() -> service.findById(-1L))
    .isInstanceOf(IllegalArgumentException.class)
    .hasMessage("ID must be positive")
    .hasMessageContaining("positive");

assertThatNoException().isThrownBy(() -> service.findById(1L));

// Objects (field-by-field comparison):
assertThat(actualUser)
    .usingRecursiveComparison()
    .ignoringFields("id", "createdAt", "updatedAt") // ignore generated fields
    .isEqualTo(expectedUser);

// Soft assertions (report ALL failures):
SoftAssertions.assertSoftly(softly -> {
    softly.assertThat(user.getName()).isEqualTo("John");
    softly.assertThat(user.getEmail()).isEqualTo("john@email.com");
    softly.assertThat(user.isActive()).isTrue();
    // ALL assertions run, all failures reported together
});
```

---

## PART 4: MOCKITO

### 4.1 Setup & Annotations

```java
// Option 1: @ExtendWith (preferred, no Spring context needed)
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock OrderRepository orderRepository;
    @Mock PaymentService paymentService;
    @Mock ApplicationEventPublisher eventPublisher;
    @InjectMocks OrderServiceImpl orderService; // injects all @Mocks above

    // ⚠️ @InjectMocks uses constructor injection first,
    //    then field injection, then setter injection
}

// Option 2: Manual (when @InjectMocks doesn't work)
@BeforeEach
void setUp() {
    orderRepository = Mockito.mock(OrderRepository.class);
    orderService = new OrderServiceImpl(orderRepository, paymentService);
}
```

### 4.2 Stubbing (Defining Mock Behavior)

```java
// Return value:
when(userRepository.findById(1L)).thenReturn(Optional.of(user));
when(userRepository.findById(anyLong())).thenReturn(Optional.empty());

// Return different values on consecutive calls:
when(repository.findAll())
    .thenReturn(List.of())               // first call → empty
    .thenReturn(List.of(user1, user2));  // second call → has users

// Throw exception:
when(paymentService.charge(any()))
    .thenThrow(new PaymentException("Card declined"));

// Do nothing (void methods):
doNothing().when(notificationService).sendEmail(anyString(), anyString());

// Answer (dynamic response):
when(mapper.toEntity(any())).thenAnswer(invocation -> {
    CreateUserRequest req = invocation.getArgument(0);
    return User.builder().name(req.getName()).email(req.getEmail()).build();
});

// Argument Matchers:
any()                    // any object (including null)
any(User.class)          // any User instance
anyLong()               // any long
anyString()             // any string
eq(specificValue)        // exact match
isNull()                // null
isNotNull()             // not null
argThat(u -> u.getName().startsWith("J")) // custom predicate

// ⚠️ IMPORTANT: if ANY argument uses matcher, ALL must use matchers!
// ✅ when(repo.findByNameAndAge(eq("John"), eq(30)))
// ❌ when(repo.findByNameAndAge("John", anyInt()))  ← WRONG!
```

### 4.3 Verification

```java
// Basic verify:
verify(userRepository).save(any(User.class));      // called exactly once
verify(userRepository, times(2)).findById(anyLong()); // called twice
verify(userRepository, never()).delete(any());     // never called
verify(userRepository, atLeast(1)).findById(any()); // at least once
verify(userRepository, atMost(3)).findById(any()); // at most 3 times

// Verify with argument capture:
ArgumentCaptor<User> captor = ArgumentCaptor.forClass(User.class);
verify(userRepository).save(captor.capture());
User savedUser = captor.getValue();
assertThat(savedUser.getName()).isEqualTo("John");
assertThat(savedUser.getStatus()).isEqualTo(UserStatus.ACTIVE);

// Verify interaction order:
InOrder inOrder = inOrder(inventoryService, paymentService, notificationService);
inOrder.verify(inventoryService).reserve(any());   // must be called FIRST
inOrder.verify(paymentService).charge(any());      // then payment
inOrder.verify(notificationService).notify(any()); // then notify

// Verify no more interactions:
verifyNoMoreInteractions(userRepository);
verifyNoInteractions(emailService); // never called at all
```

### 4.4 Spy (Partial Mock)

```java
// Spy = real object + ability to stub/verify specific methods
@Spy
private List<String> realList = new ArrayList<>();

// Or:
OrderService spy = Mockito.spy(new OrderServiceImpl(realRepo));

// Stub one method, keep others real:
doReturn(List.of(order1, order2)).when(spy).findPendingOrders();
// Other methods still call real implementation!

// ⚠️ Beware: when(spy.method()) calls real method BEFORE stub!
// Use doReturn() for spy instead of when()
// ✅ doReturn(value).when(spy).method()
// ❌ when(spy.method()).thenReturn(value) → real method called!
```

### 4.5 BDDMockito (Cleaner, BDD-style)

```java
import static org.mockito.BDDMockito.*;
import static org.assertj.core.api.BDDAssertions.*;

// BDDMockito maps AAA to Given/When/Then:
@Test
@DisplayName("createOrder: should publish event on success")
void createOrder_ShouldPublishEvent_OnSuccess() {
    // GIVEN (Arrange)
    CreateOrderRequest request = CreateOrderRequest.builder()
        .customerId("c1").amount(100).build();
    Customer customer = Customer.active("c1");
    given(customerRepository.findById("c1")).willReturn(Optional.of(customer));
    given(paymentService.charge(any())).willReturn(PaymentResult.success("tx1"));

    // WHEN (Act)
    Order result = orderService.createOrder(request);

    // THEN (Assert)
    then(result).isNotNull();
    then(result.getStatus()).isEqualTo(OrderStatus.CONFIRMED);
    then(eventPublisher).should().publishEvent(any(OrderCreatedEvent.class));
    then(customerRepository).should().findById("c1");
    then(customerRepository).shouldHaveNoMoreInteractions();
}
```

---

## PART 5: SPRING BOOT TESTING

### Testing Pyramid in Spring

```
@SpringBootTest (full context)         ← Slowest, most realistic
@WebMvcTest (web layer only)           ← Fast, test controllers
@DataJpaTest (JPA layer only)          ← Fast, test repositories
@JsonTest (JSON serialization)         ← Very fast
@ExtendWith(Mockito) (no Spring)       ← Fastest, pure unit test
```

### 5.1 @WebMvcTest — Controller Layer

```java
// Loads ONLY web layer: @Controller, @ControllerAdvice, @JsonComponent, Filter, WebMvcConfigurer
// Does NOT load: @Service, @Repository (must be mocked)

@WebMvcTest(UserController.class)    // test specific controller
@Import(SecurityConfig.class)         // import security config if needed
class UserControllerTest {

    @Autowired MockMvc mockMvc;
    @MockBean UserService userService; // @MockBean replaces real bean with mock in context
    @Autowired ObjectMapper objectMapper;

    @Test
    @DisplayName("GET /api/users/{id} - should return 200 with user")
    void getUser_WhenExists_ShouldReturn200() throws Exception {
        // Given
        UserDTO dto = UserDTO.builder().id(1L).name("John").email("john@test.com").build();
        given(userService.findById(1L)).willReturn(dto);

        // When + Then
        mockMvc.perform(get("/api/users/1")
                .header("Authorization", "Bearer " + validToken)
                .contentType(MediaType.APPLICATION_JSON))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.status").value(200))
            .andExpect(jsonPath("$.data.id").value(1))
            .andExpect(jsonPath("$.data.name").value("John"))
            .andExpect(jsonPath("$.data.email").value("john@test.com"));

        then(userService).should().findById(1L);
    }

    @Test
    @DisplayName("POST /api/users - should return 400 when name blank")
    void createUser_WithBlankName_ShouldReturn400() throws Exception {
        CreateUserRequest badRequest = new CreateUserRequest("", "email@test.com");

        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(badRequest)))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.error").value("VALIDATION_ERROR"))
            .andExpect(jsonPath("$.details[0]").value(containsString("name")));

        then(userService).shouldHaveNoInteractions(); // service never called!
    }

    @Test
    @DisplayName("DELETE /api/users/{id} - should return 403 when not admin")
    void deleteUser_WithoutAdminRole_ShouldReturn403() throws Exception {
        mockMvc.perform(delete("/api/users/1")
                .with(user("normalUser").roles("USER"))) // Spring Security test support
            .andExpect(status().isForbidden());
    }

    // Pretty print JSON in test output:
    @Test
    void printResponse() throws Exception {
        mockMvc.perform(get("/api/users/1"))
            .andDo(print()); // prints request/response to console
    }
}
```

### 5.2 @DataJpaTest — Repository Layer

```java
// Loads ONLY JPA components: repositories, @Entity, EntityManager
// By default uses in-memory H2 database (auto-configured)
// Rollback after each test (@Transactional by default)

@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE) // use real DB (with Testcontainers)
class UserRepositoryTest {

    @Autowired UserRepository userRepository;
    @Autowired TestEntityManager entityManager; // for setup

    @Test
    @DisplayName("findByEmail should return user when email exists")
    void findByEmail_WhenExists_ShouldReturnUser() {
        // Given: persist test data
        User user = entityManager.persistAndFlush(
            User.builder().name("John").email("john@test.com").status(ACTIVE).build()
        );

        // When
        Optional<User> result = userRepository.findByEmail("john@test.com");

        // Then
        assertThat(result).isPresent();
        assertThat(result.get().getName()).isEqualTo("John");
        assertThat(result.get().getId()).isNotNull();
    }

    @Test
    @DisplayName("findByEmail should return empty when email not exists")
    void findByEmail_WhenNotExists_ShouldReturnEmpty() {
        Optional<User> result = userRepository.findByEmail("nonexistent@test.com");
        assertThat(result).isEmpty();
    }

    @Test
    @DisplayName("findAll paginated should return correct page")
    void findAll_Paginated_ShouldReturnCorrectPage() {
        // Create 15 users
        for (int i = 1; i <= 15; i++) {
            entityManager.persistAndFlush(
                User.builder().name("User" + i).email("user" + i + "@test.com").build()
            );
        }
        entityManager.clear(); // clear first-level cache

        // Request page 0, size 10
        Page<User> page = userRepository.findAll(PageRequest.of(0, 10));
        assertThat(page.getContent()).hasSize(10);
        assertThat(page.getTotalElements()).isEqualTo(15);
        assertThat(page.getTotalPages()).isEqualTo(2);
    }
}
```

### 5.3 @SpringBootTest — Integration Tests

```java
// Loads FULL application context — use sparingly!
// Best for: testing full request flow, security config, cross-bean interaction

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Transactional // rollback after each test
class UserIntegrationTest {

    @Autowired MockMvc mockMvc;               // if MockMvc auto-config
    @LocalServerPort int port;               // for RestTemplate/WebClient
    @Autowired UserRepository userRepository;
    @Autowired ObjectMapper objectMapper;
    @MockBean EmailService emailService;      // mock external services

    @Test
    @WithMockUser(username = "admin", roles = {"ADMIN"}) // mock authenticated user
    void createAndFetchUser_FullFlow() throws Exception {
        // Create user
        CreateUserRequest request = new CreateUserRequest("John", "john@test.com");
        String response = mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andReturn().getResponse().getContentAsString();

        Long userId = JsonPath.read(response, "$.data.id");

        // Fetch user
        mockMvc.perform(get("/api/users/" + userId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.name").value("John"));

        // Verify DB state
        assertThat(userRepository.existsByEmail("john@test.com")).isTrue();
    }
}
```

### 5.4 Testcontainers (Real DB in Tests)

```java
// Replace H2 in-memory with REAL PostgreSQL/MySQL → catch DB-specific issues!

@SpringBootTest
@Testcontainers
@AutoConfigureMockMvc
@Transactional
class OrderIntegrationTest {

    // Singleton pattern: container shared across ALL tests in class
    @Container
    @ServiceConnection  // Spring Boot 3.1+: auto-configures DB connection
    static PostgreSQLContainer<?> postgres =
        new PostgreSQLContainer<>("postgres:15-alpine")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");

    @Autowired MockMvc mockMvc;

    @Test
    void createOrder_ShouldPersistToPostgres() throws Exception {
        // Full test with real PostgreSQL!
    }
}

// BaseIntegrationTest (shared Testcontainer across all test classes):
@SpringBootTest
@Testcontainers
@AutoConfigureMockMvc
@Transactional
public abstract class BaseIntegrationTest {

    @Container
    @ServiceConnection
    static final PostgreSQLContainer<?> POSTGRES =
        new PostgreSQLContainer<>("postgres:15-alpine");

    static {
        POSTGRES.start(); // start once for all test classes
    }
}

// Test class extends base:
class UserIntegrationTest extends BaseIntegrationTest {
    @Test
    void someTest() { ... }
}
class OrderIntegrationTest extends BaseIntegrationTest {
    @Test
    void anotherTest() { ... }
}
// Both use same PostgreSQL container → fast!
```

---

## PART 6: TEST NAMING CONVENTIONS

### 6.1 Naming Patterns

```java
// Pattern 1: methodName_Scenario_ExpectedBehavior (Most common)
void createUser_WithValidData_ShouldReturnUser()
void createUser_WithBlankName_ShouldThrowValidationException()
void createUser_WhenEmailExists_ShouldThrowDuplicateException()
void findById_WhenNotFound_ShouldReturnEmpty()
void deleteUser_WhenNotOwner_ShouldThrowAccessDenied()
void calculateTax_ForPremiumCustomer_ShouldApply20PercentDiscount()

// Pattern 2: should_ExpectedBehavior_When_Scenario (BDD style)
void should_ReturnUser_When_IdIsValid()
void should_ThrowException_When_EmailAlreadyExists()
void should_PublishEvent_When_OrderIsConfirmed()

// Pattern 3: @DisplayName with natural language (most readable)
@Test
@DisplayName("createUser: should throw ValidationException when name is blank")
void test1() { ... }

@Test
@DisplayName("findById: should return empty Optional when user does not exist")
void test2() { ... }

// Rule: Test name should read like a SPECIFICATION
// "When [condition], the method [action] should [expected result]"
```

### 6.2 Test Structure (AAA / Given-When-Then)

```java
@Test
@DisplayName("processPayment: should refund on network error")
void processPayment_OnNetworkError_ShouldRefund() {
    // ── ARRANGE / GIVEN ─────────────────────────────────────────
    Order order = Order.builder()
        .id("ord-1")
        .customerId("cust-1")
        .amount(new BigDecimal("100.00"))
        .build();

    given(paymentGateway.charge(any()))
        .willThrow(new NetworkException("Timeout"));

    // ── ACT / WHEN ──────────────────────────────────────────────
    assertThatThrownBy(() -> paymentService.processPayment(order))
        .isInstanceOf(PaymentFailedException.class)
        .hasMessageContaining("Payment failed");

    // ── ASSERT / THEN ────────────────────────────────────────────
    then(refundService).should().initiateRefund(order.getId());
    then(auditLog).should().log("PAYMENT_FAILED", order.getId());
}

// Separate sections with blank lines or comments for readability
// Keep each section FOCUSED:
//   GIVEN: only setup, no assertions
//   WHEN:  only the method under test
//   THEN:  only assertions and verifications
```

---

## PART 7: TEST COVERAGE STRATEGY

### 7.1 What to Test

```
ALWAYS TEST:
  ✅ Happy path (valid inputs → expected output)
  ✅ Invalid inputs (null, blank, negative, too long/short)
  ✅ Edge cases (empty collections, boundary values, max/min)
  ✅ Authorization failures (user without permission)
  ✅ Not found cases (entity doesn't exist)
  ✅ Exception handling (service throws → controller catches)
  ✅ Business rules (invariants, constraints)
  ✅ Side effects (events published, emails sent, cache invalidated)

CONSIDER TESTING:
  ✓ Concurrent scenarios (if applicable)
  ✓ Timeout behavior
  ✓ Rollback on failure (transactional correctness)

DON'T WASTE TIME TESTING:
  ✗ Getters/Setters (Lombok generated)
  ✗ Simple constructors
  ✗ @Configuration classes (hard to test, low value)
  ✗ main() method
  ✗ DTOs/POJOs without logic
  ✗ Framework code (Spring's @Transactional itself)
  ✗ Third-party library code
```

### 7.2 Coverage Targets

```
Layer               Target    Note
─────────────────────────────────────────────────────────
Service layer       80-90%    Most business logic lives here
Controller layer    70-80%    Happy path + auth + validation
Repository layer    60-70%    Custom queries; skip derived queries
Utility classes     90%+      Pure functions, easy to test
Domain/Entity       50-60%    Only test methods, not getters
Exception handling  70%+      Each exception type → 1 test
```

### 7.3 Mutation Testing (Advanced)

```xml
<!-- pom.xml: run mutation tests to find weak tests -->
<plugin>
    <groupId>org.pitest</groupId>
    <artifactId>pitest-maven</artifactId>
    <version>1.15.0</version>
    <dependencies>
        <dependency>
            <groupId>org.pitest</groupId>
            <artifactId>pitest-junit5-plugin</artifactId>
            <version>1.2.1</version>
        </dependency>
    </dependencies>
</plugin>
```

```bash
mvn test-compile org.pitest:pitest-maven:mutationCoverage
# Opens report: target/pit-reports/index.html
# Mutation score > 70% = tests are meaningful
```

---

## PART 8: COMMON TESTING PATTERNS

### 8.1 Test Fixtures / Object Mothers

```java
// Object Mother: factory methods for test objects (DRY in tests)
public class UserTestFixtures {

    public static User activeUser() {
        return User.builder()
            .id(1L)
            .name("John Doe")
            .email("john@test.com")
            .status(UserStatus.ACTIVE)
            .createdAt(LocalDateTime.now())
            .build();
    }

    public static User deletedUser() {
        return activeUser().toBuilder()
            .status(UserStatus.DELETED)
            .deletedAt(LocalDateTime.now())
            .build();
    }

    public static CreateUserRequest validCreateRequest() {
        return CreateUserRequest.builder()
            .name("John Doe")
            .email("john@test.com")
            .password("SecurePass123!")
            .build();
    }

    public static CreateUserRequest invalidRequest_BlankName() {
        return validCreateRequest().toBuilder().name("").build();
    }
}

// Usage in tests:
User user = UserTestFixtures.activeUser();
CreateUserRequest request = UserTestFixtures.validCreateRequest();
```

### 8.2 WireMock (Mock External HTTP APIs)

```java
// For testing code that calls external REST APIs
@SpringBootTest
@AutoConfigureMockMvc
class PaymentServiceIntegrationTest {

    @RegisterExtension
    static WireMockExtension wireMock = WireMockExtension.newInstance()
        .options(wireMockConfig().port(8089))
        .build();

    @Test
    void chargeCard_ShouldSucceed_WhenGatewayReturnsOk() {
        // Stub HTTP response
        wireMock.stubFor(post(urlEqualTo("/v1/charges"))
            .withHeader("Authorization", matching("Bearer .*"))
            .willReturn(aResponse()
                .withStatus(200)
                .withHeader("Content-Type", "application/json")
                .withBody("""
                    {"id": "ch_123", "status": "succeeded", "amount": 10000}
                    """)));

        PaymentResult result = paymentService.charge(100_00L, "cust_123");

        assertThat(result.getStatus()).isEqualTo("succeeded");
        assertThat(result.getTransactionId()).isEqualTo("ch_123");

        // Verify HTTP was called with correct request
        wireMock.verify(postRequestedFor(urlEqualTo("/v1/charges"))
            .withRequestBody(containing("cust_123")));
    }
}
```

### 8.3 Testing Time-Dependent Code

```java
// NEVER use LocalDateTime.now() directly in testable code → non-repeatable!

// ✅ Inject Clock dependency:
@Service
@RequiredArgsConstructor
public class TokenService {
    private final Clock clock; // injected, not static

    public boolean isExpired(Token token) {
        return token.getExpiresAt().isBefore(LocalDateTime.now(clock));
    }
}

// Test:
@Test
void isExpired_ShouldReturnTrue_WhenTokenIsExpired() {
    Clock fixedClock = Clock.fixed(
        Instant.parse("2024-01-15T10:00:00Z"),
        ZoneOffset.UTC
    );
    TokenService service = new TokenService(fixedClock);
    Token expiredToken = Token.builder()
        .expiresAt(LocalDateTime.parse("2024-01-14T10:00:00")) // yesterday
        .build();

    assertThat(service.isExpired(expiredToken)).isTrue();
}

// Spring Config:
@Bean
public Clock clock() { return Clock.systemDefaultZone(); }
@TestConfiguration
public class TestClockConfig {
    @Bean @Primary
    public Clock fixedClock() {
        return Clock.fixed(Instant.parse("2024-01-15T10:00:00Z"), ZoneOffset.UTC);
    }
}
```

### 8.4 Testing Async Code

```java
// Test @Async methods or CompletableFuture
@SpringBootTest
class AsyncNotificationTest {

    @Autowired NotificationService notificationService;

    @Test
    void sendNotification_ShouldProcessAsync() throws Exception {
        // Trigger async operation
        notificationService.sendAsync("user@test.com", "Hello");

        // Wait for async completion (Awaitility library):
        await().atMost(2, SECONDS)
               .pollInterval(100, MILLISECONDS)
               .until(() -> emailRepository.countByRecipient("user@test.com") > 0);

        // Verify result
        assertThat(emailRepository.findByRecipient("user@test.com")).hasSize(1);
    }
}

// Maven dependency:
// <dependency>
//   <groupId>org.awaitility</groupId>
//   <artifactId>awaitility</artifactId>
//   <scope>test</scope>
// </dependency>
```

---

## PART 9: ANTI-PATTERNS (What NOT to do)

```java
// ❌ 1. Testing implementation, not behavior
// BAD: tests internal method calls (fragile!)
verify(orderService, times(1)).calculateTax(any());  // internal detail!
// GOOD: test observable outcome
assertThat(order.getTotal()).isEqualTo(new BigDecimal("110.00")); // 10% tax included

// ❌ 2. Multiple assertions on different behaviors (should be separate tests)
@Test
void testEverything() {
    // tests create, find, update, delete in one test → violates I in FIRST
}

// ❌ 3. Ignoring test failures (comment out or @Disabled without reason)
@Disabled // why?? when will it be fixed??
void thisTestIsFlaky() { ... }

// ❌ 4. Using real external services in unit tests
// BAD:
payment = realStripeClient.charge(card, amount); // → broken if Stripe is down!
// GOOD:
given(stripeClient.charge(any())).willReturn(PaymentResult.success("tx123"));

// ❌ 5. Shared mutable state between tests
static List<User> users = new ArrayList<>(); // shared → tests affect each other!
// GOOD: use @BeforeEach to reset state

// ❌ 6. Overly complex test setup (hard to understand what's being tested)
// If you need 30 lines of setup → your method has too many dependencies (SRP violation!)

// ❌ 7. Test-only code in production code
public User findByIdForTest(Long id) { ... } // NEVER do this

// ❌ 8. Logic in tests (if/else, loops)
@Test
void testWithLogic() {
    for (User user : users) {               // logic in test!
        if (user.isActive()) {              // → unclear, hard to debug
            assertThat(user.getEmail()).isNotNull();
        }
    }
}
// GOOD: use @ParameterizedTest or assertThat(list).allSatisfy(...)

// ❌ 9. Not testing exception message (only type)
assertThrows(BusinessException.class, () -> service.process(null)); // too weak
// GOOD:
assertThatThrownBy(() -> service.process(null))
    .isInstanceOf(BusinessException.class)
    .hasMessage("Input cannot be null"); // verify exact message

// ❌ 10. Mocking types you don't own (third-party libs)
// BAD: @Mock HttpClient httpClient → fragile, non-standard usage
// GOOD: create wrapper interface → mock the wrapper
public interface HttpClientWrapper { Response get(String url); }
// Then @Mock HttpClientWrapper → test your logic, not the library
```

---

## PART 10: MAVEN CONFIGURATION

```xml
<!-- pom.xml -->
<dependencies>
    <!-- JUnit 5 + Mockito + AssertJ (all included in spring-boot-starter-test) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
        <!-- Includes: JUnit 5, Mockito, AssertJ, Hamcrest, JsonPath, WireMock -->
    </dependency>

    <!-- Testcontainers -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-testcontainers</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>postgresql</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- Awaitility (async testing) -->
    <dependency>
        <groupId>org.awaitility</groupId>
        <artifactId>awaitility</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<!-- JaCoCo for coverage -->
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <executions>
        <execution><id>prepare-agent</id><goals><goal>prepare-agent</goal></goals></execution>
        <execution>
            <id>report</id>
            <phase>verify</phase>
            <goals><goal>report</goal></goals>
        </execution>
    </executions>
</plugin>
```

---

## QUICK REFERENCE CHEATSHEET

```
TEST TYPE          ANNOTATION              LOADS               SPEED
────────────────────────────────────────────────────────────────────
Unit Test          @ExtendWith(Mockito)    Nothing             ⚡⚡⚡
Web Layer          @WebMvcTest             Web + Security      ⚡⚡
Data Layer         @DataJpaTest            JPA + DB            ⚡⚡
JSON (De)serial.   @JsonTest               Jackson config      ⚡⚡⚡
Full Context       @SpringBootTest         Everything          ⚡

MOCKITO CHEAT:
  @Mock + @InjectMocks       → pure unit test
  @MockBean                  → replace Spring bean in context
  @Spy                       → partial mock (real + stub some)
  when().thenReturn()        → stub (traditional)
  given().willReturn()       → stub (BDD style)
  verify()                   → verify interactions
  then().should()            → verify (BDD style)
  ArgumentCaptor             → capture + inspect arguments

TEST NAMING:
  methodName_Scenario_ExpectedBehavior()
  should_ExpectedBehavior_When_Scenario()
  @DisplayName("human readable description")

AAA STRUCTURE:
  // Arrange (Given): setup test data + mock behaviors
  // Act (When):      call the method under test
  // Assert (Then):   verify result + interactions
```
