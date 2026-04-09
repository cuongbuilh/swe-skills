---
description: Feature Development workflow - Từ ticket/yêu cầu tính năng → code production-ready
---

# ⚡ FEATURE DEVELOPMENT WORKFLOW

> Áp dụng khi phát triển một **tính năng mới** hoặc **cải tiến tính năng hiện có**
> trong một hệ thống đã tồn tại.
> Khác với `/build-system` (xây hệ thống mới từ đầu).
>
> | Phase | Skills cần đọc |
> |-------|---------------|
> | Phase 0 (Understanding)    | `backend_architecture.md` (API Design) |
> | Phase 1 (Mini Design)      | `programming_principles_patterns.md` (SOLID + Patterns) |
> | Phase 2 (Implementation)   | `springboot_best_practices.md`, `java_advanced.md` |
> | Phase 2 (Algorithm)        | `dsa_algorithms.md` (nếu viết logic phức tạp) |
> | Phase 3 (Testing)          | `unit_testing_best_practices.md` |
> | Phase 4 (Code Review Prep) | `sonarqube_compliance.md` (checklist) |
> | Phase 4 (Security review)  | `api_security_best_practices.md` |

---

## ENTRY CONDITIONS (Trước khi bắt đầu)

```
✅ Có ticket/yêu cầu rõ ràng
✅ Đã hiểu codebase hiện tại (chạy được local, đọc được code)
✅ Biết nhánh code đang làm việc trên feature branch
```

---

## PHASE 0: FEATURE UNDERSTANDING LOCK 🔒

> ⛔ KHÔNG viết một dòng code nào trước khi qua phase này.

### Step 0.1 — Phân tích yêu cầu

Đặt và trả lời 5 câu hỏi:

```
1. WHAT: Tính năng này làm gì chính xác?
   → Mô tả bằng ngôn ngữ user: "User có thể ..."

2. WHY: Tại sao cần tính năng này?
   → Business value, pain point đang giải quyết

3. WHO: Ai sử dụng tính năng này?
   → End user / Admin / System / Another service?

4. EDGE CASES: Điều gì có thể sai?
   → Input invalid, race condition, service down, timeout

5. ACCEPTANCE CRITERIA: Khi nào xem là DONE?
   → Viết ra test cases cụ thể (Given-When-Then)
```

### Step 0.2 — Impact Analysis

```
Tính năng này ảnh hưởng đến những gì?

□ Entities/Tables bị thay đổi?
□ API endpoints mới / thay đổi / xóa?
□ Service nào khác bị ảnh hưởng?
□ Cache nào cần invalidate?
□ Event/message nào được publish/consume?
□ Config/Env vars nào cần thêm?
□ Migration DB có không?
□ Breaking change không? (cần versioning API?)
```

### Step 0.3 — Acceptance Criteria (Given-When-Then)

```
Feature: [tên tính năng]

Scenario 1: Happy path
  Given: [trạng thái ban đầu]
  When:  [hành động]
  Then:  [kết quả mong muốn]

Scenario 2: Validation error
  Given: [dữ liệu không hợp lệ]
  When:  [gọi API]
  Then:  [trả về 400 + error message rõ ràng]

Scenario 3: Authorization error
  Given: [user không có quyền]
  When:  [cố gắng thực hiện action]
  Then:  [trả về 403]

Scenario 4: Not found
  Given: [resource không tồn tại]
  When:  [truy vấn]
  Then:  [trả về 404 + thông tin lỗi]

Scenario 5: Edge case / Concurrency
  Given: [hai request cùng lúc / race condition]
  When:  [...]
  Then:  [chỉ một thành công / idempotent]
```

---

## PHASE 1: MINI DESIGN (30 phút max)

> Không cần document dài. Chỉ cần đủ để code đúng ngay từ đầu.

### Step 1.1 — API Contract

```
Với mỗi endpoint mới:

Method + Path: POST /api/v1/resources
Auth required: Bearer JWT
Required scope: resources:write

Request Body:
{
  "field1": "string (required, max 100)",
  "field2": "number (required, > 0)",
  "field3": "string (optional)"
}

Response 201:
{
  "status": 201,
  "message": "Created successfully",
  "data": {
    "id": "uuid",
    "field1": "...",
    "createdAt": "ISO-8601"
  }
}

Error cases:
  400: Validation failed (field1 blank, field2 <= 0)
  401: Token missing/invalid
  403: Scope insufficient
  404: Related resource not found
  409: Duplicate (if unique constraint exists)
  500: Internal error
```

### Step 1.2 — Data Changes

```
DB Migration cần không?
  □ New table → Flyway V{next}__create_{table}.sql
  □ New column → V{next}__add_{column}_to_{table}.sql
  □ New index → V{next}__add_index_on_{table}_{column}.sql
  □ No DB change

Entity thay đổi:
  □ New entity / fields needed: [list]
  □ Relationships: [1:N, N:M]

Cache impact:
  □ Cache keys affected: [list]
  □ Invalidation strategy: [evict on write / TTL]
```

### Step 1.3 — Business Logic Flow

```
Viết pseudo-code của business logic (không cần Java):

function processFeature(request):
  1. Validate input (Bean Validation + business rules)
  2. Check authorization (user có quyền không?)
  3. Load related data (nếu cần)
  4. Business rule checks (idempotency, constraints)
  5. Execute core logic
  6. Persist to DB
  7. Invalidate cache (nếu cần)
  8. Publish event (nếu cần downstream side effects)
  9. Return response
```

### Step 1.4 — Risk Assessment

```
LOW RISK (tiến hành):
  □ New endpoint, no DB change
  □ New column with default value (nullable/has default)
  □ Additive change (thêm field vào response)

MEDIUM RISK (cẩn thận):
  □ Modify existing logic
  □ New DB table với foreign keys
  □ Adding required column to existing table

HIGH RISK (phải review kỹ):
  □ Breaking API change (cần versioning)
  □ Removing/renaming column
  □ Performance-sensitive path (hot path)
  □ Auth/Security related
  □ Distributed transaction (Saga)
```

---

## PHASE 2: IMPLEMENTATION

> Luôn theo thứ tự này. Không nhảy cóc.

### Step 2.1 — Database Layer

```sql
-- 1. Viết Flyway migration TRƯỚC
-- src/main/resources/db/migration/V{next}__description.sql

-- Ví dụ thêm bảng mới:
CREATE TABLE product_reviews (
    id          BIGINT AUTO_INCREMENT PRIMARY KEY,
    product_id  BIGINT NOT NULL,
    user_id     BIGINT NOT NULL,
    rating      TINYINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    comment     TEXT,
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at  TIMESTAMP NULL,  -- soft delete

    INDEX idx_reviews_product (product_id),
    INDEX idx_reviews_user (user_id),
    FOREIGN KEY (product_id) REFERENCES products(id),
    FOREIGN KEY (user_id)    REFERENCES users(id)
);

-- Rule: luôn có created_at, updated_at
-- Rule: soft delete với deleted_at thay vì DELETE
-- Rule: index trên tất cả foreign keys
```

### Step 2.2 — Entity

```java
@Entity
@Table(name = "product_reviews")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ProductReview {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)  // LAZY để tránh N+1
    @JoinColumn(name = "product_id", nullable = false)
    private Product product;

    @Column(name = "user_id", nullable = false)
    private Long userId;

    @Column(nullable = false)
    @Min(1) @Max(5)
    private Integer rating;

    @Column(columnDefinition = "TEXT")
    private String comment;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    @Column(name = "deleted_at")
    private LocalDateTime deletedAt;

    // Soft delete helper
    public boolean isDeleted() {
        return deletedAt != null;
    }
}
```

### Step 2.3 — Repository

```java
public interface ProductReviewRepository extends JpaRepository<ProductReview, Long> {

    // Query từ method name (simple):
    List<ProductReview> findByProductIdAndDeletedAtIsNull(Long productId);
    Page<ProductReview> findByProductIdAndDeletedAtIsNull(Long productId, Pageable pageable);
    Optional<ProductReview> findByIdAndDeletedAtIsNull(Long id);
    boolean existsByProductIdAndUserIdAndDeletedAtIsNull(Long productId, Long userId);

    // Custom JPQL (complex):
    @Query("""
        SELECT AVG(r.rating)
        FROM ProductReview r
        WHERE r.product.id = :productId
          AND r.deletedAt IS NULL
        """)
    Optional<Double> calculateAverageRating(@Param("productId") Long productId);

    // Projection (chỉ lấy cần thiết):
    @Query("""
        SELECT new com.app.dto.ReviewSummary(r.id, r.rating, r.createdAt)
        FROM ProductReview r
        WHERE r.product.id = :productId AND r.deletedAt IS NULL
        ORDER BY r.createdAt DESC
        """)
    List<ReviewSummary> findSummariesByProductId(@Param("productId") Long productId);
}
```

### Step 2.4 — DTOs

```java
// Request DTO: validate chặt tại đây
@Data
@Builder
public class CreateReviewRequest {

    @NotNull(message = "Product ID is required")
    private Long productId;

    @NotNull(message = "Rating is required")
    @Min(value = 1, message = "Rating must be at least 1")
    @Max(value = 5, message = "Rating must be at most 5")
    private Integer rating;

    @Size(max = 1000, message = "Comment must not exceed 1000 characters")
    private String comment;  // optional
}

// Response DTO: chọn lọc chỉ cần thiết (không expose entity trực tiếp)
@Data
@Builder
@JsonInclude(JsonInclude.Include.NON_NULL)
public class ReviewResponse {
    private Long id;
    private Long productId;
    private Long userId;
    private Integer rating;
    private String comment;
    private LocalDateTime createdAt;
}
```

### Step 2.5 — Mapper (MapStruct)

```java
@Mapper(componentModel = "spring")
public interface ReviewMapper {

    @Mapping(source = "product.id", target = "productId")
    ReviewResponse toResponse(ProductReview entity);

    List<ReviewResponse> toResponseList(List<ProductReview> entities);

    // RequestDTO → Entity: manual hoặc map method
    default ProductReview toEntity(CreateReviewRequest request, Product product, Long userId) {
        return ProductReview.builder()
            .product(product)
            .userId(userId)
            .rating(request.getRating())
            .comment(request.getComment())
            .build();
    }
}
```

### Step 2.6 — Service

```java
public interface ProductReviewService {
    ReviewResponse createReview(Long productId, CreateReviewRequest request, Long userId);
    Page<ReviewResponse> getReviews(Long productId, Pageable pageable);
    ReviewResponse updateReview(Long reviewId, UpdateReviewRequest request, Long userId);
    void deleteReview(Long reviewId, Long userId);
}

@Service
@RequiredArgsConstructor
@Slf4j
@Transactional  // default: applies to all methods
public class ProductReviewServiceImpl implements ProductReviewService {

    private final ProductReviewRepository reviewRepository;
    private final ProductRepository productRepository;
    private final ReviewMapper reviewMapper;
    private final ApplicationEventPublisher eventPublisher;

    @Override
    public ReviewResponse createReview(Long productId, CreateReviewRequest request, Long userId) {
        log.info("Creating review for product: {} by user: {}", productId, userId);

        // 1. Validate: product exists
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ResourceNotFoundException("Product", productId));

        // 2. Business rule: one review per user per product
        if (reviewRepository.existsByProductIdAndUserIdAndDeletedAtIsNull(productId, userId)) {
            throw new BusinessException("User already reviewed this product");
        }

        // 3. Create entity
        ProductReview review = reviewMapper.toEntity(request, product, userId);

        // 4. Save
        ProductReview saved = reviewRepository.save(review);
        log.info("Review created with id: {}", saved.getId());

        // 5. Publish event (async side effects: update product rating)
        eventPublisher.publishEvent(new ReviewCreatedEvent(saved));

        // 6. Return response
        return reviewMapper.toResponse(saved);
    }

    @Override
    @Transactional(readOnly = true)  // optimize: no dirty check
    public Page<ReviewResponse> getReviews(Long productId, Pageable pageable) {
        return reviewRepository.findByProductIdAndDeletedAtIsNull(productId, pageable)
            .map(reviewMapper::toResponse);
    }

    @Override
    public void deleteReview(Long reviewId, Long userId) {
        ProductReview review = reviewRepository.findByIdAndDeletedAtIsNull(reviewId)
            .orElseThrow(() -> new ResourceNotFoundException("Review", reviewId));

        // Authorization: only owner can delete
        if (!review.getUserId().equals(userId)) {
            throw new AccessDeniedException("Cannot delete another user's review");
        }

        // Soft delete
        review.setDeletedAt(LocalDateTime.now());
        reviewRepository.save(review);
        log.info("Review {} soft-deleted by user {}", reviewId, userId);
    }
}
```

### Step 2.7 — Controller

```java
@RestController
@RequestMapping("/api/v1/reviews")
@RequiredArgsConstructor
@Slf4j
@Tag(name = "Reviews", description = "Product review management")
public class ProductReviewController {

    private final ProductReviewService reviewService;

    @PostMapping
    @PreAuthorize("hasAuthority('SCOPE_reviews:write')")
    @Operation(summary = "Create a product review")
    public ResponseEntity<APIResponse<ReviewResponse>> createReview(
            @Valid @RequestBody CreateReviewRequest request,
            @AuthenticationPrincipal Jwt jwt) {

        Long userId = Long.parseLong(jwt.getSubject());
        ReviewResponse review = reviewService.createReview(request.getProductId(), request, userId);
        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(APIResponse.created(review));
    }

    @GetMapping
    @Operation(summary = "Get reviews for a product")
    public ResponseEntity<APIResponse<Page<ReviewResponse>>> getReviews(
            @RequestParam Long productId,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size,
            @RequestParam(defaultValue = "createdAt,desc") String[] sort) {

        Pageable pageable = PageRequest.of(page, size, Sort.by(sort));
        return ResponseEntity.ok(
            APIResponse.success(reviewService.getReviews(productId, pageable))
        );
    }

    @DeleteMapping("/{reviewId}")
    @PreAuthorize("hasAuthority('SCOPE_reviews:write')")
    public ResponseEntity<APIResponse<Void>> deleteReview(
            @PathVariable Long reviewId,
            @AuthenticationPrincipal Jwt jwt) {

        Long userId = Long.parseLong(jwt.getSubject());
        reviewService.deleteReview(reviewId, userId);
        return ResponseEntity.ok(APIResponse.success(null));
    }
}
```

---

## PHASE 3: TESTING

> Test TRƯỚC KHI nghĩ đến deployment.

### Step 3.1 — Unit Tests (Service layer)

```java
@ExtendWith(MockitoExtension.class)
class ProductReviewServiceTest {

    @Mock ProductReviewRepository reviewRepository;
    @Mock ProductRepository productRepository;
    @Mock ReviewMapper reviewMapper;
    @Mock ApplicationEventPublisher eventPublisher;
    @InjectMocks ProductReviewServiceImpl service;

    // === Happy Path ===

    @Test
    @DisplayName("createReview: should create and return review when valid")
    void createReview_WithValidData_ShouldReturnReview() {
        // Given
        Long productId = 1L, userId = 99L;
        Product product = Product.builder().id(productId).build();
        CreateReviewRequest request = CreateReviewRequest.builder()
            .productId(productId).rating(4).comment("Great!").build();
        ProductReview savedReview = ProductReview.builder().id(10L).build();
        ReviewResponse expectedResponse = ReviewResponse.builder().id(10L).build();

        when(productRepository.findById(productId)).thenReturn(Optional.of(product));
        when(reviewRepository.existsByProductIdAndUserIdAndDeletedAtIsNull(productId, userId))
            .thenReturn(false);
        when(reviewRepository.save(any())).thenReturn(savedReview);
        when(reviewMapper.toResponse(savedReview)).thenReturn(expectedResponse);

        // When
        ReviewResponse result = service.createReview(productId, request, userId);

        // Then
        assertThat(result).isNotNull();
        assertThat(result.getId()).isEqualTo(10L);
        verify(eventPublisher).publishEvent(any(ReviewCreatedEvent.class));
    }

    // === Error Cases ===

    @Test
    @DisplayName("createReview: should throw when product not found")
    void createReview_WhenProductNotFound_ShouldThrowResourceNotFoundException() {
        when(productRepository.findById(anyLong())).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.createReview(999L, new CreateReviewRequest(), 1L))
            .isInstanceOf(ResourceNotFoundException.class)
            .hasMessageContaining("Product");
    }

    @Test
    @DisplayName("createReview: should throw when user already reviewed")
    void createReview_WhenAlreadyReviewed_ShouldThrowBusinessException() {
        Product product = Product.builder().id(1L).build();
        when(productRepository.findById(1L)).thenReturn(Optional.of(product));
        when(reviewRepository.existsByProductIdAndUserIdAndDeletedAtIsNull(1L, 1L))
            .thenReturn(true);

        assertThatThrownBy(() -> service.createReview(1L, new CreateReviewRequest(), 1L))
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("already reviewed");
    }

    @Test
    @DisplayName("deleteReview: should throw 403 when user is not owner")
    void deleteReview_WhenNotOwner_ShouldThrowAccessDenied() {
        ProductReview review = ProductReview.builder().id(1L).userId(99L).build();
        when(reviewRepository.findByIdAndDeletedAtIsNull(1L)).thenReturn(Optional.of(review));

        assertThatThrownBy(() -> service.deleteReview(1L, 1L)) // userId=1, but owner=99
            .isInstanceOf(AccessDeniedException.class);
    }
}
```

### Step 3.2 — Integration Tests (Controller layer)

```java
@SpringBootTest
@AutoConfigureMockMvc
@Transactional
class ProductReviewControllerIntegrationTest {

    @Autowired MockMvc mockMvc;
    @Autowired ObjectMapper objectMapper;

    @Test
    @WithMockJwt(subject = "user-1", scopes = "reviews:write")
    void createReview_WithValidData_ShouldReturn201() throws Exception {
        CreateReviewRequest request = CreateReviewRequest.builder()
            .productId(1L).rating(4).comment("Great product!").build();

        mockMvc.perform(post("/api/v1/reviews")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.status").value(201))
            .andExpect(jsonPath("$.data.id").isNumber())
            .andExpect(jsonPath("$.data.rating").value(4));
    }

    @Test
    void createReview_WithoutAuth_ShouldReturn401() throws Exception {
        mockMvc.perform(post("/api/v1/reviews")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{}"))
            .andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockJwt(subject = "user-1", scopes = "reviews:write")
    void createReview_WithInvalidRating_ShouldReturn400() throws Exception {
        CreateReviewRequest request = CreateReviewRequest.builder()
            .productId(1L).rating(6).build(); // rating > 5!

        mockMvc.perform(post("/api/v1/reviews")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.error").value("VALIDATION_ERROR"));
    }
}
```

### Step 3.3 — Test Coverage Check

```bash
# Run tests + generate coverage report:
mvn clean test jacoco:report

# View coverage report:
# target/site/jacoco/index.html

# Target coverage (see: unit_testing_best_practices.md Part 7):
# Service layer :  ≥ 80%
# Controller layer: ≥ 70%
# Utility/Mapper: ≥ 60%

# Run SonarLint check (see: sonarqube_compliance.md):
# 0 Critical/Blocker issues
# 0 New Bugs / Vulnerabilities
# 0 S106 (System.out), 0 S2076 (SQL injection), 0 S2259 (NPE)

# Test checklist (F.I.R.S.T - see: unit_testing_best_practices.md):
# □ Fast (<100ms per unit test)
# □ Independent (no shared state)
# □ Repeatable (no real clock/random deps - use Clock injection)
# □ Self-Validating (no System.out in tests, use assertions)
# □ Named: method_Scenario_ExpectedBehavior()
```

---

## PHASE 4: CODE REVIEW PREP

### Self-Review Checklist

```
Mở PR và tự review trước khi request người khác:

CORRECTNESS:
  □ Acceptance criteria tất cả đều có test case?
  □ Edge cases được handle?
  □ Business logic khớp với yêu cầu?

CODE QUALITY:
  □ Không có System.out.println (chỉ @Slf4j log)
  □ Constructor injection (không @Autowired field)
  □ @Valid trên tất cả DTO parameters
  □ ResponseEntity<APIResponse<T>> wrapper
  □ Service có interface riêng
  □ Không hardcode strings/numbers → constants

SECURITY:
  □ Authorization check trong service (không chỉ ở controller)
  □ User chỉ access được data của mình (BOLA check)
  □ Sensitive data không log ra
  □ SQL injection không thể xảy ra (JPA parameterized)

DATABASE:
  □ Migration Flyway có version đúng không?
  □ Indexes đủ không (FK, search fields)?
  □ @Transactional(readOnly=true) cho queries?
  □ Không có N+1 problem (dùng @EntityGraph hoặc JOIN FETCH)?

TESTING:
  □ Unit test service: happy path + all error cases
  □ Integration test controller: happy path + auth errors
  □ Test coverage > 70%

OBSERVABILITY:
  □ Log đủ ở INFO level (create/update/delete)
  □ Log DEBUG cho detail (chỉ dev)
  □ Error log có đủ context

BACKWARD COMPATIBILITY:
  □ Breaking API change? Có versioning không?
  □ DB migration backward compatible không?
  □ Config change có default value không?
```

### PR Description Template

```markdown
## Summary
[Mô tả ngắn gọn tính năng trong 1-2 câu]

## Changes
- [ ] New endpoint: POST /api/v1/reviews
- [ ] New entity: ProductReview
- [ ] Flyway migration: V5__create_product_reviews.sql
- [ ] Event: ReviewCreatedEvent → updates product rating async

## Testing
- Unit tests: ProductReviewServiceTest (8 test cases)
- Integration tests: ProductReviewControllerIntegrationTest (5 test cases)
- Coverage: 82%

## Breaking Changes
- None / [mô tả nếu có]

## Checklist
- [x] Tests pass
- [x] No SonarLint issues
- [x] Self-reviewed
- [x] Documentation updated (if API change)
```

---

## PHASE 5: PRE-DEPLOYMENT CHECKLIST

```
LOCAL:
  □ mvn clean test → all tests pass
  □ mvn spring-boot:run → app starts without errors
  □ Manual test happy path locally (curl/Postman)
  □ Check application.yml for prod-specific configs

DB MIGRATION:
  □ Migration runs cleanly on clean DB
  □ Migration is backward compatible (can rollback without downtime?)
  □ No DROP TABLE / DROP COLUMN in production (use rename + keep old)

CONFIG:
  □ New env vars documented (README / DevOps team notified)
  □ Default values provided for optional configs
  □ Secrets via env vars / Vault (KHÔNG commit vào code)

FEATURE FLAG (nếu cần):
  □ Risk cao? → wrap trong feature flag
  □ @ConditionalOnProperty(name = "feature.reviews.enabled", havingValue = "true")

PERFORMANCE:
  □ Query không gây full table scan (EXPLAIN ANALYZE)
  □ Không có N+1 queries
  □ Có pagination cho list endpoints
  □ Cache cho read-heavy endpoints
```

---

## PHASE 6: DEPLOYMENT

```bash
# 1. Merge to main / release branch
git checkout main
git merge --no-ff feature/product-reviews
git tag -a v1.2.0 -m "Add product reviews feature"

# 2. Build Docker image
docker build -t myapp:v1.2.0 .
docker push registry/myapp:v1.2.0

# 3. Deploy (K8s rolling update)
kubectl set image deployment/myapp myapp=registry/myapp:v1.2.0
kubectl rollout status deployment/myapp

# 4. Verify deployment
kubectl get pods -l app=myapp
curl https://api.example.com/actuator/health

# 5. Monitor for 15 minutes sau deploy:
# □ Error rate không tăng (Grafana)
# □ Latency p99 không tăng
# □ DB errors không có
# □ Kafka consumers không lag

# 6. Rollback nếu cần:
kubectl rollout undo deployment/myapp
```

---

## COMMON PITFALLS (Học từ mistakes)

```
❌ 1. N+1 Query Problem
   Symptom: 1 request → 101 DB queries (1 + N product queries)
   Fix: @EntityGraph / JOIN FETCH / Batch fetching

❌ 2. Missing Index
   Symptom: slow queries khi data lớn
   Fix: EXPLAIN ANALYZE, add index on FK + search fields

❌ 3. Race Condition (Double submit)
   Symptom: user nhấn 2 lần → 2 records tạo ra
   Fix: Unique constraint DB + Idempotency key trong request

❌ 4. No Authorization at Service Layer
   Symptom: user A xóa được review của user B
   Fix: Check userId trong service (không chỉ @PreAuthorize scope)

❌ 5. Hardcoded User ID (Security Bug)
   Symptom: user_id lấy từ request body thay vì JWT
   Fix: LUÔN lấy userId từ JWT: jwt.getSubject()

❌ 6. Swallowing Exceptions
   Symptom: catch(Exception e) { log.error() } không rethrow
   Fix: Rethrow hoặc convert sang business exception

❌ 7. Breaking DB Migration
   Symptom: DROP COLUMN → old version app crash
   Fix: Deprecate column → remove sau khi all versions updated

❌ 8. Returning Entity Instead of DTO
   Symptom: @Entity expose password/internal fields in API response
   Fix: LUÔN map sang DTO trước khi return từ controller

❌ 9. Missing Pagination
   Symptom: /reviews returns 1M records → OOM
   Fix: LUÔN có Pageable + @RequestParam(defaultValue = "20") int size

❌ 10. Blocking Thread for Async Work
   Symptom: email sending blocks HTTP thread → slow response
   Fix: @Async @EventListener hoặc publish to Kafka
```

---

## USAGE

```
Khi nhận ticket phát triển tính năng, chạy:

/feature-dev
Feature: [mô tả tính năng]
Target service: [tên service]
```

Đi từ **Phase 0 → Phase 6** theo thứ tự.  
Phase 0 và Phase 3 (Testing) **KHÔNG ĐƯỢC BỎ QUA**.
