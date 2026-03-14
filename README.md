# RevPay — Eureka Server (Service Discovery)

> Centralized service registry for the RevPay microservices ecosystem. All services register here and discover each other by name instead of hardcoded IP addresses.

---

## Overview

The Eureka Server is the **service discovery backbone** of RevPay. Built on Netflix Eureka via Spring Cloud, it maintains a live registry of every running microservice instance. When one service needs to call another, it queries Eureka for the target's current address — enabling dynamic routing, load balancing, and zero-downtime deployments.

| Property | Value |
|---|---|
| **Service Name** | `eureka-server` |
| **Port** | `8761` |
| **Framework** | Spring Boot 3.2.5 + Spring Cloud Netflix Eureka |
| **Java Version** | 17 |
| **Dashboard** | `http://localhost:8761` |

---

## Architecture Role

```
All Microservices
      │
      │ register on startup
      ▼
 ┌─────────────┐
 │ Eureka      │  ◄── API Gateway queries for lb://service-name resolution
 │ Server      │
 │ :8761       │  ◄── Services heartbeat every 5s
 └─────────────┘
```

Every service in RevPay:
1. **Registers** itself with Eureka on startup (sends instance info, IP, port, health URL)
2. **Heartbeats** every 5 seconds to confirm it's alive
3. **Queries** Eureka via `lb://service-name` URIs for inter-service calls

---

## Getting Started

### Prerequisites
- Java 17+
- Docker (recommended)

### Run with Docker
```bash
docker build -t revpay-eureka .
docker run -p 8761:8761 \
  -e EUREKA_USERNAME=admin \
  -e EUREKA_PASSWORD=admin \
  revpay-eureka
```

### Run Locally
```bash
./mvnw spring-boot:run
```

### Access the Dashboard
```
http://localhost:8761
Credentials: admin / admin
```

---

## Configuration

| Environment Variable | Default | Description |
|---|---|---|
| `EUREKA_USERNAME` | `admin` | Basic auth username for dashboard |
| `EUREKA_PASSWORD` | `admin` | Basic auth password for dashboard |

### Key Settings (`application.properties`)
```properties
server.port=8761
eureka.client.register-with-eureka=false   # Server doesn't register itself
eureka.client.fetch-registry=false          # Server doesn't fetch its own registry
eureka.server.enable-self-preservation=false # Disable for local dev
```

---

## Security

- Dashboard protected with HTTP Basic Authentication
- All service registrations require valid credentials via the Eureka URL:
  `http://admin:admin@eureka-server:8761/eureka/`
- In production, replace default credentials via environment variables

---

## Health & Monitoring

| Endpoint | Description |
|---|---|
| `GET /actuator/health` | Service health status |
| `GET /eureka/apps` | All registered service instances (XML) |
| `GET /` | Visual dashboard with live instance list |

---

## Docker Compose Integration

```yaml
eureka-server:
  build: ./eureka-server
  ports:
    - "8761:8761"
  environment:
    EUREKA_USERNAME: admin
    EUREKA_PASSWORD: admin
  healthcheck:
    test: ["CMD", "wget", "-q", "--spider", "http://localhost:8761/actuator/health"]
    interval: 10s
    retries: 10
```

All other services use `depends_on: eureka-server` and include:
```properties
eureka.client.service-url.defaultZone=http://admin:admin@eureka-server:8761/eureka/
```

---

## Dependencies

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

---

## Project Structure

```
eureka-server/
├── src/main/java/com/revpay/eurekaserver/
│   └── EurekaServerApplication.java
├── src/main/resources/
│   └── application.properties
├── Dockerfile
└── pom.xml
```

---

## Related Services

All RevPay microservices depend on this service being healthy before starting. See the main [RevPay Microservices](https://github.com/Conginzant-Java-FSE/RevPay-Frontend) repository for the full system architecture.
