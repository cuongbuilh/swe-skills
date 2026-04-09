# Memory — Session Delta Log

> Chỉ ghi những gì CHƯA có trong skill files:
> project context · decisions · bugs · configs · ongoing tasks
>
> Kiến thức lý thuyết (Java, Distributed Systems, Security...) → `.agent/skills/`

---

## Active Projects

### scalar-registry
- **Path:** `d:\ai-workspace\learn_java\scalar-registry\`
- **Stack:** Docker image `scalarapi/api-reference:latest`
- **Port:** `8088` (container internal: `8080`)
- **Specs:** `docs/*.yaml` → auto-picked up by Scalar
- **Config:** `API_REFERENCE_CONFIG` env var (JSON string trong `docker-compose.yml`)
- **Health:** `GET /health` → 200 OK
- **Cmd:** `docker compose up -d` / `docker compose down`

**Config options learned:**
```
showDeveloperTools: "always" | "localhost" | "never"
showToolbar:        "always" | "localhost" | "never"
theme:              "default" | "purple" | "blue" | ...
layout:             "modern" | "classic"
operationTitleSource: "summary" | "path"
documentDownloadType: "both" | "json" | "yaml" | "none"
hideClientButton, hideModels, hideSearch, hideDarkModeToggle: bool
withDefaultFonts, defaultOpenFirstTag, persistAuth: bool
metaData.title:     custom page title
favicon:            URL to favicon
forceDarkModeState: "light" | "dark"
agent.disabled, mcp.disabled: bool
```

**⚠️ JSON rules trong YAML `|` block:**
- KHÔNG dùng trailing comma (`,` sau field cuối cùng trong object/array)
- Valid JSON: `"disabled": true` (không có dấu `,` sau)

---

## Decisions Log

| Date | Decision | Reason |
|------|----------|--------|
| 2026-04-05 | Scalar qua Docker thay vì tự build UI | Official image `scalarapi/api-reference` đủ tính năng, zero maintenance |
| 2026-04-05 | Config inline trong `docker-compose.yml` dùng YAML `\|` block | Readable, không cần file riêng |
| 2026-04-05 | OpenAPI specs để trong `docs/*.yaml` | Scalar auto-scan directory, drop file là xong |

---

## Memory Rules (cho AI)

```
KHÔNG ghi vào đây:
  ✗ Lý thuyết Java, Spring, Distributed Systems
  ✗ Design patterns, algorithms
  ✗ Nội dung đã có trong .agent/skills/*.md

CÓ ghi vào đây:
  ✓ Port, path, config của project đang chạy
  ✓ Quyết định kỹ thuật + lý do
  ✓ Bug kỳ lạ + cách fix
  ✓ Task đang dở chưa xong
  ✓ Kiến thức tool/platform mới chưa có skill file
```

---

## Session Log (tóm gọn)

| Session | Date | What |
|---------|------|------|
| 16 | 2026-04-09 | Tổng hợp CV → `swe-20260409.md` từ `cv_draft.md` |
| 15 | 2026-04-04 | Scalar Registry: build + run Docker, cấu hình API_REFERENCE_CONFIG |
| 14 | 2026-04-04 | Distributed Systems Patterns → `distributed_systems_patterns.md` |
| 13 | 2026-04-04 | Infrastructure Deep Dive → `infrastructure_deep_dive.md` |
| 12 | 2026-04-04 | SKILL.md v2→v3, build-system + feature-dev workflow upgrade |
| 11 | 2026-04-04 | Unit Testing → `unit_testing_best_practices.md` |
| 10 | 2026-04-04 | DSA → `dsa_algorithms.md` |
| 9  | 2026-04-04 | Programming Principles + GoF → `programming_principles_patterns.md` |
| 8  | 2026-04-04 | SonarQube → `sonarqube_compliance.md` |
| 7  | 2026-04-04 | /feature-dev workflow |
| 6  | 2026-04-04 | /build-system workflow |
| 5  | 2026-04-04 | Java Official + Spring Curriculum + Curity Security → 3 skill files |
| 4  | 2026-04-04 | Spring Boot 25 Best Practices → `springboot_best_practices.md` |
| 3  | 2026-04-04 | antigravity-awesome-skills → `awesome_skills_patterns.md` |
| 2  | 2026-04-04 | ByteByteGo → `bytebytego_system_design.md` |
| 1  | 2026-04-03 | @anonystick → 5 core skill files |
