# V00 — Instavest project foundation

**State:** PLANNED. This document is the first deliverable specification; application scaffolding and tests have not been run. Consult INSTAVEST_MASTER_SPEC.md for full scope and later milestones.

## Objective
Create a minimal Spring Boot modular-monolith backend, React/TypeScript frontend, local PostgreSQL via Docker Compose, Flyway Community migrations and deterministic synthetic seed data. No financial or AI feature suite yet.

## Constraints
- Windows desktop and laptop, same GitHub account, different Microsoft accounts acceptable.
- IntelliJ Community-compatible implementation; Ultimate-only functionality is optional.
- Java 21, Windows Maven Wrapper (mvnw.cmd), pinned supported dependency versions when scaffolded.
- Public GitHub: no personal financial exports, secrets, employer materials, backups or unlicensed assets.
- Docker database binds localhost, named volumes per machine; migrations and synthetic seed scripts in Git, not actual database rows. Finance should use BigDecimal.

## Work breakdown
- [ ] Inspect both Windows environments and repository; check tool versions before choosing framework/plugin versions.
- [ ] Propose exact module/package architecture and first tests; request approval for material design decisions.
- [ ] Scaffold minimal project and build/test wrappers.
- [ ] Implement minimal local health endpoint and automated smoke test.
- [ ] Configure pinned PostgreSQL Docker Compose, Flyway migration and deterministic synthetic seeds; verify local restart and schema history.
- [ ] Write and execute PowerShell build/run/test commands in README.
- [ ] Run tests locally and reproduce on the other Windows PC.
- [ ] Create GitHub Actions build verification once local tests pass.
- [ ] Update PROGRESS.md and any architectural decision record with actual observed results.

## Acceptance criteria
- [ ] Clean clone builds/test-runs on Windows using IntelliJ Community-compatible tooling.
- [ ] API health responds on local port and relevant tests pass.
- [ ] Project docs describe only verified commands and versions.
- [ ] Schema migrations/seed data reconstruct same demo state independently on both PCs.
- [ ] Public repository contains no private data or secrets.

## Learning objectives
Maven/Java module ownership, Spring Boot startup, dependency boundaries, test strategy, local environment consistency, Git/CI and debugging. Additional: PostgreSQL constraints, Flyway lifecycle, Docker volumes and frontend/API integration.

## Initial Codex task
Read AGENTS.md, INSTAVEST_MASTER_SPEC.md, PROGRESS.md, docs/setup/WINDOWS_DEVELOPMENT.md, and this document. Inspect Git status and available Windows tools. Propose the smallest V00 implementation plan, specific files, dependencies, tests and risks. Do not expand to later Q/V milestones without approval.
