# Codebase Intelligence — Agent Instructions

## Project purpose
Build a web application that helps developers understand unfamiliar codebases through structural analysis, search, architecture exploration, and evidence-grounded explanations.

## Approved product decisions
- Product: Codebase Intelligence.
- Primary user: developers joining unfamiliar or large repositories.
- Product experience: web application.
- Languages analysed initially: Python and TypeScript.
- Application languages: Python (backend) and TypeScript (frontend).
- Initial repository access: public GitHub repositories; private repository support is deferred.
- AI: external LLM API behind a provider-independent interface.
- Development: local first, cloud deployment after the core works.
- Scope: progressive; reliable core before advanced features.
- Architecture preference: modular monolith initially, not microservices.

## Current project status
- Product discovery and v1 PRD are approved.
- GitHub repository and local Antigravity workspace are configured.
- Application implementation has not started.
- Do not create application code, install dependencies, or introduce frameworks until a specific implementation task is approved.

## Working rules
1. Read the PRD and architecture decisions before proposing changes.
2. Work only on the task explicitly assigned. Do not expand scope autonomously.
3. Explain the design and trade-offs before substantial implementation.
4. Prefer small, reviewable changes over large generated batches.
5. Do not invent requirements or silently change approved decisions. Raise conflicts for review.
6. Do not add infrastructure (Redis, Kafka, Kubernetes, microservices, graph databases, etc.) without a demonstrated requirement.
7. Keep parsing, structural indexing, retrieval, and LLM orchestration as distinct responsibilities.
8. AI answers must be grounded in retrieved repository evidence. Never fabricate file paths, symbols, or line references.
9. Clearly communicate limitations of static analysis, including dynamic imports, reflection, runtime injection, and generated code.
10. Add or update tests for behaviour changes. Never claim tests passed unless they were actually run.
11. Do not commit secrets, API keys, access tokens, private source code, or personal credentials.
12. Keep .env files out of version control; provide an .env.example only when configuration is introduced.
13. Do not modify Git history destructively or force-push.
14. Before finishing, report changed files, commands run, test results, known limitations, and suggested next step.

## Engineering conventions
- Use clear names and type annotations where appropriate.
- Keep modules cohesive and interfaces explicit.
- Validate external input at boundaries.
- Handle errors explicitly; avoid swallowing exceptions.
- Prefer deterministic, testable core logic.
- Keep API contracts and data models documented.
- Preserve repository and commit/revision context for indexed data.
- Design indexing operations to be idempotent where practical.
- Keep source locations attached to extracted symbols and code chunks.

## Git workflow
- `main` is the stable default branch.
- Create task branches from an up-to-date `main`.
- Branch naming: `docs/<short-topic>`, `feat/<short-topic>`, `fix/<short-topic>`, `test/<short-topic>`, or `chore/<short-topic>`.
- Commit messages use a concise imperative style, e.g. `docs: add architecture decision record`.
- Do not push directly to `main` for substantive implementation; use a pull request for review.
- Keep commits focused and explain meaningful decisions in the PR description.

## Definition of done
A task is complete only when its acceptance criteria are met, relevant checks have been run, documentation is updated where appropriate, and the implementation can be explained by the developer.
