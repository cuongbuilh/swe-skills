---
name: springboot_best_practices
description: |
  25 Spring Boot Best Practices cho production-grade applications.
  Source: https://github.com/arsy786/springboot-best-practices
  Covers: Project structure, Lombok, Logging, Validation, Exception Handling,
  Security, Testing, Performance, Clean Code.
---

# Spring Boot Best Practices (25 Practices)

> Source: https://github.com/arsy786/springboot-best-practices  
> Video: [Spring Boot Best Practices For Developers (JavaTechie)](https://www.youtube.com/watch?v=NaEk2zAmDE8)  
> Article: [Spring Boot Best Practices (Medium/RaviYasas)](https://medium.com/@raviyasas/spring-boot-best-practices-for-developers-3f3bdffa0090)

---

## 0. Notable Mentions (Quick Wins)

```
1. Tạo application.yml riêng cho từng environment:
   application-dev.yml, application-prod.yml, application-test.yml

2. Dùng MapStruct để map DTOs (thay vì manual mapping)

3. Dùng Soft Delete (đánh dấu deleted=true, không xóa thật)

4. Dùng environment variables để tránh hardcode credentials
```

---

## 1. Proper Packaging Style

### Type-based (nhỏ/microservices):
```
com.company.app/
├── controller/     → REST controllers
├── service/        → Business logic
├── repository/     → JPA repositories
├── model/          → Entities
├── dto/            → Data Transfer Objects
├── exception/      → Custom exceptions
├── config/         → Spring config beans
└── util/           → Utility classes
```

### Feature-based (lớn/monolith):
```
com.company.app/
├── product/
│   ├── ProductController.java
│   ├── ProductService.java
│   ├── ProductRepository.java
│   └── ProductDTO.java
├── order/
│   ├── OrderController.java
│   └── ...
└── user/
    └── ...
```

> **Rule**: Microservices → type-based | Large monolith → feature-based

---

## 2. Use Spring Boot Starters

```xml
<!-- Web (includes jackson, spring-mvc, tomcat, spring-core) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- Data JPA (includes hibernate, spring-data-jpa, JDBC) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<!-- Security -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<!-- Validation (Bean validation / Hibernate Validator) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>

<!-- Testing (JUnit 5 + Mockito + AssertJ) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

---

## 3. Use Proper Dependency Versions

```xml
<!-- Dùng Spring Boot Parent để quản lý versions tự động -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.0</version>
</parent>

<!-- Specify custom versions centrally in <properties> -->
<properties>
    <java.version>21</java.version>
    <mapstruct.version>1.5.5.Final</mapstruct.version>
    <lombok.version>1.18.32</lombok.version>
</properties>
```

> ✓ KHÔNG dùng nhiều versions khác nhau của cùng 1 package  
> ✓ Luôn dùng các phiên bản GA (General Availability) mới nhất  
> ✓ Để Spring Boot Parent tự quản lý versions của starters

---

## 4. Use Lombok

```java
// ❌ Không dùng Lombok: boilerplate hell
public class Product {
    private Long id;
    private String name;
    private Double price;

    public Product() {}
    public Product(Long id, String name, Double price) { ... }
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    // ... 20 more lines
}

// ✅ Với Lombok: clean and concise
@Data                    // @Getter + @Setter + @ToString + @EqualsAndHashCode
@Builder                 // Builder pattern
@NoArgsConstructor       // Default constructor
@AllArgsConstructor      // All-args constructor
@Entity
public class Product {
    private Long id;
    private String name;
    private Double price;
}

// Useful annotations:
// @Data          → Data class (entities, DTOs)
// @Value         → Immutable class
// @Builder       → Builder pattern
// @Slf4j         → Logger (log.info, log.error, etc.)
// @RequiredArgsConstructor → Constructor injection
// @EqualsAndHashCode(callSuper=false) → For JPA entities
```

---

## 5. Controllers Only for Routing (No Business Logic)

```java
// ❌ Sai: business logic trong controller
@RestController
@RequestMapping("/api/products")
public class ProductController {
    @Autowired
    private ProductRepository productRepository;

    @GetMapping("/{id}")
    public Product getProduct(@PathVariable Long id) {
        // Business logic directly in controller ← WRONG!
        Product product = productRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("Not found"));
        product.setPrice(product.getPrice() * 0.9); // 10% discount
        return product;
    }
}

// ✅ Đúng: controller chỉ route, delegate sang service
@RestController
@RequestMapping("/api/products")
@RequiredArgsConstructor
@Slf4j
public class ProductController {
    private final ProductService productService;

    @GetMapping("/{id}")
    public ResponseEntity<ProductResponseDTO> getProduct(@PathVariable Long id) {
        log.info("GET /api/products/{}", id);
        return ResponseEntity.ok(productService.getProductById(id));
    }

    @PostMapping
    public ResponseEntity<ProductResponseDTO> createProduct(
            @Valid @RequestBody ProductRequestDTO request) {
        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(productService.createProduct(request));
    }
}
```

---

## 6. Services for Business Logic

```java
// ✅ Service layer: orchestrates business logic
@Service
@RequiredArgsConstructor
@Slf4j
@Transactional
public class ProductServiceImpl implements ProductService {
    private final ProductRepository productRepository;
    private final ProductMapper productMapper; // MapStruct

    @Override
    @Transactional(readOnly = true) // Optimize read operations
    public ProductResponseDTO getProductById(Long id) {
        log.debug("Fetching product with id: {}", id);
        return productRepository.findById(id)
            .map(productMapper::toResponseDTO)
            .orElseThrow(() -> new ProductNotFoundException("Product not found: " + id));
    }

    @Override
    public ProductResponseDTO createProduct(ProductRequestDTO request) {
        log.info("Creating new product: {}", request.getName());
        Product product = productMapper.toEntity(request);
        Product saved = productRepository.save(product);
        return productMapper.toResponseDTO(saved);
    }
}
```

---

## 7. Constructor Injection with Lombok

```java
// ❌ Field injection (không nên dùng)
@Service
public class ProductService {
    @Autowired
    private ProductRepository productRepository; // BAD: can't test easily

    @Autowired
    private EmailService emailService;
}

// ✅ Constructor injection với @RequiredArgsConstructor
@Service
@RequiredArgsConstructor // Lombok tự tạo constructor cho final fields
public class ProductService {
    private final ProductRepository productRepository; // final!
    private final EmailService emailService; // final!
    // Can be mocked easily in tests
}

// Equivalent manual code:
// @Service
// public class ProductService {
//     private final ProductRepository productRepository;
//     private final EmailService emailService;
//
//     public ProductService(ProductRepository productRepository,
//                           EmailService emailService) {
//         this.productRepository = productRepository;
//         this.emailService = emailService;
//     }
// }
```

> **Tại sao Constructor Injection tốt hơn?**
> - Dependencies được khởi tạo khi ứng dụng start (fail fast)
> - Dễ unit test (có thể mock dependencies)
> - Không thể inject null (khác field injection)
> - Immutability (final fields)

---

## 8. Use Slf4j Logging

```java
// ❌ Không làm thế này
System.out.println("Processing order: " + orderId); // NEVER
System.err.println("Error: " + e.getMessage());      // NEVER

// ✅ Dùng @Slf4j với Lombok
@Slf4j
@Service
public class OrderService {
    public void processOrder(String orderId, Order order) {
        // Use {} placeholders, KHÔNG dùng string concatenation
        log.info("Processing order: {}", orderId);           // INFO
        log.debug("Order details: {}", order);               // DEBUG (dev only)
        log.warn("Order amount exceeds limit: {}", order.getAmount()); // WARN

        try {
            // process...
        } catch (Exception e) {
            log.error("Failed to process order: {}", orderId, e); // ERROR + stacktrace
        }
    }
}

// LOG LEVELS (từ thấp đến cao):
// TRACE → DEBUG → INFO → WARN → ERROR

// application.yml logging config:
// logging:
//   level:
//     root: INFO
//     com.company.app: DEBUG          # Chi tiết cho app package
//     org.springframework.web: DEBUG  # Chi tiết Spring MVC
//   pattern:
//     console: "%d{HH:mm:ss} %-5level [%thread] %logger{36} - %msg%n"
```

> **Rule**: `log.info("Value: {}", value)` không phải `log.info("Value: " + value)`  
> String concatenation trong log → tốn memory ngay cả khi log level không đạt threshold

---

## 9. Naming Conventions

```
Classes: PascalCase    → ProductController, OrderService, UserRepository
Methods: camelCase     → getProductById(), processOrder(), sendEmail()
Variables: camelCase   → productList, emailService, isValid
Constants: SCREAMING_SNAKE_CASE → MAX_RETRY_COUNT, DEFAULT_PAGE_SIZE
DB fields: snake_case  → product_name, created_at, is_deleted
Packages: lowercase    → com.company.product, com.company.order

❌ Avoid:
- int i; (abbreviations)
- String getExUsr; (unclear intent)
- void doStuff(); (vague verbs)
- class DataManager; (too generic)

✅ Good examples:
- List<Product> activeProducts;
- boolean isEmailVerified;
- void sendOrderConfirmationEmail(Order order);
- class ProductInventoryService;
```

---

## 10. Bean Validation

```java
// DTO với validation annotations
@Data
@Builder
public class ProductRequestDTO {
    @NotBlank(message = "Product name is required")
    @Size(min = 2, max = 100, message = "Name must be between 2 and 100 characters")
    private String name;

    @NotNull(message = "Price is required")
    @Positive(message = "Price must be positive")
    @DecimalMax(value = "99999.99", message = "Price too high")
    private BigDecimal price;

    @NotBlank(message = "Category is required")
    private String category;

    @Min(value = 0, message = "Stock cannot be negative")
    private Integer stock;
}

// Controller: dùng @Valid để trigger validation
@PostMapping
public ResponseEntity<ProductResponseDTO> createProduct(
        @Valid @RequestBody ProductRequestDTO request) { // @Valid is KEY
    return ResponseEntity.status(201).body(productService.createProduct(request));
}

// Entity constraints (javax.persistence.*):
@Entity
public class Product {
    @Column(nullable = false, length = 100)
    private String name;

    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal price;
}

// NOTE: @NotBlank (@Valid) = DTO layer  |  @Column(nullable=false) = DB layer
// Dùng cả 2 layers của validation!
```

---

## 11. Custom Exception Handling

```java
// Custom exception classes
public class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(String message) {
        super(message);
    }
}

public class InsufficientStockException extends RuntimeException {
    private final Long productId;
    private final Integer requested;
    private final Integer available;

    public InsufficientStockException(Long productId, Integer requested, Integer available) {
        super(String.format("Insufficient stock for product %d: requested %d, available %d",
                            productId, requested, available));
        this.productId = productId;
        this.requested = requested;
        this.available = available;
    }
}

// Global exception handler với @ControllerAdvice
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(ProductNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleProductNotFound(
            ProductNotFoundException ex, HttpServletRequest request) {
        log.warn("Product not found: {}", ex.getMessage());
        ErrorResponse error = ErrorResponse.builder()
            .status(HttpStatus.NOT_FOUND.value())
            .error("NOT_FOUND")
            .message(ex.getMessage())
            .path(request.getRequestURI())
            .timestamp(LocalDateTime.now())
            .build();
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationErrors(
            MethodArgumentNotValidException ex) {
        List<String> errors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(err -> err.getField() + ": " + err.getDefaultMessage())
            .collect(Collectors.toList());

        ErrorResponse error = ErrorResponse.builder()
            .status(HttpStatus.BAD_REQUEST.value())
            .error("VALIDATION_ERROR")
            .message("Input validation failed")
            .details(errors)
            .timestamp(LocalDateTime.now())
            .build();
        return ResponseEntity.badRequest().body(error);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(Exception ex) {
        log.error("Unexpected error", ex);
        ErrorResponse error = ErrorResponse.builder()
            .status(HttpStatus.INTERNAL_SERVER_ERROR.value())
            .error("INTERNAL_ERROR")
            .message("An unexpected error occurred")
            .timestamp(LocalDateTime.now())
            .build();
        return ResponseEntity.status(500).body(error);
    }
}
```

---

## 12. Custom Response Object (API Response Wrapper)

```java
// Standard API response wrapper
@Data
@Builder
@JsonInclude(JsonInclude.Include.NON_NULL)
public class APIResponse<T> {
    private int status;
    private String message;
    private T data;
    private List<String> errors;
    private LocalDateTime timestamp;

    // Factory methods
    public static <T> APIResponse<T> success(T data) {
        return APIResponse.<T>builder()
            .status(200)
            .message("Success")
            .data(data)
            .timestamp(LocalDateTime.now())
            .build();
    }

    public static <T> APIResponse<T> created(T data) {
        return APIResponse.<T>builder()
            .status(201)
            .message("Created successfully")
            .data(data)
            .timestamp(LocalDateTime.now())
            .build();
    }

    public static APIResponse<Void> error(int status, String message) {
        return APIResponse.<Void>builder()
            .status(status)
            .message(message)
            .timestamp(LocalDateTime.now())
            .build();
    }
}

// Controller dùng wrapper
@GetMapping("/{id}")
public ResponseEntity<APIResponse<ProductResponseDTO>> getProduct(@PathVariable Long id) {
    return ResponseEntity.ok(APIResponse.success(productService.getProductById(id)));
}
```

---

## 13. Use Design Patterns

```java
// Builder Pattern (Lombok @Builder)
Product product = Product.builder()
    .name("iPhone 15")
    .price(BigDecimal.valueOf(999.99))
    .category("Electronics")
    .stock(100)
    .build();

// Singleton Pattern → Spring Beans là singleton by default
@Service // Singleton scope
public class ProductService { ... }

// Strategy Pattern → tốt cho payment, notification
public interface PaymentStrategy {
    PaymentResult process(PaymentRequest request);
}

@Component("creditCard")
public class CreditCardPayment implements PaymentStrategy { ... }

@Component("paypal")
public class PaypalPayment implements PaymentStrategy { ... }

// Factory/Registry in Spring:
@Service
@RequiredArgsConstructor
public class PaymentService {
    private final Map<String, PaymentStrategy> strategies; // Spring auto-inject

    public PaymentResult pay(String method, PaymentRequest request) {
        return strategies.get(method).process(request);
    }
}

// Observer Pattern → @EventListener / ApplicationEventPublisher
@Service
public class OrderService {
    private final ApplicationEventPublisher eventPublisher;

    public void createOrder(Order order) {
        // ... save order
        eventPublisher.publishEvent(new OrderCreatedEvent(order)); // publish
    }
}

@EventListener
public void onOrderCreated(OrderCreatedEvent event) {
    emailService.sendConfirmation(event.getOrder()); // react
}
```

---

## 14. Use YAML Instead of Properties

```yaml
# ✅ application.yml - dễ đọc, ít trùng lặp
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mydb
    username: ${DB_USERNAME}   # environment variable
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
        format_sql: true

server:
  port: 8080
  servlet:
    context-path: /api

# Feature flags
app:
  features:
    cache-enabled: true
    rate-limit: 100
  jwt:
    secret: ${JWT_SECRET}
    expiration: 86400000  # 24 hours in ms

logging:
  level:
    root: INFO
    com.company.app: DEBUG
```

```properties
# ❌ application.properties - verbose, repetitive
spring.datasource.url=jdbc:postgresql://localhost:5432/mydb
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.datasource.hikari.maximum-pool-size=20
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
```

---

## 15. Encrypt or Externalize Sensitive Info

```yaml
# ✅ Dùng environment variables
spring:
  datasource:
    password: ${DB_PASSWORD}  # từ env var
  redis:
    password: ${REDIS_PASSWORD}

app:
  jwt:
    secret: ${JWT_SECRET}
  api-key: ${EXTERNAL_API_KEY}
```

```java
// ✅ Encrypt passwords với BCrypt
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12); // strength = 12
}

// Hash trước khi lưu
String hashedPassword = passwordEncoder.encode(rawPassword);

// Verify
boolean matches = passwordEncoder.matches(rawPassword, hashedPassword);
```

**Options để externalize config:**
```
1. Environment Variables (OS/Docker/K8s)
2. Spring Cloud Config Server
3. HashiCorp Vault
4. AWS Secrets Manager / Parameter Store
5. Azure Key Vault / GCP Secret Manager
6. Kubernetes Secrets
```

---

## 16. Write Tests with Coverage

```java
// Unit Test với Mockito (isolate dependencies)
@ExtendWith(MockitoExtension.class)
class ProductServiceTest {
    @Mock
    private ProductRepository productRepository;

    @Mock
    private ProductMapper productMapper;

    @InjectMocks
    private ProductServiceImpl productService;

    @Test
    void getProductById_WhenExists_ShouldReturnDTO() {
        // Given
        Long productId = 1L;
        Product product = Product.builder().id(productId).name("Test").build();
        ProductResponseDTO expectedDTO = new ProductResponseDTO(productId, "Test");

        when(productRepository.findById(productId)).thenReturn(Optional.of(product));
        when(productMapper.toResponseDTO(product)).thenReturn(expectedDTO);

        // When
        ProductResponseDTO result = productService.getProductById(productId);

        // Then
        assertThat(result).isNotNull();
        assertThat(result.getId()).isEqualTo(productId);
        verify(productRepository).findById(productId);
    }

    @Test
    void getProductById_WhenNotExists_ShouldThrowException() {
        // Given
        when(productRepository.findById(anyLong())).thenReturn(Optional.empty());

        // When / Then
        assertThatThrownBy(() -> productService.getProductById(999L))
            .isInstanceOf(ProductNotFoundException.class)
            .hasMessageContaining("999");
    }
}

// Integration Test với @SpringBootTest
@SpringBootTest
@AutoConfigureMockMvc
@Transactional
class ProductControllerIntegrationTest {
    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    void createProduct_WithValidData_ShouldReturn201() throws Exception {
        ProductRequestDTO request = ProductRequestDTO.builder()
            .name("Test Product")
            .price(BigDecimal.valueOf(99.99))
            .category("Electronics")
            .build();

        mockMvc.perform(post("/api/products")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.data.name").value("Test Product"))
            .andExpect(jsonPath("$.status").value(201));
    }
}

// Test Strategy:
// - Unit Tests (70%): Test service/logic in isolation
// - Integration Tests (20%): Test controller + service + DB together
// - E2E Tests (10%): Test full flow
// TDD: Red → Green → Refactor
```

---

## 17. Avoid NPE with Optional

```java
// ❌ Không làm thế (NullPointerException risk)
Product product = productRepository.findById(id);  // might be null
String name = product.getName();  // NPE nếu product = null!

// ✅ Dùng Optional
Optional<Product> optProduct = productRepository.findById(id);

// Pattern 1: orElseThrow (most common in services)
Product product = productRepository.findById(id)
    .orElseThrow(() -> new ProductNotFoundException("Product not found: " + id));

// Pattern 2: orElse (default value)
String name = Optional.ofNullable(product.getName()).orElse("Unknown");

// Pattern 3: map + orElse (transform safely)
String upperName = Optional.ofNullable(product)
    .map(Product::getName)
    .map(String::toUpperCase)
    .orElse("N/A");

// Pattern 4: ifPresent
productRepository.findById(id)
    .ifPresent(p -> log.info("Found product: {}", p.getName()));

// Pattern 5: filter
Optional<Product> activeProduct = productRepository.findById(id)
    .filter(p -> p.isActive());
```

---

## 18. Collection Framework Best Practices

```java
// ✅ Dùng Streams thay for loops
// ❌ Old way
List<ProductResponseDTO> result = new ArrayList<>();
for (Product p : productList) {
    if ("Electronics".equals(p.getCategory())) {
        result.add(mapper.toDTO(p));
    }
}

// ✅ Stream way (functional, readable)
List<ProductResponseDTO> result = productList.stream()
    .filter(p -> "Electronics".equals(p.getCategory()))
    .map(mapper::toDTO)
    .collect(Collectors.toList());

// ✅ Group by
Map<String, List<ProductResponseDTO>> byCategory = productRepository.findAll()
    .stream()
    .map(mapper::toResponseDTO)
    .filter(dto -> dto.getCategory() != null)
    .collect(Collectors.groupingBy(ProductResponseDTO::getCategory));

// ✅ Dùng interface type (not implementation)
List<Product> products = new ArrayList<>();      // ✓
Map<String, Product> productMap = new HashMap<>(); // ✓
// NOT: ArrayList<Product> = new ArrayList<>(); // ✗

// ✅ isEmpty() over size()
if (products.isEmpty()) { ... }  // ✓ readable
if (products.size() == 0) { ... } // ✗ verbose

// ✅ Return empty collection, not null
public List<Product> getProducts() {
    return productRepository.findAll(); // never returns null
    // nếu không có gì: return Collections.emptyList();
}
```

---

## 19. Use Caching

```java
// Enable caching
@SpringBootApplication
@EnableCaching
public class Application { ... }

// Simple caching với Spring's default (ConcurrentHashMap)
@Service
public class ProductService {

    @Cacheable(value = "products", key = "#id") // read from cache first
    public ProductResponseDTO getProductById(Long id) {
        return productRepository.findById(id)
            .map(mapper::toResponseDTO)
            .orElseThrow(() -> new ProductNotFoundException("Not found: " + id));
    }

    @CachePut(value = "products", key = "#result.id") // update cache after put
    public ProductResponseDTO updateProduct(Long id, ProductRequestDTO request) {
        // ... update logic
    }

    @CacheEvict(value = "products", key = "#id") // remove from cache
    public void deleteProduct(Long id) {
        productRepository.deleteById(id);
    }

    @CacheEvict(value = "products", allEntries = true) // clear entire cache
    public void clearProductCache() { }
}

// Redis Cache (distributed, recommended cho production)
// application.yml:
// spring:
//   cache:
//     type: redis
//   redis:
//     host: localhost
//     port: 6379
//     timeout: 2000ms
//   data:
//     redis:
//       repositories:
//         enabled: false

// Redis Config:
@Bean
public RedisCacheConfiguration redisCacheConfiguration() {
    return RedisCacheConfiguration.defaultCacheConfig()
        .entryTtl(Duration.ofMinutes(10))         // TTL 10 phút
        .serializeValuesWith(
            RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer()));
}
```

---

## 20. Use Pagination

```java
// Repository extends JpaRepository (has PagingAndSortingRepository)
public interface ProductRepository extends JpaRepository<Product, Long> {
    Page<Product> findByCategory(String category, Pageable pageable);
}

// Service
public Page<ProductResponseDTO> getProducts(int page, int size, String sortBy) {
    Pageable pageable = PageRequest.of(page, size, Sort.by(sortBy).ascending());
    return productRepository.findAll(pageable).map(mapper::toResponseDTO);
}

// Controller
@GetMapping
public ResponseEntity<Page<ProductResponseDTO>> getProducts(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size,
        @RequestParam(defaultValue = "id") String sortBy) {
    return ResponseEntity.ok(productService.getProducts(page, size, sortBy));
}

// Response tự động gồm:
// {
//   "content": [...],
//   "pageable": { "pageNumber": 0, "pageSize": 10 },
//   "totalElements": 150,
//   "totalPages": 15,
//   "last": false,
//   "first": true
// }
```

---

## 21. Remove Unnecessary Code

```java
// ❌ Đừng để lại dead code
// var unusedVariable = "don't do this";
// //old code left commented out
// private void oldUnusedMethod() { ... }

// ✅ Dùng Streams thay nested loops
// ❌ Nested loops - bad
List<String> result = new ArrayList<>();
for (Order order : orders) {
    for (OrderItem item : order.getItems()) {
        if (item.getQuantity() > 0) {
            result.add(item.getProductName());
        }
    }
}

// ✅ Flat streams - clean
List<String> result = orders.stream()
    .flatMap(order -> order.getItems().stream())
    .filter(item -> item.getQuantity() > 0)
    .map(OrderItem::getProductName)
    .collect(Collectors.toList());

// Remove unused imports → IDE auto-cleanups
// Maven Unused Dependencies check:
// mvn dependency:analyze
```

---

## 22. Use Comments Wisely

```java
// ✅ Comment khi thực sự necessary
/**
 * Calculates the final price including tax and discounts.
 * Tax rate varies by country; discount tiers apply to bulk orders (>100 units).
 *
 * @param basePrice  the original price before adjustments
 * @param quantity   order quantity for tier discount calculation
 * @param countryCode ISO 3166-1 alpha-2 country code for tax rate lookup
 * @return final calculated price including all adjustments
 */
public BigDecimal calculateFinalPrice(BigDecimal basePrice, int quantity, String countryCode) {
    // Business rule: bulk discount applies when quantity > 100 (negotiated with sales)
    BigDecimal discount = quantity > 100 ? BigDecimal.valueOf(0.15) : BigDecimal.ZERO;

    // WORKAROUND: Tax API v2 returns null for unknown regions → default to standard 20%
    BigDecimal taxRate = taxApiClient.getRate(countryCode);
    if (taxRate == null) {
        log.warn("Unknown tax rate for country: {}. Defaulting to 20%", countryCode);
        taxRate = BigDecimal.valueOf(0.20);
    }
    // ...
}

// ❌ Avoid pointless comments
public Product getProduct(Long id) {
    // Get product by ID  ← USELESS (code already says this)
    return productRepository.findById(id).orElseThrow();
}

// Rule: Code should be self-documenting via good naming.
// Comments for: WHY (not what), warnings, workarounds, non-obvious business rules.
```

---

## 23. Common Code Formatting

```java
// Google Java Style Guide or Checkstyle config

// Indentation: 4 spaces (NOT tabs)
// Line length: 120 chars max
// Braces: always, even for single-line if
if (condition) {
    doSomething();
}

// NOT:
if (condition) doSomething(); // ❌

// IDE shortcuts:
// IntelliJ: Ctrl+Alt+L (Windows/Linux) | Cmd+Option+L (Mac)
// VS Code: Shift+Alt+F

// Checkstyle plugin để enforce standards:
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-checkstyle-plugin</artifactId>
    <version>3.3.0</version>
    <configuration>
        <configLocation>google_checks.xml</configLocation>
    </configuration>
</plugin>
```

---

## 24. Use SonarLint / SonarQube

```
SonarLint (IDE plugin):
  - Install on IntelliJ IDEA / VSCode
  - Analyze code in real-time as you type
  - Catches: bugs, code smells, security vulnerabilities
  - Free!

SonarQube (CI/CD integration):
  - Scan entire codebase in pipeline
  - Track technical debt over time
  - Gate reports (fail build if quality drops)

# Maven plugin:
mvn sonar:sonar \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=${SONAR_TOKEN}

# Key metrics to watch:
# - Code Coverage > 80%
# - 0 Critical/Major bugs
# - 0 Security hotspots
# - Technical Debt < 5%
```

---

## 25. Be Simple! (KISS Principle)

```
Keep It Simple, Stupid (KISS)
YAGNI - You Ain't Gonna Need It

Rules:
✓ Solve the current problem, not imagined future ones
✓ If you can delete code and tests still pass → delete it
✓ Prefer simple solutions over clever ones
✓ "Any fool can write code that a computer can understand.
   Good programmers write code that humans can understand." — Martin Fowler
✓ Refactor early and often
✓ Code review to maintain simplicity
```

---

## QUICK REFERENCE CHECKLIST

```
Project Setup:
  [x] Spring Boot Parent in pom.xml
  [x] All starters via spring-boot-starter-*
  [x] Lombok dependency added
  [x] application.yml (not .properties)
  [x] Profiles: dev, prod, test

Coding Standards:
  [x] Controllers: routing only + @Slf4j + @Valid
  [x] Services: business logic + @Transactional
  [x] Repositories: Spring Data JPA
  [x] DTOs separate from Entities
  [x] Constructor injection (@RequiredArgsConstructor)
  [x] Slf4j logging with {} placeholders
  [x] Optional for null safety
  [x] Streams over for loops

Quality:
  [x] Bean validation on DTOs
  [x] Global exception handler (@RestControllerAdvice)
  [x] Custom exception hierarchy
  [x] Standardized API response wrapper
  [x] Unit tests (Mockito) for services
  [x] Integration tests for controllers
  [x] SonarLint plugin installed

Performance:
  [x] @Cacheable for read-heavy endpoints
  [x] @Transactional(readOnly=true) for queries
  [x] Pagination for list endpoints
  [x] Connection pooling configured (HikariCP)

Security:
  [x] No hardcoded secrets → environment variables
  [x] BCrypt for passwords
  [x] Sensitive data externalized (Vault / Secrets Manager)
  [x] HTTPS only in production
```
