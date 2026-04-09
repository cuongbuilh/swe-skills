---
name: programming_principles_patterns
description: |
  Tổng hợp đầy đủ các nguyên lý lập trình (SOLID, DRY, KISS, YAGNI, GRASP, LoD)
  và 23 GoF Design Patterns với Java/Spring Boot examples thực tế.
  Sources: refactoring.guru, GoF Book, community best practices.
---

# Programming Principles & Design Patterns

> Sources: refactoring.guru/design-patterns | GoF (Gang of Four) Book  
> Context: Java 21 + Spring Boot 3.x

---

## PART 1: PROGRAMMING PRINCIPLES

### 1.1 SOLID (5 Nguyên lý OOP)

#### S — Single Responsibility Principle (SRP)
> "A class should have only ONE reason to change"

```java
// ❌ Vi phạm SRP: 1 class làm 3 việc
public class UserManager {
    public User findById(Long id) { ... }          // data access
    public String generateReport(User user) { ... } // reporting
    public void sendWelcomeEmail(User user) { ... } // notification
}

// ✅ Tuân thủ SRP: mỗi class 1 trách nhiệm
public class UserRepository   { User findById(Long id) { ... } }
public class UserReportService { String generateReport(User u) { ... } }
public class UserNotifier      { void sendWelcomeEmail(User u) { ... } }

// Spring tự nhiên thúc đẩy SRP qua:
@Repository → 1 mục đích: data access
@Service    → 1 mục đích: business logic
@Controller → 1 mục đích: HTTP routing
```

**Dấu hiệu vi phạm:** Class có nhiều hơn 1 lý do để thay đổi; method quá dài; class có nhiều import không liên quan.

---

#### O — Open/Closed Principle (OCP)
> "Open for extension, Closed for modification"

```java
// ❌ Vi phạm OCP: thêm loại mới phải sửa code cũ
public class AreaCalculator {
    public double calculate(Object shape) {
        if (shape instanceof Circle c)     return Math.PI * c.radius() * c.radius();
        if (shape instanceof Rectangle r)  return r.width() * r.height();
        // Thêm Triangle → phải sửa class này!
    }
}

// ✅ Tuân thủ OCP: thêm loại mới = thêm class mới, không sửa cũ
public interface Shape { double area(); }

public record Circle(double radius) implements Shape {
    public double area() { return Math.PI * radius * radius; }
}
public record Rectangle(double w, double h) implements Shape {
    public double area() { return w * h; }
}
public record Triangle(double base, double height) implements Shape {  // THÊM MỚI
    public double area() { return 0.5 * base * height; }              // không sửa Shape!
}

public class AreaCalculator {
    public double calculate(Shape shape) { return shape.area(); } // không bao giờ thay đổi
}

// Spring OCP pattern: Strategy với Map injection
@Component("STRIPE")   class StripePayment  implements PaymentProcessor { ... }
@Component("PAYPAL")   class PaypalPayment  implements PaymentProcessor { ... }
@Component("VNPAY")    class VNPayPayment   implements PaymentProcessor { ... } // thêm mới
// PaymentService KHÔNG thay đổi khi thêm provider mới!
```

---

#### L — Liskov Substitution Principle (LSP)
> "Subtypes must be substitutable for their base types"

```java
// ❌ Vi phạm LSP: Penguin không thể fly, nhưng extends Bird
public class Bird     { public void fly() { /* flap wings */ } }
public class Penguin  extends Bird {
    @Override
    public void fly() { throw new UnsupportedOperationException("Penguins can't fly!"); }
}
// Caller bị break nếu dùng Penguin thay vì Bird!

// ✅ Tuân thủ LSP: tách interface đúng
public interface Bird       { void eat(); }
public interface FlyingBird extends Bird { void fly(); }

public class Eagle   implements FlyingBird { public void fly() { ... } public void eat() { ... } }
public class Penguin implements Bird       { public void eat() { ... } } // không có fly()

// Test LSP: "Nếu thay Base bằng Derived, chương trình vẫn chạy đúng?"
// Rectangle → Square violation (classic example):
// Rectangle có setWidth() và setHeight() độc lập
// Square kế thừa nhưng w phải = h → vi phạm expectation của Rectangle
```

**Dấu hiệu vi phạm:** Override method ném `UnsupportedOperationException`; strengthen preconditions; weaken postconditions.

---

#### I — Interface Segregation Principle (ISP)
> "Clients should not be forced to depend on interfaces they don't use"

```java
// ❌ Vi phạm ISP: fat interface
public interface Worker {
    void work();
    void eat();
    void sleep();
}
// Robot implements Worker → phải implement eat() và sleep() dù không cần!

// ✅ Tuân thủ ISP: small, focused interfaces
public interface Workable  { void work(); }
public interface Eatable   { void eat(); }
public interface Sleepable { void sleep(); }

public class Human implements Workable, Eatable, Sleepable { ... }
public class Robot implements Workable { ... } // chỉ implement cái cần

// Spring Repository segregation:
public interface UserReadRepository  { Optional<User> findById(Long id); }
public interface UserWriteRepository { User save(User user); }
public interface UserRepository extends UserReadRepository, UserWriteRepository, JpaRepository<User, Long> {}
```

---

#### D — Dependency Inversion Principle (DIP)
> "Depend on abstractions, not concretions"

```java
// ❌ Vi phạm DIP: high-level depends on low-level
public class OrderService {
    private MySQLOrderRepository repo = new MySQLOrderRepository(); // concrete!
    // Muốn đổi sang MongoDB → phải sửa OrderService!
}

// ✅ Tuân thủ DIP: depend on abstraction, inject concrete
public interface OrderRepository { Order save(Order order); Optional<Order> findById(Long id); }

@Repository
public class MySQLOrderRepository  implements OrderRepository { ... }
@Repository
public class MongoOrderRepository  implements OrderRepository { ... } // có thể swap

@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository; // interface, not concrete!
    // Spring injects the actual impl via DI
}

// Rule: "Program to an interface, not an implementation"
```

---

### 1.2 DRY — Don't Repeat Yourself

```
"Every piece of KNOWLEDGE must have a single, unambiguous representation in a system"

Note: DRY is about KNOWLEDGE, not just code!
  ✓ Duplicate code → extract to method/class
  ✓ Duplicate data → single source of truth
  ✓ Duplicate logic → shared service/utility
  ✓ Duplicate config → centralized config
```

```java
// ❌ DRY violation: same validation in 3 places
// UserController:
if (email == null || !email.matches(".*@.*")) throw new BadRequestException("Invalid email");
// ProductController:
if (email == null || !email.matches(".*@.*")) throw new BadRequestException("Invalid email");
// OrderController:
if (email == null || !email.matches(".*@.*")) throw new BadRequestException("Invalid email");

// ✅ DRY: Bean Validation annotation (eliminates validation code entirely!)
public class CreateUserRequest {
    @NotNull @Email(message = "Invalid email format")
    private String email;
}
// Validation handled automatically by Spring + Jackson

// ✅ DRY: Extract utility
public class EmailValidator {
    private static final String REGEX = "^[\\w.-]+@[\\w.-]+\\.[a-zA-Z]{2,}$";
    public static boolean isValid(String email) {
        return email != null && email.matches(REGEX);
    }
}
```

**Cảnh báo DRY:**
- "3 strikes" rule: 1 lần = OK, 2 lần = nhớ, 3 lần = extract
- Over-DRY = wrong abstraction (WET: Wrong Extraction Trauma)
- Đôi khi duplicate tốt hơn wrong abstraction

---

### 1.3 KISS — Keep It Simple, Stupid

```
"Most systems work best if kept simple"
"Simple ≠ easy. Simple = not complex"
```

```java
// ❌ Over-engineered (KISS violation)
public abstract class AbstractPaymentProcessorFactoryBuilderStrategy<T extends Transactable> {
    protected abstract PaymentProcessor<T> buildProcessor(T transaction);
    public PaymentResult processTransaction(T t) { return buildProcessor(t).process(t); }
}
// (3 feature requests later, this might make sense. NOT NOW!)

// ✅ KISS: Start simple
@Service
public class PaymentService {
    public PaymentResult process(Payment payment) {
        validatePayment(payment);
        return stripeClient.charge(payment);
    }
}
// Add complexity ONLY when there's a real need

// KISS in code:
// ✅ Simple: if (isAdmin) doX();
// ❌ Complex: doX() only if User's AccessMatrix contains ACL_ADMIN_FLAG
```

**KISS rules:**
- Nếu có thể giải thích bằng 1 câu đơn giản → OK
- Nếu cần vẽ diagram mới hiểu → RED FLAG
- Simple code > clever code mọi lúc
- Don't optimize prematurely

---

### 1.4 YAGNI — You Aren't Gonna Need It

```
"Always implement things when you actually NEED them,
 never when you just FORESEE that you need them."
        — Ron Jeffries (XP)
```

```java
// ❌ YAGNI violation: "just in case" code
public class UserService {
    // "We might need multi-currency someday"
    private Currency currency = Currency.USD;
    private Map<String, ExchangeRate> exchangeRates;  // never used!
    private boolean internationalMode;                  // never used!

    // "We might need to support different DB engines"
    public abstract void persist(User user);            // 1 DB type today!
}

// ✅ YAGNI: implement ONLY what's needed NOW
public class UserService {
    public User createUser(CreateUserRequest request) {
        // just what's needed today
        User user = User.builder()
            .email(request.getEmail())
            .name(request.getName())
            .build();
        return userRepository.save(user);
    }
}
// Add currency support WHEN the requirement arrives
```

**YAGNI principle:**
- Không implement feature "for the future"
- Không add parameter "just in case"
- Không build abstraction trước khi cần 3 concrete cases
- Cost of wrong abstraction >> cost of refactoring later

---

### 1.5 Law of Demeter (LoD) — "Don't Talk to Strangers"

```
"An object should only talk to its immediate friends"
A method should only call methods of:
  1. The object itself (this)
  2. Objects passed as parameters
  3. Objects created inside the method
  4. Direct fields of the object
```

```java
// ❌ Vi phạm LoD: "train wreck"
// UserController biết quá nhiều về internal structure!
String city = order.getCustomer().getAddress().getCity().getName();

// ❌ Hậu quả: nếu Address structure thay đổi → UserController bị break!

// ✅ Tuân thủ LoD: expose behavior, not structure
// Trong Order class:
public String getCustomerCity() {
    return customer.getCity(); // hides intermediate chain
}
// Trong Customer class:
public String getCity() {
    return address.getCity(); // hides Address internals
}

// Caller chỉ biết:
String city = order.getCustomerCity(); // clean, one hop

// Spring/DDD: Aggregate Root pattern implements LoD naturally
// Only access Order through OrderRepository, not LineItem directly
```

---

### 1.6 GRASP (General Responsibility Assignment Software Patterns)

```
9 patterns for assigning responsibilities to classes:

1. Information Expert
   → Assign responsibility to class that HAS the info
   → Example: Order.calculateTotal() not OrderService.calculate(order)

2. Creator
   → B creates A if: B contains A, B aggregates A, B uses A closely
   → Example: OrderFactory creates Order (not UserService)

3. Controller
   → Use facade/controller for system events
   → Spring @Controller implements this

4. Low Coupling
   → Minimize class dependencies
   → DI + interfaces achieve this

5. High Cohesion
   → Class methods all related to one purpose
   → Opposite of "God class"

6. Polymorphism
   → Use polymorphism instead of if/switch on type
   → Shape.area() not: if circle ... else if rectangle ...

7. Indirection
   → Intermediate object to decouple
   → Service layer between Controller and Repository

8. Pure Fabrication
   → Invented class for cohesion (doesn't map to domain concept)
   → EmailSender, PasswordHasher, AuditLogger

9. Protected Variations
   → Wrap volatile points with stable interfaces
   → PaymentProcessor interface protects against payment provider changes
```

---

### 1.7 QUICK PRINCIPLES REFERENCE

```
Principle   │ One-liner                              │ Violation Sign
────────────┼────────────────────────────────────────┼──────────────────────────
SRP         │ 1 class = 1 job                        │ "and" in class name/purpose
OCP         │ Extend, don't modify                   │ switch/if on type chains
LSP         │ Subtype = drop-in replacement          │ UnsupportedOperationException
ISP         │ Small focused interfaces               │ empty/throwing implements
DIP         │ Depend on abstractions                 │ "new ConcreteClass()" in service
DRY         │ No duplicate knowledge                 │ copy-paste code
KISS        │ Simplest solution that works           │ over-engineering
YAGNI       │ Build only what's needed now           │ "just in case" code
LoD         │ Talk only to direct friends            │ a.b().c().d() chains
GRASP       │ Right responsibility, right class      │ misplaced logic
```

---

## PART 2: DESIGN PATTERNS (GoF — 23 Patterns)

> "Design patterns are solutions to recurring problems in software design"
> — Gang of Four (Gamma, Helm, Johnson, Vlissides)

### Category Overview
```
CREATIONAL (5):   How objects are CREATED
  Singleton, Builder, Factory Method, Abstract Factory, Prototype

STRUCTURAL (7):   How objects are COMPOSED
  Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy

BEHAVIORAL (11):  How objects COMMUNICATE
  Strategy, Observer, Command, Template Method, State, Iterator,
  Chain of Responsibility, Mediator, Memento, Visitor, Interpreter
```

---

## CREATIONAL PATTERNS

### 2.1 Singleton
> "Ensure only one instance exists"

```java
// Spring managed Singleton (PREFERRED - don't roll your own):
@Service // default scope = singleton within Spring context
public class EmailService { ... }
// Spring guarantees one instance per application context

// Thread-safe Singleton (when needed outside Spring):
public class DatabaseConnectionPool {
    private static volatile DatabaseConnectionPool INSTANCE;

    private DatabaseConnectionPool() {}

    public static DatabaseConnectionPool getInstance() {
        if (INSTANCE == null) {
            synchronized (DatabaseConnectionPool.class) {
                if (INSTANCE == null) {                    // double-checked locking
                    INSTANCE = new DatabaseConnectionPool();
                }
            }
        }
        return INSTANCE;
    }
}

// Modern Java: Enum Singleton (best, thread-safe, serialization-safe)
public enum AppConfig {
    INSTANCE;
    private final String dbUrl = System.getenv("DB_URL");
    public String getDbUrl() { return dbUrl; }
}
// Usage: AppConfig.INSTANCE.getDbUrl()
```

**Khi dùng:** Shared resource (connection pool, config, logger, cache manager)  
**Spring:** Default scope = singleton. No need to implement manually.

---

### 2.2 Builder
> "Construct complex objects step by step"

```java
// Lombok @Builder (most used in practice):
@Data
@Builder
@NoArgsConstructor @AllArgsConstructor
public class EmailMessage {
    private String from;
    private List<String> to;
    private List<String> cc;
    private String subject;
    private String body;
    private boolean html;
    private List<Attachment> attachments;
}

// Usage: clean, readable, no telescoping constructors
EmailMessage email = EmailMessage.builder()
    .from("noreply@app.com")
    .to(List.of("user@example.com"))
    .subject("Order Confirmed")
    .body("<h1>Your order is confirmed!</h1>")
    .html(true)
    .build();

// Manual Builder (when Lombok not available):
public class QueryBuilder {
    private String table;
    private List<String> conditions = new ArrayList<>();
    private int limit = 100;

    public QueryBuilder from(String table) {
        this.table = table;
        return this;
    }
    public QueryBuilder where(String condition) {
        conditions.add(condition);
        return this;  // fluent interface
    }
    public QueryBuilder limit(int n) {
        this.limit = n;
        return this;
    }
    public String build() {
        String where = conditions.isEmpty() ? "" : " WHERE " + String.join(" AND ", conditions);
        return "SELECT * FROM " + table + where + " LIMIT " + limit;
    }
}

// Usage:
String sql = new QueryBuilder()
    .from("users")
    .where("active = true")
    .where("age > 18")
    .limit(50)
    .build();
```

**Khi dùng:** Object có nhiều optional parameters; avoid telescoping constructors; immutable objects.

---

### 2.3 Factory Method
> "Define interface for creating object, let subclasses decide which class to instantiate"

```java
// Spring-idiomatic Factory với Map injection (BEST PATTERN):
public interface NotificationSender {
    void send(Notification notification);
    String getChannel(); // "EMAIL", "SMS", "PUSH"
}

@Component
public class EmailNotificationSender implements NotificationSender {
    public void send(Notification n) { /* send email */ }
    public String getChannel() { return "EMAIL"; }
}

@Component
public class SmsNotificationSender implements NotificationSender {
    public void send(Notification n) { /* send SMS */ }
    public String getChannel() { return "SMS"; }
}

@Service
@RequiredArgsConstructor
public class NotificationService {
    private final List<NotificationSender> senders;

    // Build map once at startup:
    private Map<String, NotificationSender> senderMap;

    @PostConstruct
    public void init() {
        senderMap = senders.stream()
            .collect(Collectors.toMap(NotificationSender::getChannel, s -> s));
    }

    public void send(String channel, Notification notification) {
        NotificationSender sender = senderMap.getOrDefault(channel,
            senderMap.get("EMAIL")); // fallback
        sender.send(notification);
    }
}
// Add new channel = add new @Component. NotificationService không đổi! (OCP)
```

---

### 2.4 Abstract Factory
> "Create families of related objects without specifying their concrete classes"

```java
// UI Toolkit example (classic):
// Factory for creating related objects (Button + Checkbox) that work together
public interface UIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

@Component("WINDOWS")
public class WindowsUIFactory implements UIFactory {
    public Button   createButton()   { return new WindowsButton(); }
    public Checkbox createCheckbox() { return new WindowsCheckbox(); }
}

@Component("MAC")
public class MacUIFactory implements UIFactory {
    public Button   createButton()   { return new MacButton(); }
    public Checkbox createCheckbox() { return new MacCheckbox(); }
}

// Real Spring example: DataSource factory per environment
@Configuration
public class DataSourceConfig {
    @Bean
    @Profile("prod")
    public DataSource prodDataSource() { return new HikariDataSource(prodConfig()); }

    @Bean
    @Profile("test")
    public DataSource testDataSource() { return new EmbeddedDatabaseBuilder().build(); }
}
```

**Khi dùng:** System phải work với many families of related products; tránh couple với concrete product classes.

---

### 2.5 Prototype
> "Copy existing objects without making code dependent on their classes"

```java
// Java built-in: Cloneable (avoid) or copy constructor (prefer)
// Copy constructor (safest):
public class UserProfile {
    private String name;
    private List<String> roles;
    private Map<String, String> preferences;

    // Copy constructor (deep copy)
    public UserProfile(UserProfile other) {
        this.name = other.name;                          // String immutable, safe
        this.roles = new ArrayList<>(other.roles);       // deep copy list
        this.preferences = new HashMap<>(other.preferences); // deep copy map
    }
}

// Usage: create default templates, clone and customize
UserProfile adminTemplate = new UserProfile("", List.of("ADMIN"), Map.of("theme", "dark"));
UserProfile newAdmin = new UserProfile(adminTemplate); // copy
newAdmin.setName("John");                              // customize

// Lombok @Builder.toBuilder() for easy prototype:
@Builder(toBuilder = true)  // enables .toBuilder()
public class Order { ... }

Order original  = Order.builder().customerId("c1").status(PENDING).build();
Order duplicate = original.toBuilder().status(PROCESSING).build(); // clone + modify
```

---

## STRUCTURAL PATTERNS

### 2.6 Adapter
> "Convert incompatible interface to one clients expect"

```java
// Scenario: Integrate legacy payment system with new interface
// New interface (what our system expects):
public interface PaymentGateway {
    PaymentResult charge(PaymentRequest request);
}

// Legacy system (can't modify):
public class LegacyPaymentAPI {
    public String processPayment(String cardNum, double amount, String currency) { ... }
    public boolean refundTransaction(String txId) { ... }
}

// Adapter: wraps legacy, exposes new interface
@Component
public class LegacyPaymentAdapter implements PaymentGateway {
    private final LegacyPaymentAPI legacyAPI;

    @Override
    public PaymentResult charge(PaymentRequest request) {
        // translate new → legacy format
        String result = legacyAPI.processPayment(
            request.getCardNumber(),
            request.getAmount().doubleValue(),
            request.getCurrency().getCode()
        );
        // translate legacy result → new format
        return PaymentResult.of(result);
    }
}

// Real Spring examples of Adapter pattern:
// HandlerAdapter: adapts different controller types to DispatcherServlet
// MessageConverter: adapts between HTTP body and Java objects
```

---

### 2.7 Decorator
> "Attach additional responsibilities to object dynamically"

```java
// Base interface:
public interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(Long id);
}

// Real implementation:
@Repository
public class JpaOrderRepository implements OrderRepository { ... }

// Decorator: adds caching (wraps JpaOrderRepository)
@Primary // this decorator will be injected instead of JPA directly
@RequiredArgsConstructor
public class CachingOrderRepository implements OrderRepository {
    private final JpaOrderRepository delegate;
    private final Map<Long, Order> cache = new ConcurrentHashMap<>();

    @Override
    public Order save(Order order) {
        Order saved = delegate.save(order);
        cache.put(saved.getId(), saved); // populate cache
        return saved;
    }

    @Override
    public Optional<Order> findById(Long id) {
        return Optional.ofNullable(
            cache.computeIfAbsent(id, delegate::findById  // load if miss
                .andThen(opt -> opt.orElse(null))::apply)
        );
    }
}

// More practical: Spring @Cacheable (Spring IS a Decorator framework!)
@Service
public class OrderService {
    @Cacheable(value = "orders", key = "#id")            // decorator: caching
    public OrderDTO findById(Long id) { ... }

    @Transactional                                        // decorator: transaction
    @PreAuthorize("hasRole('ADMIN')")                    // decorator: security
    public void deleteOrder(Long id) { ... }
}
// @Transactional + @Cacheable + @PreAuthorize = Spring decorators via AOP Proxy!
```

---

### 2.8 Facade
> "Provide simplified interface to complex subsystem"

```java
// Complex subsystem:
class InventoryService     { boolean reserveStock(Long productId, int qty) { ... } }
class PaymentService       { PaymentResult processPayment(Payment p) { ... } }
class ShippingService      { ShipmentLabel createShipment(Order o) { ... } }
class NotificationService  { void notifyCustomer(String email, String msg) { ... } }
class AuditService         { void log(String event, Object data) { ... } }

// Facade: unified interface for complex order flow
@Service
@RequiredArgsConstructor
@Slf4j
public class OrderFacade {  // ← the Facade
    private final InventoryService inventoryService;
    private final PaymentService paymentService;
    private final ShippingService shippingService;
    private final NotificationService notificationService;
    private final AuditService auditService;

    // Client only needs to call this ONE method:
    @Transactional
    public OrderConfirmation placeOrder(PlaceOrderRequest request) {
        // Facade coordinates the complexity:
        boolean reserved = inventoryService.reserveStock(request.getProductId(), request.getQty());
        if (!reserved) throw new OutOfStockException();

        PaymentResult payment = paymentService.processPayment(request.getPayment());
        if (!payment.isSuccess()) throw new PaymentFailedException();

        ShipmentLabel shipment = shippingService.createShipment(buildOrder(request));
        notificationService.notifyCustomer(request.getEmail(), "Order confirmed!");
        auditService.log("ORDER_PLACED", request);

        return OrderConfirmation.of(payment.getTransactionId(), shipment.getTrackingNumber());
    }
}

// From Controller (client): calls ONE method, knows NOTHING about subsystems
@PostMapping("/orders")
public ResponseEntity<OrderConfirmation> placeOrder(@RequestBody PlaceOrderRequest req) {
    return ResponseEntity.ok(orderFacade.placeOrder(req));
}
```

---

### 2.9 Proxy
> "Provide surrogate that controls access to original object"

```java
// Spring AOP is a Proxy factory!
// @Transactional creates a proxy that wraps method with transaction management:
@Service
public class OrderService {
    @Transactional  // Spring creates: OrderServiceProxy extends OrderService
    public Order createOrder(CreateOrderRequest req) {
        // Spring proxy adds: begin TX → execute → commit/rollback
    }
}

// Custom Proxy example: Authorization Proxy
public interface DocumentService {
    Document getDocument(Long id);
    void deleteDocument(Long id);
}

@Service("realDocumentService")
public class DocumentServiceImpl implements DocumentService { ... }

@Service
@Primary
@RequiredArgsConstructor
public class AuthorizationDocumentProxy implements DocumentService {
    @Qualifier("realDocumentService")
    private final DocumentService delegate;
    private final SecurityContext securityContext;

    @Override
    public Document getDocument(Long id) {
        return delegate.getDocument(id); // all can read
    }

    @Override
    public void deleteDocument(Long id) {
        if (!securityContext.isAdmin()) throw new AccessDeniedException("Admin only");
        delegate.deleteDocument(id); // control access
    }
}

// JDK Dynamic Proxy (runtime):
DocumentService proxy = (DocumentService) Proxy.newProxyInstance(
    DocumentService.class.getClassLoader(),
    new Class[]{DocumentService.class},
    (proxyObj, method, args) -> {
        log.info("Calling: {}", method.getName()); // logging proxy
        return method.invoke(realService, args);
    }
);
```

---

### 2.10 Composite
> "Compose objects into tree structures"

```java
// File system tree:
public interface FileSystemItem {
    String getName();
    long getSize();
    void print(String indent);
}

public class File implements FileSystemItem {
    private String name;
    private long size;
    public void print(String indent) {
        System.out.println(indent + "📄 " + name + " (" + size + " bytes)");
    }
}

public class Directory implements FileSystemItem {
    private String name;
    private List<FileSystemItem> children = new ArrayList<>();

    public void add(FileSystemItem item) { children.add(item); }

    public long getSize() {
        return children.stream().mapToLong(FileSystemItem::getSize).sum(); // recursive!
    }

    public void print(String indent) {
        System.out.println(indent + "📁 " + name);
        children.forEach(child -> child.print(indent + "  ")); // recursive
    }
}

// Spring Composite: CompositeValidator
public interface Validator<T> { void validate(T obj); }

@Component
public class CompositeOrderValidator implements Validator<Order> {
    private final List<Validator<Order>> validators; // all injected by Spring

    @Override
    public void validate(Order order) {
        validators.forEach(v -> v.validate(order)); // composite delegates to all
    }
}
```

---

### 2.11 Bridge
> "Separate abstraction from implementation"

```java
// Problem: Notification types × Channels = N×M classes
// Without Bridge: EmailOrderNotification, SmsOrderNotification,
//                 EmailPromoNotification, SmsPromoNotification...

// With Bridge: separate Notification (abstraction) from Channel (implementation)
public interface NotificationChannel {
    void send(String recipient, String message);
}

@Component public class EmailChannel implements NotificationChannel { ... }
@Component public class SmsChannel   implements NotificationChannel { ... }
@Component public class PushChannel  implements NotificationChannel { ... }

// Abstraction (uses a channel via bridge):
public abstract class Notification {
    protected final NotificationChannel channel; // bridge to implementation

    public Notification(NotificationChannel channel) { this.channel = channel; }
    public abstract void notify(User user, String message);
}

public class OrderNotification extends Notification {
    public void notify(User user, String message) {
        channel.send(user.getEmail(), "Order: " + message); // uses bridge
    }
}
public class PromoNotification extends Notification {
    public void notify(User user, String message) {
        channel.send(user.getPhone(), "PROMO! " + message);
    }
}
// 3 channels × N notification types = 3 + N classes (not 3×N)
```

---

### 2.12 Flyweight
> "Share common state to support large number of objects efficiently"

```java
// Scenario: Game with 10,000 similar trees
// Without Flyweight: 10,000 Tree objects each with texture, color (expensive)
// With Flyweight: shared TreeType for intrinsic state, unique position per tree

public class TreeType { // FLYWEIGHT: shared intrinsic state
    private final String name;
    private final String color;
    private final BufferedImage texture; // heavy, shared!

    public void draw(int x, int y) { /* draw at position */ }
}

public class TreeTypeFactory {
    private static final Map<String, TreeType> cache = new HashMap<>();

    public static TreeType getTreeType(String name, String color) {
        String key = name + "_" + color;
        return cache.computeIfAbsent(key, k -> new TreeType(name, color));
    }
}

public class Tree { // 10,000 instances - lightweight!
    private int x, y;          // extrinsic state (unique per tree)
    private TreeType type;     // intrinsic state (shared flyweight)

    public void draw() { type.draw(x, y); }
}

// Spring Flyweight: String interning, static final constants, enum values
// JVM Flyweight: Integer cache (-128 to 127), String pool
```

---

## BEHAVIORAL PATTERNS

### 2.13 Strategy ⭐ (Most used in Spring!)
> "Define family of algorithms, encapsulate each, make them interchangeable"

```java
// Problem: different discount strategies
public interface DiscountStrategy {
    BigDecimal apply(BigDecimal price, Order order);
    String getCode(); // "PERCENTAGE", "FIXED", "BOGO", "LOYALTY"
}

@Component public class PercentageDiscount implements DiscountStrategy {
    public BigDecimal apply(BigDecimal price, Order order) {
        return price.multiply(BigDecimal.valueOf(0.9)); // 10% off
    }
    public String getCode() { return "PERCENTAGE"; }
}

@Component public class FixedDiscount implements DiscountStrategy {
    public BigDecimal apply(BigDecimal price, Order order) {
        return price.subtract(BigDecimal.TEN); // $10 off
    }
    public String getCode() { return "FIXED"; }
}

@Service
@RequiredArgsConstructor
public class PricingService {
    private final List<DiscountStrategy> strategies;
    private Map<String, DiscountStrategy> strategyMap;

    @PostConstruct
    public void init() {
        strategyMap = strategies.stream()
            .collect(Collectors.toMap(DiscountStrategy::getCode, s -> s));
    }

    public BigDecimal calculatePrice(BigDecimal base, String discountCode, Order order) {
        DiscountStrategy strategy = strategyMap.getOrDefault(discountCode,
            price -> price); // no-op default
        return strategy.apply(base, order);
    }
}
// Add new discount = add new @Component. PricingService stays the same!
```

---

### 2.14 Observer ⭐ (Spring Events)
> "Define subscription mechanism to notify multiple objects of events"

```java
// Event (the notification payload):
public record OrderCreatedEvent(Order order, LocalDateTime timestamp) {}
public record OrderShippedEvent(Order order, String trackingNumber) {}

// Publisher (the observable):
@Service
@RequiredArgsConstructor
public class OrderService {
    private final ApplicationEventPublisher publisher; // Spring's Observer hub

    public Order createOrder(CreateOrderRequest req) {
        Order order = buildOrder(req);
        orderRepository.save(order);
        publisher.publishEvent(new OrderCreatedEvent(order, LocalDateTime.now())); // notify!
        return order;
    }
}

// Multiple Listeners (the observers) - completely decoupled!
@Component
@Slf4j
public class OrderEmailNotifier {
    @EventListener
    @Async  // non-blocking
    public void onOrderCreated(OrderCreatedEvent event) {
        emailService.send(event.order().getCustomerEmail(), "Order confirmed!");
    }
}

@Component
public class InventoryReserver {
    @EventListener
    public void onOrderCreated(OrderCreatedEvent event) {
        inventoryService.reserve(event.order().getItems());
    }
}

@Component
public class OrderAnalytics {
    @EventListener
    @Async
    public void onOrderCreated(OrderCreatedEvent event) {
        analyticsService.track("order_created", event.order().getId());
    }
}
// OrderService knows NOTHING about Email/Inventory/Analytics. Pure decoupling!
```

---

### 2.15 Command
> "Encapsulate a request as an object, allow parameterization and queuing"

```java
// Command interface:
public interface Command<T> {
    T execute();
    void undo(); // optional: for undo support
}

// Concrete commands:
@RequiredArgsConstructor
public class CreateOrderCommand implements Command<Order> {
    private final CreateOrderRequest request;
    private final OrderRepository orderRepository;
    private Order createdOrder; // for undo

    @Override
    public Order execute() {
        createdOrder = Order.from(request);
        return orderRepository.save(createdOrder);
    }

    @Override
    public void undo() {
        if (createdOrder != null) orderRepository.delete(createdOrder);
    }
}

// CommandBus (invoker):
@Service
public class CommandBus {
    private final Deque<Command<?>> history = new ArrayDeque<>();

    public <T> T execute(Command<T> command) {
        T result = command.execute();
        history.push(command);
        return result;
    }

    public void undo() {
        if (!history.isEmpty()) history.pop().undo();
    }
}

// CQRS Pattern (Command Query Responsibility Segregation):
// Commands (write): CreateOrderCommand, UpdateOrderCommand, DeleteOrderCommand
// Queries  (read):  GetOrderQuery, ListOrdersQuery, SearchOrdersQuery
// Benefits: separate read/write models, optimize independently
```

---

### 2.16 Template Method
> "Define skeleton of algorithm, defer some steps to subclasses"

```java
// Abstract template (the skeleton):
public abstract class DataImporter {
    // TEMPLATE METHOD: defines the algorithm skeleton
    public final void importData(String filePath) {
        byte[] rawData = readFile(filePath);          // step 1 (concrete)
        Object parsedData = parseData(rawData);       // step 2 (abstract - subclass decides)
        validateData(parsedData);                      // step 3 (hook - optional override)
        List<?> records = transformData(parsedData);  // step 4 (abstract)
        saveToDatabase(records);                       // step 5 (concrete)
        logImport(records.size());                     // step 6 (concrete)
    }

    protected abstract Object parseData(byte[] data);  // must implement
    protected abstract List<?> transformData(Object data); // must implement

    protected void validateData(Object data) {}  // hook: optional override
    // ... concrete steps ...
}

public class CsvDataImporter extends DataImporter {
    @Override protected Object parseData(byte[] data) { return parseCsv(data); }
    @Override protected List<?> transformData(Object data) { return mapCsvToEntity(data); }
}

public class ExcelDataImporter extends DataImporter {
    @Override protected Object parseData(byte[] data) { return parseExcel(data); }
    @Override protected List<?> transformData(Object data) { return mapExcelToEntity(data); }
    @Override protected void validateData(Object data) { /* Excel-specific validation */ }
}

// Spring Template Method examples:
// JdbcTemplate: execute() is the template
// AbstractController: handleRequestInternal() is the template
// AbstractMessageConverter: readInternal/writeInternal are the hooks
```

---

### 2.17 State
> "Allow object to alter behavior when internal state changes"

```java
// Order state machine:
public interface OrderState {
    void pay(Order order);
    void ship(Order order);
    void deliver(Order order);
    void cancel(Order order);
    String getStatus();
}

@Component public class PendingState implements OrderState {
    public void pay(Order o)    { o.setState(new ProcessingState()); }
    public void ship(Order o)   { throw new InvalidStateException("Must pay first"); }
    public void deliver(Order o){ throw new InvalidStateException("Must pay first"); }
    public void cancel(Order o) { o.setState(new CancelledState()); }
    public String getStatus()   { return "PENDING"; }
}

@Component public class ProcessingState implements OrderState {
    public void pay(Order o)    { throw new InvalidStateException("Already paid"); }
    public void ship(Order o)   { o.setState(new ShippedState()); }
    public void deliver(Order o){ throw new InvalidStateException("Must ship first"); }
    public void cancel(Order o) { o.setState(new CancelledState()); }
    public String getStatus()   { return "PROCESSING"; }
}

// Order delegates to current state:
public class Order {
    private OrderState state = new PendingState();
    public void pay()     { state.pay(this); }
    public void ship()    { state.ship(this); }
    public void cancel()  { state.cancel(this); }
    void setState(OrderState newState) { this.state = newState; }
}

// Spring Statemachine library handles this pattern at enterprise scale
```

---

### 2.18 Chain of Responsibility
> "Pass request along chain of handlers until one handles it"

```java
// Validation chain:
public abstract class ValidationHandler<T> {
    private ValidationHandler<T> next;

    public ValidationHandler<T> setNext(ValidationHandler<T> next) {
        this.next = next;
        return next; // fluent chain building
    }

    public ValidationResult handle(T request) {
        ValidationResult result = validate(request);
        if (!result.isValid()) return result; // stop chain on failure

        if (next != null) return next.handle(request); // pass to next
        return ValidationResult.success();
    }

    protected abstract ValidationResult validate(T request);
}

// Concrete handlers:
public class NotNullValidator extends ValidationHandler<CreateUserRequest> {
    protected ValidationResult validate(CreateUserRequest req) {
        return req != null ? ValidationResult.success() : ValidationResult.fail("Request is null");
    }
}
public class EmailFormatValidator extends ValidationHandler<CreateUserRequest> {
    protected ValidationResult validate(CreateUserRequest req) {
        return req.getEmail().matches(".*@.*") ? ValidationResult.success()
            : ValidationResult.fail("Invalid email");
    }
}
public class EmailUniqueValidator extends ValidationHandler<CreateUserRequest> {
    protected ValidationResult validate(CreateUserRequest req) {
        return !userRepo.existsByEmail(req.getEmail()) ? ValidationResult.success()
            : ValidationResult.fail("Email already exists");
    }
}

// Build chain:
ValidationHandler<CreateUserRequest> chain = new NotNullValidator();
chain.setNext(new EmailFormatValidator())
     .setNext(new EmailUniqueValidator());

// Spring: Filter chains, Interceptor chains implement this pattern
// Spring Security FilterChain IS a Chain of Responsibility!
```

---

### 2.19 Mediator
> "Define object that encapsulates how objects interact"

```java
// Chat Room Mediator:
public interface ChatMediator {
    void sendMessage(String message, User sender);
    void addUser(User user);
}

@Component
public class ChatRoom implements ChatMediator {
    private final List<User> users = new ArrayList<>();

    public void addUser(User user)     { users.add(user); }

    public void sendMessage(String msg, User sender) {
        users.stream()
            .filter(u -> !u.equals(sender))      // don't send to self
            .forEach(u -> u.receive(msg, sender)); // deliver to all others
    }
}

// Users don't know each other — only know the mediator (ChatRoom)
// Spring EventBus / kafka are Mediators at system level

// Spring's ApplicationContext IS a Mediator:
// Beans don't call each other directly → they go through ApplicationEventPublisher
```

---

### 2.20 Iterator
> "Traverse elements of collection without exposing underlying structure"

```java
// Custom iterator for database pagination:
public class PagedUserIterator implements Iterator<User> {
    private final UserRepository repo;
    private int page = 0;
    private final int size = 100;
    private Queue<User> buffer = new LinkedList<>();

    public boolean hasNext() {
        if (buffer.isEmpty()) {
            List<User> batch = repo.findAll(PageRequest.of(page++, size)).getContent();
            buffer.addAll(batch);
        }
        return !buffer.isEmpty();
    }

    public User next() {
        if (!hasNext()) throw new NoSuchElementException();
        return buffer.poll();
    }
}

// Usage:
Iterator<User> iter = new PagedUserIterator(userRepository);
while (iter.hasNext()) {
    processUser(iter.next()); // processes 100 at a time, never loads all to memory
}

// Java Iterable + Stream (built-in):
userRepository.findAll().forEach(user -> process(user));
Stream<User> stream = StreamSupport.stream(pagedIter.spliterator(), false);
```

---

### 2.21 Memento
> "Save and restore previous state of an object"

```java
// Document with undo:
public class DocumentMemento {
    private final String content;
    private final LocalDateTime savedAt;
    public DocumentMemento(String content) {
        this.content = content;
        this.savedAt = LocalDateTime.now();
    }
    public String getContent() { return content; }
}

public class Document {
    private String content;

    public DocumentMemento save() {
        return new DocumentMemento(content); // create snapshot
    }

    public void restore(DocumentMemento memento) {
        this.content = memento.getContent(); // restore snapshot
    }
}

// Undo manager:
public class UndoManager {
    private final Deque<DocumentMemento> history = new ArrayDeque<>();

    public void saveState(Document doc) { history.push(doc.save()); }
    public void undo(Document doc) {
        if (!history.isEmpty()) doc.restore(history.pop());
    }
}

// Real-world use: Event Sourcing (all state changes are events = mementos)
```

---

### 2.22 Visitor
> "Separate algorithm from objects it operates on"

```java
// AST (Abstract Syntax Tree) visitor:
public interface ShapeVisitor {
    double visitCircle(Circle c);
    double visitRectangle(Rectangle r);
    double visitTriangle(Triangle t);
}

public interface Shape {
    double accept(ShapeVisitor visitor); // accept any visitor
}

public record Circle(double radius) implements Shape {
    public double accept(ShapeVisitor v) { return v.visitCircle(this); }
}

public record Rectangle(double w, double h) implements Shape {
    public double accept(ShapeVisitor v) { return v.visitRectangle(this); }
}

// Visitors: different algorithms without modifying shapes
public class AreaVisitor implements ShapeVisitor {
    public double visitCircle(Circle c)     { return Math.PI * c.radius() * c.radius(); }
    public double visitRectangle(Rectangle r) { return r.w() * r.h(); }
    public double visitTriangle(Triangle t)   { return 0.5 * t.base() * t.height(); }
}

public class PerimeterVisitor implements ShapeVisitor {
    public double visitCircle(Circle c)       { return 2 * Math.PI * c.radius(); }
    public double visitRectangle(Rectangle r) { return 2 * (r.w() + r.h()); }
    public double visitTriangle(Triangle t)   { return /* sum of sides */ 0; }
}

// Add new operation = new Visitor class. Shapes don't change!
List<Shape> shapes = List.of(new Circle(5), new Rectangle(3, 4));
ShapeVisitor areaVisitor = new AreaVisitor();
double totalArea = shapes.stream().mapToDouble(s -> s.accept(areaVisitor)).sum();
```

---

## PART 3: PATTERN SELECTION GUIDE

### When to Use Which Pattern?

```
PROBLEM                                    → PATTERN
──────────────────────────────────────────────────────────────────────────
Need only one instance                     → Singleton
Complex object construction                → Builder
Create objects without specifying class    → Factory Method / Abstract Factory
Copy existing objects                      → Prototype

Convert incompatible interfaces            → Adapter
Add behavior dynamically                   → Decorator
Simplify complex subsystem                 → Facade
Control access to object                   → Proxy
Tree/hierarchical structures               → Composite
Decouple abstraction from implementation   → Bridge
Many similar small objects                 → Flyweight

Swap algorithms at runtime                 → Strategy
Notify multiple objects of events          → Observer
Encapsulate requests as objects            → Command
Define algorithm skeleton, defer steps     → Template Method
Object changes behavior with state         → State
Pass request along handler chain           → Chain of Responsibility
Many objects communicate via central hub   → Mediator
Traverse collection elements              → Iterator
Save/restore object state                  → Memento
Add operations without modification        → Visitor
```

### Anti-patterns (Biết để tránh!)

```
God Class / God Object:
  1 class biết mọi thứ, làm mọi thứ → vi phạm SRP

Spaghetti Code:
  Code logic lồng nhau, không thể trace → Extract Method, State Pattern

Golden Hammer:
  Dùng 1 pattern cho mọi bài toán (e.g., Singleton everywhere)

Premature Optimization:
  Optimize trước khi profile → YAGNI, KISS

Magic Numbers:
  if (status == 3) → phải là if (status == OrderStatus.SHIPPED.code())

Anemic Domain Model:
  Entities chỉ có getters/setters, logic trong Service → DDD principles

Feature Envy:
  Method sử dụng data của class khác nhiều hơn class mình → Move Method

Shotgun Surgery:
  1 thay đổi nhỏ → phải sửa nhiều class → Low Coupling, SRP
```

---

## PART 4: REFACTORING TECHNIQUES (refactoring.guru)

### Common Code Smells & Fixes

```
Code Smell              → Refactoring Technique
──────────────────────────────────────────────────────────────
Long Method             → Extract Method
Large Class             → Extract Class, Extract Subclass
Long Parameter List     → Introduce Parameter Object, Builder
Duplicate Code          → Extract Method, Pull Up Method (template)
Dead Code               → Remove it
Feature Envy            → Move Method
Message Chains (a.b().c()) → Hide Delegate, Law of Demeter
Switch Statements       → Replace Conditional with Polymorphism
Temporary Field         → Extract Class
Comments (too many)     → Rename Method, Extract Variable
Primitive Obsession      → Replace type code with Enum/Class
```

### Key Refactoring Moves

```java
// 1. Extract Method (most frequent refactoring)
// Before:
public void printOrder(Order order) {
    System.out.println("=== ORDER ===");
    System.out.println("ID: " + order.getId());
    System.out.println("Total: " + order.getTotal()); // 20 more lines...
}

// After:
public void printOrder(Order order) {
    printHeader();
    printOrderDetails(order);
    printFooter();
}
private void printHeader() { ... }
private void printOrderDetails(Order order) { ... }

// 2. Replace Magic Number with Constant
// Before:  if (score > 85) reward();
// After:   if (score > PASSING_SCORE) reward();
private static final int PASSING_SCORE = 85;

// 3. Introduce Parameter Object
// Before: createOrder(String cName, String cEmail, String cPhone, String addr, String city)
// After:  createOrder(CustomerInfo customer, Address shippingAddress)

// 4. Guard Clause (replace nested if)
// Before:
public double process(Order order) {
    if (order != null) {
        if (order.isValid()) {
            if (order.isPaid()) {
                return order.getTotal(); // real logic buried deep!
            }
        }
    }
    return 0;
}
// After:
public double process(Order order) {
    if (order == null)    return 0;  // guard 1
    if (!order.isValid()) return 0;  // guard 2
    if (!order.isPaid())  return 0;  // guard 3
    return order.getTotal();         // real logic obvious!
}
```
