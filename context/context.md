# Context — learn_java workspace

> Last updated: 2026-04-09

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

## Project Directory
```
projects/   ← Tất cả project mới tạo ra đều để vào đây
            ← Đã thêm vào .gitignore (không track VCS)
```

## Conventions
- **Mọi project mới tạo ra → `./projects/<project-name>/`** (không để ở root)
- Mọi kiến thức lý thuyết → skill files, KHÔNG ghi vào memory
- memory.md chỉ ghi: project context, decisions, bugs, ongoing tasks
