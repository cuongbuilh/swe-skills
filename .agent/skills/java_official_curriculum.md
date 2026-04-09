---
name: java_official_curriculum
description: |
  Bản đồ học Java chính thức từ Oracle/OpenJDK - dev.java/learn.
  Phân loại theo level: Beginner → Intermediate → Advanced → JVM.
  Source: https://dev.java/learn/ (Java 21/26, official Oracle curriculum)
---

# Java Official Curriculum (dev.java/learn)

> Source: https://dev.java/learn/ — Oracle + OpenJDK Official  
> Current Docs: Java 26 | https://docs.oracle.com/en/java/javase/26/

---

## LEARNING ROADMAP

```
Level 1: Getting Started
  → JDK setup, first class, IDE setup (IntelliJ / VSCode / Eclipse)
  → JShell (REPL for quick experiments)

Level 2: Java Language Core
  → OOP (Classes, Objects, Interfaces, Inheritance)
  → Language Basics (primitives, operators, control flow)
  → Records (immutable data modeling)
  → Generics (parameterized types)
  → Lambda Expressions + Functional Interfaces
  → Pattern Matching (instanceof, switch)
  → Exceptions (checked vs unchecked)
  → Annotations

Level 3: Java API Mastery
  → Collections Framework (List, Set, Map, Queue)
  → Stream API (filter, map, collect, parallel streams)
  → Date Time API (java.time.*)
  → Java I/O (NIO2, Files, Paths)
  → Security APIs (JCE, JSSE)
  → Reflection API + Method Handles

Level 4: JVM & Performance
  → Modules (JPMS - Java Platform Module System)
  → JVM Tools (jcmd, jstack, jmap, jinfo)
  → Garbage Collection tuning
  → JDK Flight Recorder (profiling)
  → Virtual Threads (Project Loom)
  → CDS/AppCDS (faster startup)

Level 5: Modern Java Features (Java 21+)
  → Virtual Threads (java.lang.Thread.ofVirtual())
  → Pattern Matching for switch
  → Sealed Classes
  → Records
  → Text Blocks
  → Foreign Function & Memory API (FFM)
```

---

## LEVEL 1: GETTING STARTED

```bash
# Install JDK 21 (LTS) or 26 (latest)
# Via SDKMAN (Linux/Mac):
sdk install java 21.0.3-tem

# Via Winget (Windows):
winget install Microsoft.OpenJDK.21

# Verify:
java --version     # java 21.0.x
javac --version    # javac 21.0.x

# JShell - Java REPL:
jshell
jshell> System.out.println("Hello World")
jshell> var list = List.of(1, 2, 3)
jshell> list.stream().map(x -> x * 2).toList()
```

---

## LEVEL 2: LANGUAGE CORE

### OOP Pillars
```java
// === RECORDS (Java 16+) - Immutable data ===
public record Point(int x, int y) {
    // Compact constructor for validation
    public Point {
        if (x < 0 || y < 0) throw new IllegalArgumentException("Negative coords");
    }
}
// Usage: Point p = new Point(1, 2); p.x(); p.y();

// === SEALED CLASSES (Java 17+) ===
public sealed interface Shape permits Circle, Rectangle, Triangle {}
public record Circle(double radius) implements Shape {}
public record Rectangle(double width, double height) implements Shape {}

// === PATTERN MATCHING (Java 21+) ===
double area = switch (shape) {
    case Circle c        -> Math.PI * c.radius() * c.radius();
    case Rectangle r     -> r.width() * r.height();
    case Triangle t      -> 0.5 * t.base() * t.height();
};

// === GENERICS ===
public class Repository<T, ID> {
    private final Map<ID, T> store = new HashMap<>();
    public void save(ID id, T entity) { store.put(id, entity); }
    public Optional<T> findById(ID id) { return Optional.ofNullable(store.get(id)); }
}

// Bounded wildcards:
// <T extends Number>   → upper bound (accepts Number and subclasses)
// <T super Integer>    → lower bound
// <?>                  → unbounded wildcard
```

### Lambdas & Functional Programming
```java
// Functional Interfaces (java.util.function):
Function<String, Integer>   fn = String::length;     // T → R
Predicate<String>           pred = s -> s.length() > 3; // T → boolean
Consumer<String>            cons = System.out::println;  // T → void
Supplier<String>            sup = () -> "hello";         // () → T
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;

// Method References:
// ClassName::staticMethod       → String::valueOf
// instance::instanceMethod      → System.out::println
// ClassName::instanceMethod     → String::toUpperCase
// ClassName::new                → ArrayList::new

// Composing functions:
Function<String, String> trimAndUppercase = 
    ((Function<String, String>) String::trim).andThen(String::toUpperCase);
```

### Exceptions (Checked vs Unchecked)
```java
// Checked (phải declare hoặc catch): IOException, SQLException
// Unchecked (không cần declare): NullPointerException, RuntimeException

// Best Practices:
// 1. Throw specific exceptions (not Exception)
// 2. Include meaningful messages
// 3. Chain exceptions (preserve original cause)
// 4. Use try-with-resources for closeable

try (var conn = dataSource.getConnection();   // auto-close
     var stmt = conn.prepareStatement(sql)) {
    // ...
} catch (SQLException e) {
    throw new DatabaseException("Failed to query users", e); // chain!
}

// Multi-catch (Java 7+):
try {
    // ...
} catch (IOException | ParseException e) {
    log.error("IO or Parse error", e);
}
```

---

## LEVEL 3: JAVA API MASTERY

### Collections Framework
```java
//  Collection Hierarchy:
//  Collection
//  ├── List (ordered, duplicates allowed)
//  │   ├── ArrayList (fast random access, O(1) get)
//  │   ├── LinkedList (fast insert/delete, O(n) get)
//  │   └── CopyOnWriteArrayList (thread-safe for reads)
//  ├── Set (no duplicates)
//  │   ├── HashSet (O(1) ops, unordered)
//  │   ├── LinkedHashSet (insertion order)
//  │   └── TreeSet (sorted, O(log n))
//  └── Queue
//      ├── PriorityQueue (min-heap)
//      └── ArrayDeque (stack + queue)
//  Map (key-value pairs):
//  ├── HashMap (O(1), unordered)
//  ├── LinkedHashMap (insertion/access order)
//  ├── TreeMap (sorted by key, O(log n))
//  └── ConcurrentHashMap (thread-safe)

// Factory methods (Java 9+, immutable):
List<String> list = List.of("a", "b", "c");
Set<Integer> set = Set.of(1, 2, 3);
Map<String, Integer> map = Map.of("a", 1, "b", 2);
Map<String, Integer> mapFromEntries = Map.ofEntries(
    Map.entry("a", 1),
    Map.entry("b", 2)
);

// For mutable:
List<String> mutableList = new ArrayList<>(List.of("a", "b"));
Map<String, Integer> mutableMap = new HashMap<>(Map.of("a", 1));
```

### Stream API (Critical!)
```java
// Stream pipeline: Source → Intermediate ops → Terminal op

List<String> names = List.of("Alice", "Bob", "Charlie", "Dave");

// Basic operations:
List<String> result = names.stream()
    .filter(n -> n.length() > 3)          // keep Alice, Charlie, Dave
    .map(String::toUpperCase)              // transform
    .sorted()                              // order alphabetically
    .collect(Collectors.toList());         // terminal: to list

// Collectors:
names.stream().collect(Collectors.joining(", "));      // "Alice, Bob, Charlie, Dave"
names.stream().collect(Collectors.counting());          // 4
names.stream().collect(Collectors.groupingBy(String::length)); // Map<Integer, List>
names.stream().collect(Collectors.toMap(
    n -> n,                               // key extractor
    String::length                        // value extractor
));

// Numeric streams:
IntStream.range(1, 10).sum();             // 45
IntStream.rangeClosed(1, 10).average();   // OptionalDouble[5.5]
List<Integer> nums = List.of(1,2,3,4,5);
nums.stream().mapToInt(Integer::intValue).sum();

// flatMap (flatten nested):
List<List<String>> nested = List.of(List.of("a","b"), List.of("c","d"));
List<String> flat = nested.stream()
    .flatMap(Collection::stream)
    .collect(Collectors.toList()); // [a, b, c, d]

// Parallel streams (use for CPU-bound, not I/O):
long count = hugeList.parallelStream()
    .filter(n -> n % 2 == 0)
    .count();
```

### Date Time API (java.time)
```java
// NEVER use java.util.Date or Calendar (legacy, broken)
// ALWAYS use java.time.* (Java 8+)

LocalDate date = LocalDate.now();                          // 2024-01-15
LocalTime time = LocalTime.now();                          // 10:30:45
LocalDateTime datetime = LocalDateTime.now();              // 2024-01-15T10:30:45
ZonedDateTime zdt = ZonedDateTime.now(ZoneId.of("Asia/Ho_Chi_Minh")); // with TZ

// Creating:
LocalDate birthday = LocalDate.of(1990, Month.JANUARY, 15);
LocalDate parsed = LocalDate.parse("2024-01-15");
LocalDateTime specific = LocalDateTime.of(2024, 1, 15, 10, 30);

// Operations:
LocalDate nextWeek = date.plusWeeks(1);
LocalDate lastMonth = date.minusMonths(1);
long daysBetween = ChronoUnit.DAYS.between(birthday, date);

// Formatting:
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");
String formatted = datetime.format(formatter);            // "15/01/2024 10:30"
LocalDateTime parsed2 = LocalDateTime.parse("15/01/2024 10:30", formatter);

// For DB/API serialization:
Instant instant = Instant.now();                          // UTC timestamp
long epochMilli = instant.toEpochMilli();
OffsetDateTime odt = OffsetDateTime.now(ZoneOffset.UTC); // for JSON APIs
```

---

## LEVEL 4: VIRTUAL THREADS (Java 21 - CRITICAL)

```java
// Traditional Platform Threads (expensive, limited ~1000s):
Thread platformThread = new Thread(() -> doWork());

// Virtual Threads (Java 21 - lightweight, millions):
Thread virtualThread = Thread.ofVirtual().start(() -> doWork());

// Virtual Thread executor:
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 100_000; i++) {
        executor.submit(() -> {
            Thread.sleep(1000); // blocks virtual thread, NOT platform thread
            return processRequest();
        });
    }
}

// Spring Boot 3.2+ virtual threads:
# application.yml:
# spring:
#   threads:
#     virtual:
#       enabled: true

// Structured Concurrency (Java 21 preview):
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Future<User> userFuture = scope.fork(() -> userService.findById(id));
    Future<Order> orderFuture = scope.fork(() -> orderService.findByUser(id));

    scope.join().throwIfFailed(); // wait for all, throw if any failed

    return new UserProfile(userFuture.resultNow(), orderFuture.resultNow());
}

// Key difference:
// Platform thread: 1 thread = 1 OS thread (heavy, ~1MB stack each)
// Virtual thread:  1 thread = lightweight JVM construct, ~few KB
// Use for: I/O-bound tasks, HTTP calls, DB queries, file reads
// Don't use for: CPU-intensive tasks (use ForkJoinPool instead)
```

---

## LEVEL 5: JVM INTERNALS & TOOLS

### Memory Model
```
JVM Memory Regions:
  ┌─────────────────────────────────────┐
  │           Heap Memory               │
  │  ┌──────────┐  ┌──────────────────┐│
  │  │   Young  │  │       Old        ││
  │  │ ┌──┐ ┌─┐│  │    Generation    ││
  │  │ │E1│ │S1││  │  (long-lived     ││
  │  │ │  │ │  ││  │   objects)       ││
  │  │ └──┘ └─┘│  └──────────────────┘│
  │  └──────────┘                       │
  ├─────────────────────────────────────┤
  │  Metaspace (class metadata)         │
  │  JVM Stack (stack frames per thread)│
  │  PC Register (current instruction)  │
  └─────────────────────────────────────┘
```

### GC Types (Java 21)
```
G1GC (default):
  - Balanced throughput & latency
  - Good for heaps > 4GB
  - 10ms pause target

ZGC (low latency):
  - Sub-millisecond pauses
  - Production-ready Java 21
  - Use for: latency-sensitive services (trading, gaming)
  -Xmx: -XX:+UseZGC

Shenandoah:
  - Similar to ZGC, from Red Hat
  - -XX:+UseShenandoahGC

SerialGC:
  - Single-threaded, simple
  - Best for: small apps, containers with limited CPU

GC Flags:
  -Xms512m          → initial heap size
  -Xmx2g            → max heap size
  -XX:+UseZGC       → use ZGC
  -XX:+PrintGCDetails → print GC stats
```

### JDK Tools
```bash
# JVM Monitoring:
jps                          # list Java processes
jstack <pid>                 # thread dump (deadlock detection)
jmap -heap <pid>             # heap stats
jcmd <pid> GC.run            # trigger GC
jcmd <pid> Thread.print      # print all threads

# Performance Profiling:
jcmd <pid> JFR.start duration=60s filename=profile.jfr
jcmd <pid> JFR.stop
# Open profile.jfr in JDK Mission Control (JMC)

# Memory Analysis:
jcmd <pid> VM.flags           # JVM flags in effect
jcmd <pid> GC.heap_info       # heap summary

# JVM Startup Improvement:
# AppCDS - class data sharing
java -Xshare:dump -XX:SharedArchiveFile=app.jsa -jar app.jar
java -Xshare:on  -XX:SharedArchiveFile=app.jsa -jar app.jar
```

---

## MODERN JAVA FEATURES (Java 9 → 26)

| Version | Key Feature |
|---------|-------------|
| Java 9  | Modules (JPMS), JShell, Stream.takeWhile/dropWhile |
| Java 10 | `var` local variable type inference |
| Java 11 | HTTP Client, String.strip/isBlank/lines, running .java files |
| Java 12 | Switch expressions (preview) |
| Java 14 | Records (preview), pattern matching instanceof (preview) |
| Java 15 | Text blocks (standard), sealed classes (preview) |
| Java 16 | Records (standard), pattern matching (standard) |
| Java 17 | Sealed classes (standard), **LTS** |
| Java 18 | Virtual threads (preview), UTF-8 by default |
| Java 21 | Virtual threads (standard), pattern matching switch, `SequencedCollection`, **LTS** |
| Java 22 | Unnamed variables `_`, String Templates (preview), Structured Concurrency (preview) |
| Java 25 | Next LTS (2025) |

### Key Idioms (Java 21)
```java
// 1. Pattern Matching instanceof (no cast needed)
if (obj instanceof String s && s.length() > 5) {
    System.out.println(s.toUpperCase()); // use s directly
}

// 2. Switch Expression (not statement)
String label = switch (day) {
    case MONDAY, TUESDAY -> "Weekday";
    case SATURDAY, SUNDAY -> "Weekend";
    default -> "Unknown";
};

// 3. Text Blocks (multi-line strings)
String json = """
    {
        "name": "John",
        "age": 30
    }
    """;

// 4. var (local type inference - use sparingly)
var list = new ArrayList<String>();  // OK: clear type on right
var result = service.process(data);  // AVOID: unclear type

// 5. Sequenced Collections (Java 21)
SequencedCollection<String> seq = new ArrayList<>(List.of("a", "b", "c"));
seq.getFirst(); // "a"
seq.getLast();  // "c"
seq.reversed(); // ["c", "b", "a"]
```

---

## BEST REFERENCES

| Resource | URL |
|----------|-----|
| Official Tutorials | https://dev.java/learn/ |
| Java API Docs 21 | https://docs.oracle.com/en/java/javase/21/docs/api/ |
| Java API Docs 26 | https://docs.oracle.com/en/java/javase/26/docs/api/ |
| Language Spec | https://docs.oracle.com/javase/specs/jls/se21/html/index.html |
| Secure Coding | https://www.oracle.com/java/technologies/javase/seccodeguide.html |
| Inside.java | https://inside.java |
| Java YouTube | https://youtube.com/java |
| Baeldung | https://www.baeldung.com |
