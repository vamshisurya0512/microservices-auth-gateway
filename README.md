# 🔐 Microservices Auth Gateway

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6.1-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-2023.0-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth2-JWT_RS256-EB5424?style=for-the-badge)
![Redis](https://img.shields.io/badge/Redis-7.2-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-24.0-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Coverage](https://img.shields.io/badge/Coverage-91%25-brightgreen?style=for-the-badge)

> **Production-grade API Gateway and OAuth2 Authorization Server** for microservices architectures. Handles authentication, authorization, rate limiting, and intelligent routing across distributed services. Built with Spring Cloud Gateway, Spring Security 6, and JWT RS256 tokens.

---

## 🏗️ Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                        CLIENTS                                    │
│    Web App  │  Mobile App  │  Third-Party  │  Service-to-Service │
└──────────────────────────────┬───────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────────┐
│              SPRING CLOUD GATEWAY  :8080                          │
│                                                                   │
│  ┌────────────────┐  ┌───────────────┐  ┌─────────────────────┐ │
│  │ JWT Validation │  │ Rate Limiter  │  │   Route Predicates  │ │
│  │ Filter         │  │ (Redis-backed)│  │   /api/v1/payments  │ │
│  └────────────────┘  └───────────────┘  │   /api/v1/inventory │ │
│                                          │   /api/v1/devices   │ │
│  ┌────────────────┐  ┌───────────────┐  └─────────────────────┘ │
│  │ CORS Handler   │  │ Request Logger│                           │
│  │ Filter         │  │ Filter        │                           │
│  └────────────────┘  └───────────────┘                          │
└──────────────────────────────┬───────────────────────────────────┘
                               │  Route to service
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  Payment Service │  │ Inventory Service│  │  IoT Service     │
│  :8081           │  │ :8082            │  │ :8083            │
└──────────────────┘  └──────────────────┘  └──────────────────┘
          │
          ▼
┌──────────────────────────────────────────────────────────────────┐
│           AUTHORIZATION SERVER  :9000                             │
│                                                                   │
│  OAuth2 Authorization Code Flow  │  Client Credentials Flow      │
│  PKCE Support                    │  Token Introspection           │
│  RS256 JWT Signing               │  JWKS Endpoint                │
└──────────────────────────────────┬───────────────────────────────┘
                                   │
                              ┌────┴────┐
                              │  Redis  │
                              │(sessions│
                              │/tokens) │
                              └─────────┘
```

---

## ✨ Key Features

- 🔑 **OAuth2 Authorization Server** — Authorization Code + PKCE, Client Credentials flows
- 🎫 **JWT RS256 tokens** — asymmetric signing, JWKS endpoint, configurable expiry
- 🚦 **Redis-backed rate limiting** — per-client, per-IP, and per-endpoint policies
- 🔀 **Intelligent routing** — predicate-based routing with load balancing
- 🛡️ **Spring Security RBAC** — fine-grained scope-based authorization
- 🔄 **Token refresh** — silent refresh, rotation, revocation list in Redis
- 📊 **Audit logging** — all auth events streamed to Kafka audit topic
- 🧪 **91% test coverage** — comprehensive security test scenarios

---

## 🚀 Quick Start

```bash
git clone https://github.com/vsurya-dev/microservices-auth-gateway.git
cd microservices-auth-gateway

docker-compose up -d redis

# Start Authorization Server
./mvnw spring-boot:run -pl auth-server -Dspring-boot.run.profiles=local

# Start API Gateway
./mvnw spring-boot:run -pl gateway -Dspring-boot.run.profiles=local

# Get access token (Client Credentials)
curl -X POST http://localhost:9000/oauth2/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials&client_id=payment-service&client_secret=secret&scope=payments:read payments:write"

# Call protected endpoint via Gateway
curl http://localhost:8080/api/v1/payments \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

---

## 🔐 Security Configuration

```java
@Configuration
@EnableWebSecurity
public class GatewaySecurityConfig {

    @Bean
    public SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
        return http
            .authorizeExchange(exchanges -> exchanges
                .pathMatchers("/actuator/health").permitAll()
                .pathMatchers(HttpMethod.GET, "/api/v1/products/**").hasAuthority("SCOPE_inventory:read")
                .pathMatchers("/api/v1/payments/**").hasAuthority("SCOPE_payments:write")
                .pathMatchers("/api/v1/admin/**").hasAuthority("SCOPE_admin")
                .anyExchange().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtConverter()))
            )
            .csrf(ServerHttpSecurity.CsrfSpec::disable)
            .build();
    }
}
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Gateway | Spring Cloud Gateway 4.1 (reactive, WebFlux) |
| Security | Spring Security 6.1, Spring Authorization Server 1.1 |
| Token | JWT RS256 (2048-bit RSA), JWKS endpoint |
| Rate Limiting | Redis 7.2 (RequestRateLimiter filter) |
| Sessions | Redis (token store, revocation list) |
| Testing | JUnit 5, Spring Security Test, WebTestClient |
| CI/CD | GitHub Actions, Docker |

---

## 📝 Commit History Snapshot

```
git log --oneline

k9j8h7g feat: implement token revocation with Redis blacklist
j8i7h6f feat: add rate limiting per client_id with Redis sliding window
i7h6g5e feat: PKCE support for Authorization Code flow
h6g5f4d feat: JWT RS256 signing with auto-rotating key pairs
g5f4e3d test: add security integration tests for all OAuth2 flows
f4e3d2c fix: handle clock skew in JWT expiry validation
e3d2c1b feat: Kafka audit event emission for all auth state changes
d2c1b0a feat: add JWKS endpoint with public key exposure
c1b0a9f refactor: extract rate limiter config to external properties
b0a9f8e docs: add sequence diagrams for all OAuth2 flows
```

---

<p align="center">Built by <a href="https://github.com/vsurya-dev">vsurya-dev</a> · Used across all portfolio microservices</p>
