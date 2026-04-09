---
name: api_security_best_practices
description: |
  16 API Security Best Practices từ Curity (expert OAuth/OIDC source).
  Covers: Gateway, OAuth, JWT internals/externals, Token Exchange,
  Scopes/Claims, Zero Trust, JWKS, Audit, Token Handler pattern.
  Source: https://curity.io/resources/learn/api-security-best-practices/
---

# API Security Best Practices (Curity)

> Source: https://curity.io/resources/learn/api-security-best-practices/  
> By: Curity — leading OAuth/OIDC identity server company

---

## 16 BEST PRACTICES OVERVIEW

| # | Practice | Priority |
|---|----------|----------|
| 1 | Always Use a Gateway | 🔴 Critical |
| 2 | Always Use a Central OAuth Server | 🔴 Critical |
| 3 | Only Use JWTs Internally | 🔴 Critical |
| 4 | Use Token Exchange When Sharing Tokens | 🟠 High |
| 5 | Use Scopes for Coarse-Grained Access Control | 🔴 Critical |
| 6 | Use Claims for Fine-Grained Access Control | 🔴 Critical |
| 7 | Trust No One (Zero Trust) | 🔴 Critical |
| 8 | Create/Reuse Libraries for JWT Validation | 🟠 High |
| 9 | Do Not Mix Authentication Methods | 🟠 High |
| 10 | Protect ALL APIs (including internal) | 🔴 Critical |
| 11 | Issue JWTs for Internal Clients | 🟡 Medium |
| 12 | Use JWKS for Key Distribution | 🟠 High |
| 13 | Always Audit | 🟠 High |
| 14 | Manage Claims Centrally | 🟠 High |
| 15 | Monitor for Abuse (Not Just Breaches) | 🟡 Medium |
| 16 | Keep Tokens Secure (Token Handler Pattern) | 🔴 Critical |

---

## 1. ALWAYS USE A GATEWAY

```
Without gateway: each service must implement:
  ✗ Rate limiting
  ✗ IP blocking
  ✗ TLS termination
  ✗ Request logging
  ✗ Auth/token validation
  ✗ Path rewriting

With API Gateway (centralized):
  ✓ Single point of enforcement
  ✓ Easy to apply cross-cutting concerns
  ✓ Business metrics aggregation
  ✓ Circuit breaking

Popular gateways:
  Kong / NGINX / AWS API Gateway / Azure API Management
  Spring Cloud Gateway / Envoy / Traefik
```

```yaml
# Spring Cloud Gateway example:
spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://user-service
          predicates:
            - Path=/api/users/**
          filters:
            - TokenRelay=     # forward OAuth token
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 100
                redis-rate-limiter.burstCapacity: 200
```

---

## 2. ALWAYS USE A CENTRAL OAUTH SERVER (Authorization Server)

```
NEVER let:
  ✗ Individual APIs issue tokens
  ✗ API Gateway issue tokens
  ✗ Multiple token issuers

ALWAYS use single OAuth server for:
  ✓ Client authentication
  ✓ User authentication
  ✓ Token signing (centralized keys)
  ✓ Token lifecycle (issue, refresh, revoke)
  ✓ Access control policies

Flow:
  Client → OAuth Server → Access Token
  Client → API (with token) → API validates token with OAuth Server/JWKS
```

```java
// Spring Authorization Server (production-ready OAuth AS):
@Configuration
public class AuthorizationServerConfig {
    @Bean
    public RegisteredClientRepository registeredClientRepository() {
        RegisteredClient client = RegisteredClient.withId(UUID.randomUUID().toString())
            .clientId("my-api-client")
            .clientSecret(encoder.encode("secret"))
            .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
            .authorizationGrantType(AuthorizationGrantType.CLIENT_CREDENTIALS)
            .scope("api:read")
            .scope("api:write")
            .build();
        return new InMemoryRegisteredClientRepository(client);
    }
}
```

---

## 3. ONLY USE JWTs INTERNALLY (Opaque tokens externally)

```
Problem with JWTs to external clients:
  ✗ Claims are easily decoded (Base64, NOT encrypted by default)
  ✗ Privacy risk: user data exposed to 3rd parties
  ✗ Breaking change risk: clients depend on JWT payload structure

Solution:
  External clients → Opaque tokens (random string, no payload)
  Internal services → JWT (rich claims, no round-trip to AS)

Patterns:
  1. Phantom Token Pattern:
     Client → Gateway (opaque token) → AS introspection → JWT → Service
     
  2. Split Token Pattern:
     Header.Payload stored in backend, Signature given to client
     Client sends signature, backend reconstructs full JWT
```

```java
// JWT validation in Spring Boot:
@Component
public class JwtAuthFilter extends OncePerRequestFilter {
    private final JwtDecoder jwtDecoder;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
            HttpServletResponse response, FilterChain chain) throws Exception {
        String token = extractBearerToken(request);
        if (token != null) {
            try {
                Jwt jwt = jwtDecoder.decode(token);  // validates signature + expiry
                // Extract claims:
                String subject = jwt.getSubject();
                List<String> scopes = jwt.getClaimAsStringList("scope");
                Authentication auth = createAuthentication(jwt, scopes);
                SecurityContextHolder.getContext().setAuthentication(auth);
            } catch (JwtException e) {
                response.sendError(HttpServletResponse.SC_UNAUTHORIZED, "Invalid token");
                return;
            }
        }
        chain.doFilter(request, response);
    }
}
```

---

## 4. TOKEN EXCHANGE WHEN CALLING OTHER SERVICES

```
Problem: Service A calls Service B with original user token
  → Service B gets ALL user permissions (over-privileged)
  → Token reuse → security risk

Solution: Token Exchange (RFC 8693)
  Service A → OAuth Server (token exchange) → New token (scoped for B)
  Service A → Service B with scoped token

Benefits:
  ✓ Principle of least privilege
  ✓ Each service gets only what it needs
  ✓ Prevents token relay attacks
  ✓ Audit trail (which service asked for what)
```

```java
// Token Exchange request:
POST /oauth/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<original_access_token>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&audience=service-b
&scope=service-b:read

// Spring Security + WebClient with token propagation:
@Bean
public WebClient userServiceClient(OAuth2AuthorizedClientManager manager) {
    var oauth2Client = new ServletOAuth2AuthorizedClientExchangeFilterFunction(manager);
    return WebClient.builder()
        .apply(oauth2Client.oauth2Configuration())
        .baseUrl("http://user-service")
        .build();
}
```

---

## 5. SCOPES FOR COARSE-GRAINED ACCESS CONTROL

```
Scopes = API capabilities a client is ALLOWED to use
  scope: "products:read" → can read products
  scope: "products:write" → can create/update products
  scope: "admin" → admin operations

Verification at:
  1. API Gateway → reject token without required scope early
  2. API itself → double-check (defense in depth)

Scope Design:
  Prefer: resource:action (products:read, orders:write)
  Avoid: too broad (admin), too narrow (product.read.price)

Spring Security scope check:
  .requestMatchers(POST, "/api/products").hasAuthority("SCOPE_products:write")
  .requestMatchers(GET, "/api/products/**").hasAuthority("SCOPE_products:read")
```

---

## 6. CLAIMS FOR FINE-GRAINED ACCESS CONTROL

```
Claims = Identity attributes asserted by the OAuth server
  sub: "user123" → who the user is
  email: "user@example.com"
  roles: ["admin", "editor"]
  tenant_id: "tenant_abc"
  subscription: "premium"
  
Fine-grained control at API level:
  ✓ Can user access THIS specific resource?
  ✓ Can user see THIS data (not another user's)?
  ✓ What data level can user retrieve?

OWASP API Top 10 #1: Broken Object Level Authorization (BOLA)
  → User A can access User B's data because API doesn't check ownership
```

```java
// Example: fine-grained claims check
@GetMapping("/orders/{orderId}")
public ResponseEntity<OrderDTO> getOrder(@PathVariable Long orderId,
                                          @AuthenticationPrincipal Jwt jwt) {
    Order order = orderService.findById(orderId);

    // Coarse: check scope (done by security filter)
    // Fine: check ownership (must do in service layer)
    String userId = jwt.getSubject();
    if (!order.getCustomerId().equals(userId) && !isAdmin(jwt)) {
        throw new AccessDeniedException("Cannot access other user's orders");
    }

    return ResponseEntity.ok(orderMapper.toDTO(order));
}

// Helper to extract claims:
private boolean isAdmin(Jwt jwt) {
    List<String> roles = jwt.getClaimAsStringList("roles");
    return roles != null && roles.contains("ADMIN");
}
```

---

## 7. ZERO TRUST (Trust No One)

```
Zero Trust Principles:
  ✓ Never trust, always verify
  ✓ Assume breach mentality
  ✓ Verify explicitly (every request, every service)
  ✓ Use least privilege access
  ✓ Deny by default, allow by exception

Implementation:
  1. mTLS between services (mutual TLS)
  2. Every service validates JWT even from internal calls
  3. Every service implements its own authz (not just gateway)
  4. Network segmentation + micro-segmentation
  5. Short token lifetimes (15min access, 7d refresh)
```

```java
// Spring Boot: enforce validation even for internal traffic
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()  // Deny by default!
        )
        .oauth2ResourceServer(oauth2 -> oauth2
            .jwt(jwt -> jwt.decoder(jwtDecoder))  // always validate
        )
        .build();
}

// Spring Config for mTLS:
server:
  ssl:
    enabled: true
    client-auth: need        # require client certificate
    key-store: classpath:server.p12
    trust-store: classpath:trusted-clients.p12
```

---

## 8. STANDARDIZE JWT VALIDATION

```java
// Spring Boot resource server (validates JWT automatically):
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://oauth.company.com
          # Spring downloads JWKS automatically from issuer-uri/.well-known/jwks.json

// Custom validation (if needed):
@Bean
public JwtDecoder jwtDecoder() {
    NimbusJwtDecoder decoder = JwtDecoders.fromIssuerLocation(issuerUri);
    
    // Add custom validators:
    OAuth2TokenValidator<Jwt> validators = new DelegatingOAuth2TokenValidator<>(
        JwtValidators.createDefaultWithIssuer(issuerUri),
        new AudienceValidator("my-api"),     // validate 'aud' claim
        new ScopeValidator("api:access")     // custom scope check
    );
    
    decoder.setJwtValidator(validators);
    return decoder;
}

// JWT claims you MUST validate:
// 1. iss (issuer) - is this token from trusted AS?
// 2. aud (audience) - is this token meant for this API?
// 3. exp (expiry) - is the token still valid?
// 4. nbf (not before) - is the token valid yet? (optional)
// 5. iat (issued at) - for auditing
// 6. sub (subject) - who is this token for?
// 7. signature - is the token tampered?
```

---

## 9. DO NOT MIX AUTHENTICATION METHODS

```
Example of BAD mixing:
  ✗ Endpoint X: requires MFA (strong)
  ✗ Endpoint X also: accepts Basic Auth (weak)
  → Attacker uses Basic Auth to bypass MFA

Rules:
  ✓ One auth method per resource (strongest wins)
  ✓ Internal services: client_credentials (machine-to-machine)
  ✓ User-facing APIs: authorization_code + PKCE
  ✓ Deprecated: Resource Owner Password (avoid), Implicit (deprecated)
```

---

## 10. PROTECT ALL APIs (Including Internal)

```
Common mistake:
  ✗ Internal service: "it's behind firewall, no auth needed"
  → Insider threat / lateral movement after breach

Best Practice:
  ✓ All APIs require authentication (machine or user)
  ✓ Service-to-service: use client_credentials flow
  ✓ Internal doesn't mean trusted
  ✓ NEVER rely on "security by obscurity" (hidden endpoints)

Service identity (Kubernetes):
  - Kubernetes Service Accounts + Workload Identity
  - SPIFFE/SPIRE for service identity
  - Istio mTLS (automatic mTLS between pods)
```

---

## 12. USE JWKS FOR KEY DISTRIBUTION

```
Problem with hardcoded public keys:
  ✗ Key rotation = update all services
  ✗ Downtime during rotation
  ✗ Manual error-prone process

JWKS (JSON Web Key Set):
  ✓ Dynamic key discovery from endpoint
  ✓ OAuth server rotates keys without service changes
  ✓ Services cache + refresh when unknown kid found
  ✓ Multiple keys in parallel (old + new during rotation)

JWKS endpoint: GET /.well-known/jwks.json
{
  "keys": [
    {"kty":"RSA","kid":"key1","use":"sig","n":"...","e":"AQAB"},
    {"kty":"RSA","kid":"key2","use":"sig","n":"...","e":"AQAB"}  // new key
  ]
}
```

---

## 14. MANAGE CLAIMS CENTRALLY

```
ALL claims should come from the OAuth server:
  ✓ OneSource of truth for identity data
  ✓ Consistent claims across all services
  ✓ No downstream enrichment that bypasses authz

Anti-pattern:
  ✗ Service A adds custom claims to user context
  ✗ Service B trusts those claims without verification
  → Data integrity issues, security bypass

Pattern:
  OAuth Server → Token with pre-agreed claims
  API → reads claims from verified JWT
  API → queries own data store for business data (if needed)
```

---

## 15. MONITOR FOR ABUSE

```java
// What to watch for:
// 1. Sequential ID iteration (scraping): /users/1, /users/2, /users/3...
// 2. Unusual patterns: 1 user, 1000 requests/min
// 3. Unexpected Content-Type headers
// 4. Multiple client IDs from same IP (rate limit bypass)
// 5. Tokens reused after logout

// Spring Boot actuator + Micrometer metrics:
@Autowired MeterRegistry registry;

// Track API abuse patterns:
registry.counter("api.requests.suspicious",
    "endpoint", "/api/users",
    "reason", "sequential_id_scan"
).increment();

// AOP-based request monitoring:
@Aspect @Component @Slf4j
public class ApiAbuseMonitor {
    @AfterReturning(pointcut = "execution(* *..controller.*.*(..))")
    public void monitorResponse(JoinPoint jp) {
        // Log response details for audit/monitoring
    }
}
```

---

## 16. TOKEN HANDLER PATTERN (Secure Browser Tokens)

```
Problem: SPA (Single Page App) + tokens in browser
  ✗ localStorage → vulnerable to XSS
  ✗ sessionStorage → vulnerable to XSS
  ✗ JS-accessible memory → vulnerable to JS injection

Solution: Backend-for-Frontend (Token Handler Pattern)
  Browser → BFF (Backend for Frontend) → tokenless
  BFF stores tokens → issues httpOnly secure cookie to browser

Flow:
  1. Browser redirects to OAuth server for login
  2. OAuth server redirects back to BFF (not browser) with code
  3. BFF exchanges code for tokens (stored server-side)
  4. BFF issues encrypted httpOnly session cookie to browser
  5. Browser sends cookie with each request
  6. BFF decrypts cookie → retrieves token → calls API

Benefits:
  ✓ Tokens NEVER in browser JS memory
  ✓ Protected from XSS (JS can't read httpOnly cookies)
  ✓ SameSite=Strict protects from CSRF
```

---

## QUICK REFERENCE: OAUTH FLOWS

```
Authorization Code + PKCE (Web Apps, Mobile):
  User → Browser → OAuth Server → Code → App → Token
  Use when: user is present, public clients

Client Credentials (Service-to-Service M2M):
  Service → OAuth Server (client_id + secret) → Token
  Use when: no user, backend-to-backend

Device Flow (CLI, Smart TV):
  Device shows code → User approves on phone → Token
  Use when: limited input device

Token Exchange (RFC 8693, Service delegation):
  Subject token + audience → New scoped token
  Use when: service chains, delegation

NEVER use (deprecated):
  ✗ Implicit Flow (deprecated, use PKCE instead)
  ✗ Resource Owner Password (ROPP) - legacy only
```

---

## SECURITY HEADERS CHECKLIST

```http
# Required Headers for API Responses:
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
Content-Security-Policy: default-src 'none'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Cache-Control: no-store         # for sensitive endpoints
Referrer-Policy: no-referrer

# Spring Boot header config:
server:
  servlet:
    context-path: /api
```
```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    return http.headers(headers -> headers
        .httpStrictTransportSecurity(hsts -> hsts
            .includeSubDomains(true).maxAgeInSeconds(31536000))
        .frameOptions(frame -> frame.deny())
        .contentTypeOptions(Customizer.withDefaults())
    ).build();
}
```

---

## SUMMARY: API SECURITY MATURITY MODEL

```
Level 0 - Unprotected (NEVER acceptable):
  ✗ No authentication
  ✗ No authorization

Level 1 - Basic (Minimum):
  ✓ HTTPS only
  ✓ API key authentication
  ✓ Rate limiting

Level 2 - OAuth (Standard):
  ✓ Central OAuth Authorization Server
  ✓ JWT access tokens
  ✓ Scopes for access control
  ✓ API gateway

Level 3 - Advanced (Production-grade):
  ✓ Opaque tokens externally, JWT internally
  ✓ Fine-grained claims-based authz
  ✓ Token Exchange for service-to-service
  ✓ JWKS key rotation
  ✓ Zero Trust (mTLS between services)
  ✓ Token Handler for SPAs
  ✓ Centralized claims management
  ✓ Audit logging + abuse monitoring

Level 4 - Financial Grade (Banks, Healthcare):
  ✓ DPoP (Demonstrating Proof of Possession)
  ✓ Mutual TLS client certificates
  ✓ Pushed Authorization Requests (PAR)
  ✓ JARM (JWT Secured Auth Response Mode)
  ✓ PSD2/FAPI compliance
```
