---
name: infrastructure_deep_dive
description: |
  Kiến thức hạ tầng toàn diện cho Backend Engineer.
  Covers: Mạng máy tính (OSI/TCP-IP/DNS/HTTP), Docker, Kubernetes,
  Message Queue (Kafka/RabbitMQ), Redis Cache, Nginx, Database (PostgreSQL/MySQL).
  Focus: production-grade configuration, best practices, troubleshooting.
---

# Infrastructure Deep Dive — Backend Engineer Guide

> Sources: nginx.org + redis.io + kafka.apache.org + kubernetes.io + Baeldung  
> Focus: Production-ready configuration, không lý thuyết suông

---

## PART 1: NETWORKING FUNDAMENTALS

### 1.1 OSI Model vs TCP/IP (Biết để debug đúng layer)

```
OSI Model (7 layers)           TCP/IP Model (4 layers)     Ví dụ giao thức
─────────────────────────────────────────────────────────────────────────
7. Application                  4. Application               HTTP, HTTPS, DNS, SMTP, gRPC
6. Presentation                    (merged)                  TLS/SSL, JSON, Protobuf
5. Session                         (merged)                  WebSocket, JWT
4. Transport                    3. Transport                 TCP, UDP
3. Network                      2. Internet                  IP, ICMP, ARP
2. Data Link                    1. Network Access            Ethernet, Wi-Fi, MAC
1. Physical                        (merged)                  Cable, Fiber, Radio

Backend Engineer cần nhớ:
  Layer 4 = Transport = TCP/UDP (Load Balancer L4: routing by IP:PORT)
  Layer 7 = Application = HTTP (Load Balancer L7: routing by URL, header, cookie)
```

### 1.2 TCP vs UDP

```
TCP (Transmission Control Protocol)    UDP (User Datagram Protocol)
───────────────────────────────────────────────────────────────────
Connection-oriented (3-way handshake)  Connectionless
Guaranteed delivery + ordering         Best-effort (may drop/reorder)
Flow control + congestion control       No flow control
Slower (overhead)                       Faster (no overhead)
Use: HTTP, HTTPS, gRPC, DB, SSH         Use: DNS, video streaming, gaming, VoIP

TCP 3-way Handshake:
  Client: SYN →
  Server: ← SYN-ACK
  Client: ACK →
  [Connection established, data can flow]

Tools:
  netstat -an | grep ESTABLISHED   # view active connections
  ss -tuln                          # socket statistics
  tcpdump -i eth0 port 8080         # capture packets
  telnet host port                  # test TCP connectivity
```

### 1.3 DNS (Domain Name System)

```
Resolution flow:
  Browser → OS cache → Recursive Resolver (ISP)
         → Root Server (.) → TLD Server (.com)
         → Authoritative Name Server (example.com) → IP address

DNS Record Types (Backend cần biết):
  A      → hostname → IPv4 address         (example.com → 93.184.216.34)
  AAAA   → hostname → IPv6 address
  CNAME  → alias → canonical name          (www → example.com)
  MX     → mail server
  TXT    → text (SPF, DKIM, domain verify)
  NS     → name server

TTL (Time To Live): seconds DNS response is cached
  Short TTL (60s) → fast propagation but more DNS queries
  Long TTL (3600s) → fewer queries but slow changes propagation

Microservice Service Discovery:
  Kubernetes: uses CoreDNS internally
  Service hostname: {service-name}.{namespace}.svc.cluster.local
  Example: user-service.production.svc.cluster.local

Tools:
  nslookup domain.com     # query DNS
  dig domain.com          # detailed DNS query
  dig +trace domain.com   # full resolution chain
```

### 1.4 HTTP/HTTPS

```
HTTP Versions:
  HTTP/1.1 → Text-based, 1 request per connection (keepalive helps)
  HTTP/2   → Binary, multiplexing (multiple requests = 1 connection), header compression
  HTTP/3   → QUIC (UDP-based), faster handshake, 0-RTT reconnect

HTTPS = HTTP + TLS:
  TLS Handshake (simplified):
    1. Client Hello (supported cipher suites, TLS version)
    2. Server Hello + Certificate (server's public key)
    3. Client verifies certificate (CA chain)
    4. Key exchange (session key generated)
    5. Encrypted communication begins

HTTP Status Codes (cần thuộc):
  2xx Success:  200 OK, 201 Created, 204 No Content
  3xx Redirect: 301 Permanent, 302 Temporary, 304 Not Modified (cache hit)
  4xx Client:   400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found
                405 Method Not Allowed, 409 Conflict, 429 Too Many Requests
  5xx Server:   500 Internal, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout

Important Headers:
  Content-Type: application/json
  Authorization: Bearer {JWT}
  Cache-Control: max-age=3600, no-cache, no-store
  X-Request-ID: uuid (correlation ID for tracing)
  X-Forwarded-For: client-ip (set by reverse proxy)
  X-Forwarded-Proto: https (set by reverse proxy)
  Retry-After: 60 (seconds to wait before retry, used with 429/503)
  ETag: "hash" (for conditional requests, cache validation)
```

### 1.5 Key Ports to Know

```
Port    Service         Notes
──────────────────────────────────────────────────────
21      FTP             File Transfer (AVOID, not encrypted)
22      SSH             Secure Shell
25      SMTP            Email sending
53      DNS             UDP (small) / TCP (large responses)
80      HTTP            Redirect to 443 in production
443     HTTPS           Main web traffic
3306    MySQL           Default MySQL port
5432    PostgreSQL       Default PostgreSQL port
6379    Redis            Default Redis port
9092    Kafka            Default Kafka broker port
5672    RabbitMQ         AMQP protocol
15672   RabbitMQ         Management UI
8080    HTTP (alt)       Common development port
8443    HTTPS (alt)
```

---

## PART 2: DOCKER

### 2.1 Core Concepts

```
Image  = Immutable template (like a class)
Container = Running instance of image (like an object)
Registry = Storage for images (Docker Hub, AWS ECR, GCR)
Volume = Persistent storage (survives container restart)
Network = Container communication layer

Docker Architecture:
  dockerd (daemon) ← Docker CLI ← you
        ↓
  containerd (container runtime)
        ↓
  runc (creates containers from OCI spec)
```

### 2.2 Dockerfile Best Practices

```dockerfile
# ✅ BEST PRACTICE: Multi-stage build
# Stage 1: Build (heavy image)
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app

# ✅ Copy dependency files BEFORE source code (cache optimization!)
# If pom.xml unchanged → mvn dependency layer cached → fast rebuild
COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .
RUN ./mvnw dependency:go-offline -q  # download deps (cached layer)

# Copy source AFTER deps (changes more often = later layer)
COPY src ./src
RUN ./mvnw package -DskipTests -q

# Stage 2: Runtime (minimal image = small + secure)
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# ✅ Security: Don't run as root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Copy only the artifact from build stage
COPY --from=builder /app/target/*.jar app.jar

# ✅ JVM tuning for containers (critical! JVM doesn't know container limits by default)
EXPOSE 8080
ENTRYPOINT ["java", \
  "-XX:+UseContainerSupport", \      # JVM respects container CPU/memory limits
  "-XX:MaxRAMPercentage=75.0", \     # Use 75% of container memory for heap
  "-XX:+UseZGC", \                   # Low-latency GC (Java 21+)
  "-jar", "app.jar"]

# ❌ DON'T DO THESE:
# FROM ubuntu                        # Too large, use Alpine/Distroless
# RUN apt-get install java ...       # Install at build time, not in single layer
# COPY . .                           # Copy ALL (invalidates cache)
# USER root                          # Never run as root in production
```

### 2.3 .dockerignore

```
# .dockerignore (crucial for build performance and security)
.git
.gitignore
target/
*.class
*.log
.env
.env.local
node_modules/
**/*.md
Dockerfile*
docker-compose*
.agent/
docs/
```

### 2.4 Docker Compose (Local Dev)

```yaml
# docker-compose.yml
version: '3.9'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=dev
      - DB_HOST=postgres
      - DB_PORT=5432
      - DB_NAME=mydb
      - DB_USER=myuser
      - DB_PASS=mypass
      - REDIS_HOST=redis
      - KAFKA_BOOTSTRAP=kafka:9092
    depends_on:
      postgres:
        condition: service_healthy     # Wait for postgres to be healthy
      redis:
        condition: service_started
    networks:
      - app-network
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: mypass
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data   # Persist data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql  # Init script
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U myuser -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass myredispass --maxmemory 256mb --maxmemory-policy allkeys-lru
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - app-network

  kafka:
    image: confluentinc/cp-kafka:7.6.0
    ports:
      - "9092:9092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller   # KRaft mode (no Zookeeper!)
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LOG_DIRS: /var/lib/kafka/data
      CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qk
    volumes:
      - kafka_data:/var/lib/kafka/data
    networks:
      - app-network

  # Tools
  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    ports:
      - "8090:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
    depends_on:
      - kafka
    networks:
      - app-network

volumes:
  postgres_data:
  redis_data:
  kafka_data:

networks:
  app-network:
    driver: bridge
```

### 2.5 Docker Networking

```
Network Types:
  bridge    Default. Containers communicate via container name
  host      Container shares host network (no isolation, fastest)
  none      No networking
  overlay   Multi-host networking (Docker Swarm / K8s)

Commands:
  docker network ls                          # list networks
  docker network inspect app-network        # inspect
  docker network create my-network          # create

Container-to-container communication:
  Same compose file:   use service name (e.g., postgres)
  Different compose:   use same network + container_name

Useful Commands:
  docker logs -f container-name              # follow logs
  docker exec -it container-name bash        # enter container shell
  docker stats                               # CPU/Memory usage (like htop)
  docker inspect container-name             # full details
  docker cp container:/path /host/path      # copy file from container
  docker system prune -af                   # clean everything unused
```

---

## PART 3: KUBERNETES (K8S)

### 3.1 Architecture

```
Control Plane (master):
  kube-apiserver     → REST API, entry point for kubectl
  etcd               → Distributed KV store (cluster state)
  kube-scheduler     → Assigns pods to nodes
  kube-controller-manager → Reconciliation loops (desired vs actual state)

Worker Nodes:
  kubelet            → Node agent, ensures pods are running
  kube-proxy         → Network proxy, implements Service rules
  Container Runtime  → Docker/containerd/CRI-O

kubectl → kube-apiserver → etcd (store state) → controller watches → reconcile
```

### 3.2 Core Objects

```yaml
# POD — smallest deployable unit
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
spec:
  containers:
  - name: myapp
    image: myapp:1.0
    ports:
    - containerPort: 8080
    resources:
      requests:               # Minimum guaranteed
        memory: "256Mi"
        cpu: "250m"           # 250 millicores = 0.25 CPU
      limits:                  # Maximum allowed
        memory: "512Mi"
        cpu: "500m"
    # Health probes:
    livenessProbe:             # Restart if fails
      httpGet:
        path: /actuator/health/liveness
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10
      failureThreshold: 3
    readinessProbe:            # Remove from Service if fails
      httpGet:
        path: /actuator/health/readiness
        port: 8080
      initialDelaySeconds: 20
      periodSeconds: 5
    startupProbe:              # For slow-starting apps
      httpGet:
        path: /actuator/health
        port: 8080
      failureThreshold: 30    # 30 * 10s = 5 min to start
      periodSeconds: 10
```

```yaml
# DEPLOYMENT — manages ReplicaSets for rolling updates
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1             # +1 pod during update
      maxUnavailable: 0       # 0 downtime
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myregistry/myapp:1.2.0   # Always use specific tag!
        envFrom:
        - configMapRef:
            name: myapp-config
        - secretRef:
            name: myapp-secrets
        resources:
          requests: { memory: "256Mi", cpu: "250m" }
          limits:   { memory: "512Mi", cpu: "500m" }
```

```yaml
# SERVICE — stable network endpoint for pods
# ClusterIP: internal only
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp              # Routes to pods with this label
  ports:
  - port: 80               # Service port
    targetPort: 8080        # Container port
  type: ClusterIP          # Internal only (default)
---
# LoadBalancer: external (cloud only)
  type: LoadBalancer       # Provisions cloud LB (AWS ELB)
---
# NodePort: external (non-cloud)
  type: NodePort           # Accessible on each node's IP:nodePort
```

```yaml
# INGRESS — HTTP routing + TLS + load balancing
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/rate-limit: "100"         # rate limit
    cert-manager.io/cluster-issuer: letsencrypt-prod      # auto TLS
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - api.mydomain.com
    secretName: myapp-tls
  rules:
  - host: api.mydomain.com
    http:
      paths:
      - path: /api/v1/users
        pathType: Prefix
        backend:
          service:
            name: user-service
            port: { number: 80 }
      - path: /api/v1/orders
        pathType: Prefix
        backend:
          service:
            name: order-service
            port: { number: 80 }
```

```yaml
# CONFIGMAP — non-sensitive config
apiVersion: v1
kind: ConfigMap
metadata:
  name: myapp-config
data:
  APP_ENV: production
  LOG_LEVEL: INFO
  DB_HOST: postgres-service
  DB_PORT: "5432"
---
# SECRET — sensitive data (base64 encoded, use Sealed Secrets or Vault in real prod)
apiVersion: v1
kind: Secret
metadata:
  name: myapp-secrets
type: Opaque
data:
  DB_PASSWORD: bXlwYXNzd29yZA==   # base64 encoded "mypassword"
  JWT_SECRET: c2VjcmV0a2V5MTIz    # base64 encoded
# Create: kubectl create secret generic myapp-secrets --from-literal=DB_PASSWORD=mypass
```

```yaml
# HPA — Horizontal Pod Autoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70    # Scale when CPU > 70%
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### 3.3 Essential kubectl Commands

```bash
# Pods
kubectl get pods -n production              # list pods
kubectl get pods -n production -w           # watch (live)
kubectl describe pod myapp-xxx -n production # detail + events
kubectl logs myapp-xxx -n production -f --tail=100  # follow logs
kubectl exec -it myapp-xxx -n production -- sh   # shell access

# Deployments
kubectl get deployments -n production
kubectl rollout status deployment/myapp -n production
kubectl rollout history deployment/myapp -n production
kubectl rollout undo deployment/myapp -n production  # ROLLBACK!
kubectl set image deployment/myapp myapp=myapp:1.2.1 -n production  # update image

# Resources
kubectl get all -n production               # everything
kubectl get events -n production --sort-by=.lastTimestamp  # events
kubectl top pods -n production              # CPU/memory usage
kubectl top nodes                           # node resources

# ConfigMap / Secret
kubectl create configmap myapp-config --from-file=app.yml
kubectl create secret generic myapp-secrets --from-literal=DB_PASS=secret
kubectl get secret myapp-secrets -o jsonpath='{.data.DB_PASS}' | base64 -d

# Troubleshooting
kubectl describe pod <pod-name>             # check Events section!
kubectl get endpoints myapp-service         # verify service → pod mapping
kubectl port-forward pod/myapp-xxx 8080:8080  # local access to pod
```

### 3.4 K8s Production Checklist

```
□ Resource requests + limits defined (prevent OOM kill, ensure scheduling)
□ livenessProbe + readinessProbe configured
□ Minimum 2+ replicas (no single point of failure)
□ Rolling update strategy (zero downtime)
□ HPA configured (auto-scale on CPU/memory)
□ PodDisruptionBudget (ensure min pods during node maintenance)
□ ConfigMap/Secret for all config (never hardcode in image)
□ Use specific image tags (never :latest in production!)
□ Namespace isolation (dev/staging/production)
□ RBAC (limit who can modify production)
□ Network Policies (restrict pod-to-pod traffic)
□ Resource Quotas per namespace
□ Monitoring (Prometheus + Grafana)
□ Log aggregation (ELK, Loki)
```

---

## PART 4: MESSAGE QUEUE

### 4.1 When to Use Message Queue

```
Use message queue when:
  ✓ Async processing (email, notification, report generation)
  ✓ Decoupling services (order → inventory → shipping)
  ✓ Rate control (smooth traffic spikes)
  ✓ Fan-out (1 event → N consumers)
  ✓ Reliable delivery (retry on failure)
  ✓ Event sourcing (audit trail, replay)

Don't use when:
  ✗ Need synchronous response in same request
  ✗ Simple CRUD operations
  ✗ Real-time bi-directional (use WebSocket)
```

### 4.2 Apache Kafka — Deep Dive

```
Architecture:
  Producer → Topic [Partition 0, 1, 2, ...] → Consumer Group
                         ↑
                      Broker (ZooKeeper deprecated → KRaft)

Key Concepts:
  Topic:         Logical category (like a database table)
  Partition:     Physical unit of parallelism (ordered within partition)
  Offset:        Position of message in partition (consumer tracks this)
  Consumer Group: Set of consumers sharing topic consumption
                  One partition → assigned to EXACTLY ONE consumer in group
  Retention:     Messages kept X days regardless of consumption

Kafka Guarantee:
  ✓ Ordered within a partition
  ✗ Not globally ordered across partitions
  ✓ At-least-once delivery (default)
  ✓ Exactly-once (with transactions, EOS enabled)

Choosing partition count:
  partitions = max(desired throughput / throughput per consumer, max parallelism)
  Rule: 3-6 partitions for most use cases start
  Rule: # consumers in group ≤ # partitions (extra consumers idle)
```

```java
// Spring Boot Kafka Producer
@Service
@RequiredArgsConstructor
@Slf4j
public class OrderEventProducer {

    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public void publishOrderCreated(OrderEvent event) {
        kafkaTemplate.send(
            "orders.order.created",  // topic: {service}.{entity}.{action}
            event.getOrderId(),      // key: determines partition (same orderId = same partition = ordered)
            event
        ).whenComplete((result, ex) -> {
            if (ex != null) {
                log.error("Failed to publish event for order: {}", event.getOrderId(), ex);
                // handle failure: retry, DLQ, alert
            } else {
                log.info("Published event for order: {} to partition: {} offset: {}",
                    event.getOrderId(),
                    result.getRecordMetadata().partition(),
                    result.getRecordMetadata().offset());
            }
        });
    }
}

// application.yml for Kafka
spring:
  kafka:
    producer:
      bootstrap-servers: kafka:9092
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all              # wait for all replicas to ack (strongest guarantee)
      retries: 3
      properties:
        enable.idempotence: true  # exactly-once for producer
    consumer:
      bootstrap-servers: kafka:9092
      group-id: order-service
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      auto-offset-reset: earliest   # start from beginning if no committed offset
      enable-auto-commit: false     # MANUAL commit (safer)
      properties:
        spring.json.trusted.packages: "com.myapp.events"
```

```java
// Spring Boot Kafka Consumer with DLQ and manual commit
@Component
@RequiredArgsConstructor
@Slf4j
public class InventoryEventConsumer {

    @KafkaListener(
        topics = "orders.order.created",
        groupId = "inventory-service",
        containerFactory = "kafkaListenerContainerFactory"
    )
    @Transactional  // DB transaction aligned with Kafka commit
    public void handleOrderCreated(
            @Payload OrderEvent event,
            @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
            @Header(KafkaHeaders.OFFSET) long offset,
            Acknowledgment acknowledgment) {

        log.info("Received order event: {} from partition: {} offset: {}",
            event.getOrderId(), partition, offset);

        try {
            inventoryService.reserveInventory(event);
            acknowledgment.acknowledge();  // Commit AFTER successful processing
            log.info("Successfully processed order: {}", event.getOrderId());

        } catch (InsufficientInventoryException e) {
            // Business error → send to DLQ, acknowledge to avoid reprocessing
            log.warn("Insufficient inventory for order: {}", event.getOrderId());
            publishToDLQ(event, e.getMessage());
            acknowledgment.acknowledge();

        } catch (Exception e) {
            // Technical error → DON'T acknowledge → Kafka will retry
            log.error("Failed to process order: {}", event.getOrderId(), e);
            throw e;  // Will trigger retry based on error handler config
        }
    }

    @KafkaListener(topics = "orders.order.created.DLT")  // Dead Letter Topic
    public void handleDLQ(OrderEvent event) {
        log.error("Processing DLQ message for order: {}", event.getOrderId());
        alertingService.notifyOps("DLQ message received", event);
    }
}

// Error Handler Config:
@Bean
public DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> kafkaTemplate) {
    // Dead Letter Publishing Recoverer
    DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(kafkaTemplate);
    // Retry 3 times with exponential backoff, then send to DLT
    ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(3);
    backOff.setInitialInterval(1000);   // 1s, 2s, 4s
    backOff.setMultiplier(2);
    return new DefaultErrorHandler(recoverer, backOff);
}
```

### 4.3 RabbitMQ

```
Architecture:
  Producer → Exchange → [Binding Rules] → Queue → Consumer

Exchange Types:
  direct   → routing_key exact match        (e.g., "email.send")
  topic    → routing_key wildcard            (e.g., "email.*", "*.critical")
  fanout   → broadcast to ALL bound queues   (no routing key)
  headers  → match on message headers

Recommended Setup for Microservices:
  1 default exchange → Route by queue name (simple P2P)
  Topic exchange → Event-driven fan-out

DLQ in RabbitMQ (built-in):
  x-dead-letter-exchange: dlx
  x-dead-letter-routing-key: orders.created.dead
  x-message-ttl: 3600000  (expire message in 1hr)
  x-max-length: 10000      (max messages in queue)

application.yml:
spring:
  rabbitmq:
    host: rabbitmq
    port: 5672
    username: user
    password: password
    listener:
      simple:
        acknowledge-mode: manual  # manual ack
        retry:
          enabled: true
          max-attempts: 3
          initial-interval: 1000ms
          multiplier: 2
```

### 4.4 Kafka vs RabbitMQ: When to Choose?

```
Choose KAFKA when:
  ✓ High throughput (millions msg/sec)
  ✓ Need to replay events (event sourcing, audit)
  ✓ Multiple independent consumers (fan-out at scale)
  ✓ Stream processing (Kafka Streams, Flink)
  ✓ Data pipelines (ETL, CDC)
  ✗ Complex routing logic
  ✗ Need low message latency (< 1ms)

Choose RABBITMQ when:
  ✓ Complex routing (topic/header exchanges)
  ✓ Task queues (work distribution)
  ✓ Priority queues
  ✓ Simple setup, lower ops complexity
  ✓ Traditional request-response (RPC pattern)
  ✗ High throughput streaming
  ✗ Event replay needed

Both: Always design for IDEMPOTENT consumers!
      (same message processed N times = same result)
```

---

## PART 5: REDIS CACHE (ADVANCED)

### 5.1 Data Structures & When to Use

```
String:   Simple key-value, counters, session tokens
          SET user:1:token "abc123" EX 3600    (with TTL)
          INCR page:views:today                 (atomic counter)

Hash:     Object storage (fields within key)
          HSET user:1 name "John" email "j@test.com" age 30
          HGET user:1 name → "John"
          HGETALL user:1   → all fields (efficient than multiple GETs)

List:     Ordered (push/pop), message queue, activity feed
          LPUSH notifications:user:1 "new message"
          LRANGE notifications:user:1 0 9    (last 10 notifications)

Set:      Unordered unique members, tags, followers
          SADD user:1:tags "java" "spring" "backend"
          SISMEMBER user:1:tags "java"  → 1 (yes)
          SUNION user:1:tags user:2:tags  (union tags)

Sorted Set: Ranking, leaderboard, rate limiting
          ZADD leaderboard 300 "player1" 500 "player2" 100 "player3"
          ZREVRANGE leaderboard 0 9 WITHSCORES  (top 10 with scores)
          ZRANK leaderboard "player1"           (rank = 1, 0-indexed)

Stream:   Reliable message queue (like Kafka mini)
          XADD events * type "order.created" orderId "123"
          XREAD GROUP mygroup consumer1 STREAMS events >  (read new)
```

### 5.2 Caching Strategies

```
Cache-Aside (Lazy Loading) — MOST COMMON:
  Read:  Check cache → HIT: return | MISS: load from DB → populate cache → return
  Write: Write to DB → invalidate cache (or update cache)
  Pro:  Resilient (cache failure → fall back to DB)
  Con:  Cache miss on first access (cold start problem)

Write-Through — Strong Consistency:
  Write: Write to DB AND cache synchronously
  Read:  Always from cache (no miss after write)
  Pro:  Cache always fresh
  Con:  Higher write latency (2 writes)

Write-Behind (Write-Back) — High Write Performance:
  Write: Write to cache → async flush to DB
  Read:  From cache (always fast)
  Pro:  Extremely fast writes
  Con:  Data loss risk if cache crashes before flush
  Use:  Session data, rate counters, non-critical data

Cache Stampede Protection (Dog-pile effect):
  Problem: Entry expires → 1000 requests simultaneously → 1000 DB queries
  Solution 1: Probabilistic Early Expiration (pre-refresh before TTL)
  Solution 2: Mutex/Lock — only 1 thread refreshes, others wait
  Solution 3: Jitter — TTL = base + random(0, base*0.1) (spread expiry)
```

```java
// Spring Boot Redis — production patterns
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer()); // JSON
        template.setHashKeySerializer(new StringRedisSerializer());
        template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }

    @Bean
    public CacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))                  // default TTL
            .serializeKeysWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer()))
            .disableCachingNullValues();                        // don't cache nulls

        Map<String, RedisCacheConfiguration> cacheConfigs = new HashMap<>();
        cacheConfigs.put("users",    config.entryTtl(Duration.ofMinutes(30)));
        cacheConfigs.put("products", config.entryTtl(Duration.ofHours(1)));
        cacheConfigs.put("sessions", config.entryTtl(Duration.ofDays(1)));

        return RedisCacheManager.builder(factory)
            .cacheDefaults(config)
            .withInitialCacheConfigurations(cacheConfigs)
            .build();
    }
}

// Service with caching:
@Service
@RequiredArgsConstructor
public class UserService {

    @Cacheable(value = "users", key = "#userId")          // Redis: users::123
    @Transactional(readOnly = true)
    public UserDTO findById(Long userId) { ... }

    @CacheEvict(value = "users", key = "#userId")         // Remove from cache
    @Transactional
    public UserDTO updateUser(Long userId, UpdateRequest request) { ... }

    @CachePut(value = "users", key = "#result.id")        // Update cache after save
    @Transactional
    public UserDTO createUser(CreateUserRequest request) { ... }

    @CacheEvict(value = "users", allEntries = true)        // Clear all users cache
    public void clearCache() {}
}

// Key naming convention: service:entity:id
// users::123           (Spring auto-generates)
// Custom: "user:" + userId + ":profile"
// Namespace: "prod:user:123" (environment prefix)
```

### 5.3 Eviction Policies

```
Policy          When to Use                  Behavior
──────────────────────────────────────────────────────────────────────
allkeys-lru     General caching (RECOMMENDED) Remove least recently used across ALL keys
allkeys-lfu     Stable hot data               Remove least frequently used across ALL keys
volatile-lru    Mix of persistent + cached   Remove LRU with TTL only
volatile-ttl    TTL-driven expiry            Remove soonest-expiring keys
noeviction      Primary database mode        Return error on write when full

Set in config or command:
  maxmemory 256mb
  maxmemory-policy allkeys-lru
```

### 5.4 High Availability

```
Redis Sentinel (HA — medium scale):
  - 1 Master + 2 Replicas + 3 Sentinels (quorum voting)
  - Auto-failover when master fails
  - Sentinel monitors health, elects new master
  - Client connects to sentinel, gets master address
  - Use when: dataset fits in single node

Redis Cluster (Horizontal Scaling):
  - Min 3 master + 3 replica nodes
  - Data sharded across masters (16384 hash slots)
  - Each master owns ~5461 slots
  - Auto-failover + auto-resharding
  - Use when: dataset > single node capacity OR write throughput needs scaling

Spring config for Cluster:
spring:
  data:
    redis:
      cluster:
        nodes:
          - redis-node-1:6379
          - redis-node-2:6379
          - redis-node-3:6379
        max-redirects: 3

Commands to never use in production:
  KEYS *      → Blocks Redis! Use SCAN instead
  FLUSHALL    → Deletes everything
  DEBUG SLEEP → Blocks server

Monitoring metrics (redis-cli INFO):
  used_memory                  → memory usage
  keyspace_hits / keyspace_misses → cache hit rate
  evicted_keys                 → eviction pressure (should be 0)
  connected_clients            → connection count
  slowlog get 25               → slow commands
```

---

## PART 6: NGINX

### 6.1 Core Concepts

```
Nginx as:
  1. Web Server        → Serve static files (HTML, CSS, JS, images)
  2. Reverse Proxy     → Forward requests to backend services
  3. Load Balancer     → Distribute traffic across multiple backends
  4. API Gateway       → Rate limiting, auth, SSL termination, routing
  5. Cache Server      → Cache backend responses

Configuration hierarchy:
  nginx.conf
    http { ... }           → HTTP global settings
      upstream { ... }     → Backend server pools
      server { ... }       → Virtual host (domain/port)
        location { ... }   → URL pattern routing
```

### 6.2 Complete Production nginx.conf

```nginx
# /etc/nginx/nginx.conf

worker_processes auto;          # Auto-detect CPU cores
worker_connections 4096;        # Max connections per worker
worker_rlimit_nofile 65535;     # Increase OS file descriptor limit

events {
    use epoll;                  # Linux event model (most efficient)
    multi_accept on;            # Accept multiple connections per event
}

http {
    # Basic settings
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    sendfile      on;           # Efficient file serving
    tcp_nopush    on;           # Batch TCP packets
    tcp_nodelay   on;           # Low latency for small packets
    keepalive_timeout 65;       # Keep connection alive 65s

    # Hide nginx version (security)
    server_tokens off;

    # Logging
    log_format main '$remote_addr - [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for" '
                    'rt=$request_time uct=$upstream_connect_time '
                    'uht=$upstream_header_time urt=$upstream_response_time';
    access_log /var/log/nginx/access.log main;
    error_log  /var/log/nginx/error.log warn;

    # Compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript;
    gzip_min_length 1024;
    gzip_comp_level 6;

    # Rate Limiting zones (define in http block)
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=100r/m;    # 100 req/min per IP
    limit_req_zone $binary_remote_addr zone=login_limit:10m rate=5r/m;    # 5 req/min for auth
    limit_conn_zone $binary_remote_addr zone=conn_limit:10m;              # Connection limit

    # Upstream pools (backend services)
    upstream user_service {
        least_conn;             # Route to server with fewest connections
        server user-svc-1:8080 weight=3;    # Gets 3x more traffic
        server user-svc-2:8080 weight=1;
        server user-svc-3:8080 backup;      # Only used if others fail
        keepalive 32;           # Reuse 32 connections (connection pooling!)
    }

    upstream order_service {
        server order-svc-1:8081;
        server order-svc-2:8081;
        keepalive 32;
    }

    # SSL server
    server {
        listen 443 ssl http2;           # Enable HTTP/2
        server_name api.mydomain.com;

        # SSL Configuration
        ssl_certificate     /etc/letsencrypt/live/api.mydomain.com/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/api.mydomain.com/privkey.pem;
        ssl_protocols       TLSv1.2 TLSv1.3;  # Disable TLS 1.0, 1.1
        ssl_ciphers         ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
        ssl_prefer_server_ciphers on;
        ssl_session_cache   shared:SSL:20m;    # Session cache (reuse TLS handshake)
        ssl_session_timeout 4h;
        ssl_stapling        on;                # OCSP stapling (faster cert validation)
        ssl_stapling_verify on;

        # Security Headers
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
        add_header X-Content-Type-Options nosniff always;
        add_header X-Frame-Options DENY always;
        add_header X-XSS-Protection "1; mode=block" always;
        add_header Content-Security-Policy "default-src 'self'" always;

        # Pass real client info to backends
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout    60s;
        proxy_read_timeout    60s;

        # API Routes
        location /api/v1/users {
            limit_req zone=api_limit burst=20 nodelay;   # Rate limit
            limit_conn conn_limit 10;                    # Max 10 connections per IP
            proxy_pass http://user_service;
            proxy_http_version 1.1;
            proxy_set_header Connection "";              # Enable keepalive to upstream
        }

        location /api/v1/auth {
            limit_req zone=login_limit burst=5 nodelay;  # Stricter rate limit for auth!
            limit_req_status 429;
            proxy_pass http://user_service;
        }

        location /api/v1/orders {
            limit_req zone=api_limit burst=20 nodelay;
            proxy_pass http://order_service;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
        }

        # Health check endpoint (no rate limit, no auth)
        location /health {
            access_log off;                              # Don't log health checks
            return 200 'OK';
            add_header Content-Type text/plain;
        }

        # Static files with caching
        location /static {
            root /var/www;
            expires 30d;                                 # Cache for 30 days
            add_header Cache-Control "public, immutable";
        }

        # Default: 404
        location / {
            return 404 '{"error": "Not Found"}';
            add_header Content-Type application/json;
        }
    }

    # Redirect HTTP → HTTPS
    server {
        listen 80;
        server_name api.mydomain.com;
        return 301 https://$server_name$request_uri;
    }
}
```

### 6.3 Nginx Troubleshooting

```bash
# Test config before reload (critical!)
nginx -t

# Reload without downtime
nginx -s reload

# Check logs
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log

# Common issues:
# 502 Bad Gateway  → Backend is down or unreachable
# 503 Service Unavailable → All backends failed
# 429 Too Many Requests → Rate limit triggered
# 504 Gateway Timeout → Backend too slow (increase proxy_read_timeout)

# Debug upstream:
# In location: add_header X-Upstream $upstream_addr; (shows which backend served)
```

---

## PART 7: DATABASE — DEEP DIVE

### 7.1 ACID & Transactions

```
ACID Properties:
  Atomicity   → All or nothing (COMMIT or ROLLBACK)
  Consistency → DB always valid state (constraints satisfied)
  Isolation   → Concurrent transactions don't interfere
  Durability  → Committed data survives crash (disk write)

Isolation Levels (and problems they prevent):
  READ UNCOMMITTED   → Can read dirty data (rarely used)
  READ COMMITTED     → No dirty reads (PostgreSQL default)
  REPEATABLE READ    → No dirty/non-repeatable reads (MySQL default)
  SERIALIZABLE       → Full isolation (slowest, use sparingly)

Problems prevented:
  None (READ UNCOMMITTED): Dirty read, Non-repeatable read, Phantom read
  READ COMMITTED:          ← prevents Dirty read
  REPEATABLE READ:         ← prevents Dirty + Non-repeatable read
  SERIALIZABLE:            ← prevents all (Dirty + Non-repeatable + Phantom)

In Spring:
@Transactional(isolation = Isolation.READ_COMMITTED)   // explicit
@Transactional(readOnly = true)                        // no locks for reads
@Transactional(timeout = 30)                           // fail after 30s
@Transactional(rollbackFor = BusinessException.class)  // rollback on custom exception
```

### 7.2 Indexing Strategy

```sql
-- When to add indexes:
-- ✓ WHERE clause columns
-- ✓ JOIN columns (foreign keys ALWAYS need index!)
-- ✓ ORDER BY / GROUP BY columns
-- ✓ High-cardinality columns (many distinct values)

-- ❌ DON'T index:
-- Boolean/Enum with few values (low cardinality)
-- Columns updated very frequently
-- Small tables (< 1000 rows)

-- B-tree index (default): for =, >, <, BETWEEN, LIKE 'prefix%'
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_user_id ON orders(user_id);  -- FK always!
CREATE INDEX idx_orders_created_at ON orders(created_at);

-- Composite index (order matters! Left-most prefix rule)
CREATE INDEX idx_orders_status_created ON orders(status, created_at);
-- ✓ Used for: WHERE status = 'PENDING'
-- ✓ Used for: WHERE status = 'PENDING' AND created_at > '2024-01-01'
-- ✗ NOT used for: WHERE created_at > '2024-01-01' (status not first!)

-- Partial index (PostgreSQL): index only relevant rows
CREATE INDEX idx_orders_pending ON orders(user_id) WHERE status = 'PENDING';

-- Covering index: all SELECT columns in index (no table lookup)
CREATE INDEX idx_orders_covering ON orders(user_id, status, total);
-- Query: SELECT status, total FROM orders WHERE user_id = 1
-- → Satisfied entirely from index (index-only scan)

-- EXPLAIN ANALYZE: always check your queries!
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 1 ORDER BY created_at DESC LIMIT 10;
-- Look for:
--   Seq Scan → BAD (full table scan, need index!)
--   Index Scan → GOOD (using index)
--   Index Only Scan → BEST (covering index)
--   cost=X..Y → Y is total cost (lower is better)
```

### 7.3 PostgreSQL Production Tuning

```sql
-- postgresql.conf key settings:

-- Memory (for 8GB RAM server):
shared_buffers = 2GB            -- 25% of RAM (working set cache)
effective_cache_size = 6GB      -- 75% of RAM (PostgreSQL cost estimation hint)
work_mem = 64MB                 -- Per sort/hash operation (careful!)
maintenance_work_mem = 512MB    -- For VACUUM, CREATE INDEX

-- WAL (Write-Ahead Log):
wal_buffers = 64MB              -- WAL write buffer
checkpoint_completion_target = 0.9  -- spread checkpoint I/O

-- Query tuning:
random_page_cost = 1.1          -- For SSD (default 4.0 for HDD)
effective_io_concurrency = 200  -- For SSD

-- Connection pooling REQUIRED:
-- PostgreSQL: 1 process per connection (expensive!)
-- Use PgBouncer in transaction mode:
max_connections = 100           -- Keep low! PgBouncer handles pooling
```

```sql
-- Useful PostgreSQL monitoring queries:

-- Slow queries (requires pg_stat_statements extension):
SELECT query, calls, total_exec_time/calls AS avg_ms, rows
FROM pg_stat_statements
ORDER BY avg_ms DESC
LIMIT 20;

-- Table sizes:
SELECT schemaname, tablename,
       pg_size_pretty(pg_total_relation_size(schemaname || '.' || tablename)) AS total_size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname || '.' || tablename) DESC;

-- Index usage (find unused indexes):
SELECT indexname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
WHERE idx_scan = 0   -- Never used!
AND indexrelname NOT LIKE 'pg_toast_%';

-- Lock monitoring:
SELECT pid, wait_event_type, wait_event, state, query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';

-- VACUUM status:
SELECT relname, last_vacuum, last_analyze, n_dead_tup, n_live_tup
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

### 7.4 MySQL Production Tuning

```sql
-- my.cnf key settings (for 8GB RAM server):
[mysqld]
innodb_buffer_pool_size = 4G           # 50-80% of RAM (most important!)
innodb_buffer_pool_instances = 4       # 1 per GB of buffer pool
innodb_log_file_size = 1G             # Larger = better write performance
innodb_flush_log_at_trx_commit = 1    # 1=safe (ACID), 2=performance
innodb_flush_method = O_DIRECT        # Bypass OS cache (direct I/O)

max_connections = 200
thread_cache_size = 50
query_cache_type = 0                  # Disable query cache (deprecated in 8.0)
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 1                   # Log queries > 1 second

-- MySQL monitoring:
SHOW STATUS LIKE 'Innodb_buffer_pool%';  -- Buffer pool stats
SHOW PROCESSLIST;                         -- Active connections
SHOW ENGINE INNODB STATUS\G              -- Detailed InnoDB status
EXPLAIN FORMAT=JSON SELECT ...;          -- Query execution plan
```

### 7.5 Replication & Scalability

```
Read Replicas Pattern:
  Master  ← Writes only
  Replica ← Reads only (reporting, analytics, cache miss fallback)

Spring config for read/write routing:
@Configuration
public class DataSourceConfig {
    @Bean @Primary
    public DataSource routingDataSource(
            @Qualifier("master") DataSource master,
            @Qualifier("replica") DataSource replica) {
        return new ReplicationRoutingDataSource(master, replica);
        // writes → master, @Transactional(readOnly=true) → replica
    }
}

Replication Lag:
  Problem: Write to master → read from replica (stale data!)
  Solutions:
    1. Critical reads: always from master (override)
    2. Read-your-writes: route user to master for X seconds after write
    3. Replica lag monitoring: lag > 5s → alert!

Partitioning (for large tables):
  Range: partition by date (archive old data)
  Hash:  partition by hash(user_id) for even distribution
  List:  partition by category/region

PostgreSQL declarative partitioning:
CREATE TABLE orders (id BIGINT, created_at DATE, ...)
    PARTITION BY RANGE (created_at);

CREATE TABLE orders_2024 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
CREATE TABLE orders_2025 PARTITION OF orders
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
```

---

## PART 8: INFRASTRUCTURE DECISION MATRIX

```
SCENARIO                           SOLUTION
─────────────────────────────────────────────────────────────────────
Serve static files                 Nginx / CDN (CloudFront, Fastly)
SSL termination                    Nginx or Load Balancer
Rate limiting                      Nginx + Redis / API Gateway
Load balance HTTP                  Nginx (Layer 7) / HAProxy
Load balance TCP                   HAProxy / Nginx stream (Layer 4)
Container orchestration            Kubernetes
Container local dev                Docker Compose
Service discovery                  Kubernetes Services + CoreDNS
Config management                  K8s ConfigMap + Secrets + Vault
Auto-scaling                       K8s HPA + KEDA
Message queue (stream)             Kafka
Message queue (task)               RabbitMQ / Redis Streams
Cache (L2 distributed)             Redis
Cache (L1 in-process)              Caffeine (Java)
Session storage                    Redis
Full-text search                   Elasticsearch / PostgreSQL FTS
OLTP workload                      PostgreSQL / MySQL
OLAP / Analytics                   ClickHouse / BigQuery / Redshift
Time-series metrics                InfluxDB / TimescaleDB / Prometheus
Document store                     MongoDB
Graph data                         Neo4j
Multi-region distributed           CockroachDB / YugabyteDB
```

---

## QUICK REFERENCE COMMANDS

```bash
# Docker
docker ps                          # running containers
docker images                      # local images
docker logs -f --tail=100 cname   # follow logs
docker stats                       # resource usage
docker system prune -af            # clean all

# kubectl
kubectl get pods -n prod -w        # watch pods
kubectl logs pod-name -f --tail=100
kubectl exec -it pod-name -- sh
kubectl rollout undo deploy/app    # ROLLBACK
kubectl top pods                   # resource usage
kubectl describe pod pod-name      # debug events

# Redis CLI
redis-cli ping                     # health check
redis-cli INFO memory              # memory stats
redis-cli MONITOR                  # watch all commands (dev only!)
redis-cli SCAN 0 MATCH "user:*" COUNT 100  # scan keys (NOT KEYS *!)
redis-cli SLOWLOG GET 10           # recent slow commands

# PostgreSQL
psql -U user -d database           # connect
\dt                                # list tables
\di                                # list indexes
\l                                 # list databases
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;  # full execution plan

# MySQL
mysql -u user -p database
SHOW PROCESSLIST;
SHOW STATUS LIKE 'Threads%';
EXPLAIN FORMAT=JSON SELECT ...;
```
