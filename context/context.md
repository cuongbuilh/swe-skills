# Context — learn_java workspace

> Last updated: 2026-04-05

## Workspace
```
d:\ai-workspace\learn_java\
```

## Tech Stack
```
Backend:     Java 21, Spring Boot 3.x
Database:    MySQL (InnoDB), PostgreSQL, Redis
Messaging:   Kafka, RabbitMQ
DevOps:      Docker, Kubernetes, Nginx, Helm
Auth:        JWT (RS256), OAuth2, Spring Security
Monitoring:  Prometheus, Grafana, OpenTelemetry
```

## Agent System
```
.agent/skills/SKILL.md      ← Master index + SKILL ROUTER (đọc đầu tiên)
.agent/skills/*.md          ← 18 skill files chi tiết (đọc khi cần)
.agent/workflows/           ← /build-system | /feature-dev
docs/memory.md              ← Session delta (project-specific only)
context/context.md          ← This file
```

## Active Projects
| Project | Path | Notes |
|---------|------|-------|
| scalar-registry | `scalar-registry/` | Scalar Docker, port 8088 |

## Conventions
- Mọi kiến thức lý thuyết → skill files, KHÔNG ghi vào memory
- memory.md chỉ ghi: project context, decisions, bugs, ongoing tasks
