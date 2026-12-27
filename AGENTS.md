# Instavest — AI coding agent instructions

## Mission and quality bar
- Build a **resume-worthy, technically defensible fintech/quant software product**, not a code-generation demo. Prioritize real functionality, correctness, reliability, measurable performance, architectural clarity and explanations useful in interviews.
- Write **idiomatic, readable, maintainable code with minimal justified complexity**. Favor simple algorithms/data structures and standard libraries; minimize duplication, needless abstractions, dependencies, boilerplate, and excessive line counts without sacrificing correctness. Never code-golf or obscure intent to save lines.
- Follow established project conventions. Implement the smallest cohesive vertical slice that meets the active acceptance criteria. Avoid premature microservices, optional infrastructure, unrelated redesigns or future milestone features.
- Production-style UI is required: responsive layouts, accessible semantics, consistent design system/tokens, purposeful charts/tables, correct financial/quant units, and loading/empty/error/success states. Keep UI behavior testable and do not overbuild visuals before working data paths.

## Token, time and tool efficiency
- Treat context, model usage and user review time as limited. **Read only the files necessary for the current task**: this AGENTS.md, current milestone, relevant PROGRESS.md section and relevant master-spec sections; use targeted search before opening long files. Read the full master spec when entering a new phase or resolving architectural decisions, not repeatedly after every trivial edit.
- First inspect existing code and tests; reuse patterns. Make a short implementation plan, then work incrementally. Avoid repeating explanations, dumping huge file contents, exploring unrelated folders or re-running unchanged expensive checks. Whenever working on a deliverable or task section use a new branch. Then make PRs and merge them into the /main branch. Right now we will just use feature branches and /main.
- Prefer focused file edits and focused tests during iteration; run the appropriate broader regression suite once before considering a milestone complete. Do not skip necessary tests to save tokens.
- No speculative tasks, gratuitous dependency upgrades, excessive comments, redundant documentation or giant rewrites. Ask clarifying questions only for consequential ambiguity; otherwise state a reasonable assumption and proceed.
- Responses to the owner: **brief summary, changed files, tests actually run and results, remaining risks, next small action**. Do not paste full files or verbose reasoning unless requested.
- Use low-cost/reasoning-light modes for straightforward edits when selectable; use deeper reasoning for mathematical correctness, architecture, concurrency, security and difficult failures. AGENTS.md itself cannot control account usage or model billing.

## Workflow and progress
- Check git status before editing. Work on one scoped milestone and keep the existing full project roadmap intact. Separate proposed designs from working code.
- Update PROGRESS.md **with every meaningful implementation commit or completed step**, noting the milestone, validated change, tests and next task; update deliverable acceptance checklists only on verification. Avoid adding progress noise for formatting-only changes.
- Prefer small, reviewable, logically complete commits. Never invent test results, latency numbers, throughput, savings, feature completion or benchmark claims. Get approval before material architecture/API/accounting/numerical/security changes.
- Public GitHub: **never** commit credentials, .env, real personal financial records, proprietary third-party assets, sensitive employer code/data or private PostgreSQL backups. Review staged changes for secrets. No push/deploy unless authorized.
- Work on two Windows clones with Community-compatible IntelliJ tooling (Ultimate optional), Java 21/Maven Wrapper, PowerShell-first instructions, pinned project dependencies and repo-relative paths. Git syncs commits, not running databases or uncommitted changes.

## Instavest-specific engineering
- Java 21/Spring Boot: use immutable request/response DTOs, clear transaction boundaries, BigDecimal for money, validated inputs, good SQL constraints and indexes based on queries, and deliberate idempotency/reconciliation for CSV imports.
- Python research/AI: typed functions, batch/vectorized data processing where beneficial, reproducibility and source attribution; separate ingestion/AI pipelines from transactional finance core. Prefer measured optimizations over clever complexity.
- Fintech credibility: auditability, import provenance, correct cost basis and accounting, failure recovery and reliable API contracts with QuantLab; do not substitute flashy UI for data correctness.
- UI: polished real-product personal finance experience, original cozy cat-inspired visual identity, accessible/responsive design, consistent tokens, dashboard hierarchy, meaningful loading/empty/error states, secure handling and clear data provenance.

## Additional repository boundaries
- Before edits: inspect git status; read INSTAVEST_MASTER_SPEC.md, PROGRESS.md, the relevant docs/deliverables/ milestone and the Windows setup guide. Plans are not implemented features.
- Work on one scoped task; propose approach, changed files and tests before implementation; seek approval for material architectural, API, financial or model assumptions.
- Use local-first finance accounting, Java BigDecimal, Spring Boot transactions, PostgreSQL/Flyway; exact schema, idempotent imports; QuantLab advanced models via versioned API.
- Java 21 + Maven Wrapper, React strict TypeScript when introduced, IntelliJ Community-compatible PowerShell workflow on Windows desktop and laptop.
- Public GitHub: commit synthetic/licensed fixtures only; never secrets, private bank/brokerage exports, employer materials, local database dumps or proprietary graphics. Keep services local.
- Run real relevant tests; record outcomes and gaps. Keep status docs accurate. The explicit user request to update these AGENTS.md files authorizes this documentation commit only.
