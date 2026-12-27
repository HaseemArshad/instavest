# Instavest

Local-first personal finance, portfolio analytics and financial research web application (planned Spring Boot/React/PostgreSQL/Python architecture). 

**Status:** Documentation/bootstrap only. No runnable application or passing tests claimed. The full feature roadmap remains intact; phase gates define completion, not calendar promises.

## Start here

- [Master product and architecture specification](INSTAVEST_MASTER_SPEC.md)
- [AI agent instructions](AGENTS.md)
- [Current progress](PROGRESS.md)
- [Windows desktop/laptop setup](docs/setup/WINDOWS_DEVELOPMENT.md)
- [V00 foundation milestone](docs/deliverables/V00-project-foundation.md)
- [Public repository safety](docs/PUBLIC_REPOSITORY_SAFETY.md)
- [Architecture decision records](docs/decisions/README.md)

## Environment

Two Windows devices with separate local clones and the same GitHub account. Build/run workflows remain **IntelliJ Community-compatible**, despite optional Ultimate access. Code and migrations sync through Git; local running containers, databases and uncommitted edits do not. See Windows setup guide.

## Design ownership

Instavest owns finance/accounting records, imports, market/news pipelines, application UI and optional grounded AI. QuantLab provides separately versioned quantitative calculations when available.

## Public repository policy

Use synthetic demo content only. Never commit personal financial exports, credentials, employer material, proprietary assets or database dumps. No paid cloud services required to build an MVP.

## Implementation

Implementation is intentionally deferred to `V00` in Codex after inspecting the first Windows development device. Do not assume commands work until tested and documented. The master specification is the living architectural source of truth.
