---
name: devops_infra
description: DevOps and Infrastructure skills from @anonystick - Docker, Kubernetes, Kafka, RabbitMQ, Nginx, monitoring setup
---

# DevOps & Infrastructure Skills

## Nguồn: @anonystick (Kafka 29 lessons, Message Queue series, DevOps series)

---

## 1. KAFKA (Message Queue - 29 lessons)

### Core Concepts
```
Kafka Architecture:
┌─────────────────────────────────────────┐
│                Kafka Cluster            │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐ │
│  │Broker 1 │  │Broker 2 │  │Broker 3 │ │
│  │Topic A  │  │Topic A  │  │Topic A  │ │
│  │Partition│  │Partition│  │Partition│ │
│  │   0     │  │   1     │  │   2     │ │
│  └─────────┘  └─────────┘  └─────────┘ │
└─────────────────────────────────────────┘
         ↑ Producers           ↓ Consumers
```

### Key Concepts (từ anonystick Kafka series)
- **Topic**: Category/feed of messages
- **Partition**: Ordered sequence, unit of parallelism  
- **Consumer Group**: Parallel consumption
- **Offset**: Position in partition (committed to ensure delivery)
- **Replication Factor**: N copies for fault tolerance
- **ISR (In-Sync Replicas)**: Replicas caught up with leader

### Kafka Scaling - Scale Partition (Kafka #07, #08)
```java
// "SCALE PARTITION | x3 PERFORMANCE" - anonystick

// Partitions = degree of parallelism
// Rule: #consumers in group <= #partitions

// More partitions = more parallelism = higher throughput
// But: more partitions = more elections, more memory

// Optimal partition count:
// target_throughput / throughput_per_partition

// Spring Kafka - parallel consumption
@KafkaListener(
    topics = "orders",
    groupId = "order-group",
    concurrency = "3"  // 3 consumer threads per partition
)
public void handleOrder(ConsumerRecord<String, OrderEvent> record) {
    log.info("Partition: {}, Offset: {}", record.partition(), record.offset());
    orderService.process(record.value());
}
```

### Kafka Producer Configuration
```java
@Configuration
public class KafkaProducerConfig {
    @Bean
    public ProducerFactory<String, Object> producerFactory() {
        Map<String, Object> configs = new HashMap<>();
        configs.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka:9092");
        configs.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        configs.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        
        // Reliability settings
        configs.put(ProducerConfig.ACKS_CONFIG, "all");         // Wait all ISR acks
        configs.put(ProducerConfig.RETRIES_CONFIG, 3);          // Retry on failure
        configs.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true); // Exactly-once
        
        // Performance settings  
        configs.put(ProducerConfig.BATCH_SIZE_CONFIG, 32768);   // 32KB batch
        configs.put(ProducerConfig.LINGER_MS_CONFIG, 10);       // Wait 10ms to batch
        configs.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "snappy");
        
        return new DefaultKafkaProducerFactory<>(configs);
    }
}
```

### 3 HOT Problems with Kafka in Production (từ anonystick)
```
Problem 1: Ordering with Multiple Threads
  Kafka guarantees order WITHIN a partition
  Multiple partitions = no global order
  
  Solution: 
  - Use same partition key for related events
  // producer.send(new ProducerRecord<>(topic, userId, event))
  // All events for userId go to same partition = ordered

Problem 2: Exactly-once Delivery
  At-most-once: Fire and forget (loss possible)
  At-least-once: Retry on failure (duplicate possible) ← default
  Exactly-once: Idempotent producer + transactional consumer
  
  Solution for duplicates:
  - Idempotent processing (deduplicate by eventId in Redis)
  - Check redis: if eventId exists → skip

Problem 3: Consumer Lag
  Consumers can't keep up with producers
  
  Solutions:
  - Scale consumer group (add more consumers)
  - Increase partitions (more parallelism)
  - Optimize consumer processing (async DB writes)
  - Back-pressure mechanism
```

### Kafka vs RabbitMQ (từ anonystick)
```
Kafka:
  + High throughput (millions/sec)
  + Durable (disk storage with retention)
  + Replay messages (audit, debugging)
  + Stream processing (Kafka Streams)
  - More complex setup
  - No message routing/filtering

RabbitMQ:
  + Flexible routing (topic, direct, fanout, headers)
  + Priority queues
  + Complex workflows
  + Better for task queues
  - Lower throughput
  - No message replay

Use Kafka when:
  - High volume event streaming
  - Audit logging requirements  
  - Multiple consumers of same event
  - Microservices event bus

Use RabbitMQ when:
  - Task queues (background jobs)
  - Complex routing requirements
  - Priority-based processing
```

---

## 2. DOCKER

### Docker Basics to Senior (từ anonystick DevOps series)
```dockerfile
# Multi-stage build for Java (optimized image)
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline  # Cache dependencies
COPY src ./src
RUN mvn package -DskipTests

FROM eclipse-temurin:21-jre-alpine  # Small runtime image
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s \
  CMD curl -f http://localhost:8080/actuator/health || exit 1

EXPOSE 8080

# JVM optimizations for containers
ENTRYPOINT ["java", \
  "-XX:+UseContainerSupport", \
  "-XX:MaxRAMPercentage=75.0", \
  "-XX:+UseG1GC", \
  "-jar", "app.jar"]
```

### Docker Compose for Local Dev
```yaml
version: '3.8'
services:
  app:
    build: .
    ports: ["8080:8080"]
    depends_on:
      mysql: { condition: service_healthy }
      redis: { condition: service_started }
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/mydb
      SPRING_REDIS_HOST: redis
    
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: mydb
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
    volumes:
      - mysql_data:/var/lib/mysql
      
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    
  kafka:
    image: confluentinc/cp-kafka:7.5.0
    environment:
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    depends_on: [zookeeper]
    
volumes:
  mysql_data:
```

---

## 3. KUBERNETES (from anonystick K8S series)

### Cluster Architecture
```
┌─────────────────────────────────────────────────┐
│                  K8S Cluster                    │
│  ┌────────────┐    ┌────────────────────────┐   │
│  │Control     │    │Worker Nodes            │   │
│  │Plane       │    │  ┌─────────────────┐   │   │
│  │            │    │  │ Pod (App)       │   │   │
│  │ API Server │    │  │ Pod (App)       │   │   │
│  │ Scheduler  │    │  └─────────────────┘   │   │
│  │ etcd       │    │  ┌─────────────────┐   │   │
│  │ Controller │    │  │ Pod (DB)        │   │   │
│  │ Manager    │    │  └─────────────────┘   │   │
│  └────────────┘    └────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

### Key Kubernetes Manifests
```yaml
# Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-service
  template:
    metadata:
      labels:
        app: api-service
    spec:
      containers:
      - name: api
        image: myregistry/api-service:latest
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: "250m"
            memory: "512Mi"
          limits:
            cpu: "500m"
            memory: "1Gi"
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8080
          initialDelaySeconds: 60
          
---
# HPA - Horizontal Pod Autoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

---

## 4. NGINX CONFIGURATION

### Nginx as API Gateway / Load Balancer
```nginx
# nginx.conf
upstream api_backend {
    least_conn;  # Least connections LB strategy
    server api1:8080 weight=3;
    server api2:8080 weight=3;
    server api3:8080 weight=3;
    
    keepalive 32;  # Connection pool to backends
}

server {
    listen 80;
    server_name api.example.com;
    
    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=100r/m;
    
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        
        proxy_pass http://api_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Timeouts
        proxy_connect_timeout 5s;
        proxy_read_timeout 60s;
        
        # Compression
        gzip on;
        gzip_types application/json;
    }
    
    # Health check endpoint (no rate limiting)
    location /health {
        proxy_pass http://api_backend/actuator/health;
    }
}
```

---

## 5. MONITORING & OBSERVABILITY

### Prometheus + Grafana (từ vetautet.com setup)
```yaml
# Spring Boot actuator + Prometheus
management:
  endpoints:
    web:
      exposure:
        include: health,metrics,prometheus
  metrics:
    export:
      prometheus:
        enabled: true
    tags:
      application: ${spring.application.name}
```

### Key Metrics to Monitor
```
Business Metrics:
- Orders per minute
- Revenue per hour
- Active users (DAU)
- Conversion rate

Technical Metrics:
- Latency: p50, p95, p99 (NOT average!)
- Error rate (4xx, 5xx)
- Throughput (req/sec)
- Saturation (CPU %, memory %, queue depth)
- Traffic patterns

Database Metrics:
- Query duration
- Connection pool usage
- Slow query count
- Replication lag

USE Method: Utilization, Saturation, Errors
RED Method: Rate, Errors, Duration
```

### Structured Logging (từ anonystick)
```java
// Always use structured logging (JSON)
// Enables searchability in ELK/Grafana Loki

@Slf4j
@Service
public class OrderService {
    
    public Order createOrder(CreateOrderRequest request) {
        String orderId = UUID.randomUUID().toString();
        
        log.info("Creating order", 
            kv("orderId", orderId),
            kv("userId", request.getUserId()),
            kv("itemCount", request.getItems().size()),
            kv("totalAmount", request.getTotalAmount())
        );
        
        try {
            Order order = processOrder(request);
            log.info("Order created successfully",
                kv("orderId", orderId),
                kv("processingTimeMs", System.currentTimeMillis() - start)
            );
            return order;
        } catch (Exception e) {
            log.error("Order creation failed",
                kv("orderId", orderId),
                kv("error", e.getMessage()),
                e
            );
            throw e;
        }
    }
}
```

---

## 6. SENIOR DEVOPS CHECKLIST

```
Infrastructure as Code:
  [ ] All infra defined in code (K8S manifests, Terraform)
  [ ] Version controlled
  [ ] Environment parity (dev ≈ staging ≈ prod)

CI/CD Pipeline:
  [ ] Automated tests on PR
  [ ] Docker build + push
  [ ] K8S rolling deployment
  [ ] Rollback strategy

Monitoring:
  [ ] Prometheus + Grafana dashboards
  [ ] Alerting rules (PagerDuty/Slack)
  [ ] Distributed tracing (Jaeger/Zipkin)
  [ ] Log aggregation (ELK/Loki)

Security:
  [ ] Secrets management (Vault/K8S secrets)
  [ ] No credentials in code
  [ ] Container scanning
  [ ] Network policies

Disaster Recovery:
  [ ] Regular DB backups
  [ ] RTO/RPO defined
  [ ] DR runbooks documented
  [ ] Chaos engineering
```
