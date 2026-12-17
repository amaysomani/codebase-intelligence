# Codebase Intelligence

**Understand unfamiliar codebases. Navigate them with confidence.**

Codebase Intelligence is a developer intelligence platform designed to help engineers build an accurate mental model of unfamiliar software repositories.

## Product direction

A developer connects a public GitHub repository. The platform analyses its structure, builds a searchable index, presents repository relationships, and answers implementation questions with verifiable source references.

## Initial scope

- Web application.
- Python and TypeScript repository analysis.
- Python + FastAPI backend.
- React + TypeScript frontend.
- Tree-sitter-based parsing, with language-specific analysis where useful.
- MongoDB as the initial data store candidate.
- External LLM API behind a provider-independent interface.
- Progressive delivery: reliable structural analysis and evidence-grounded search before advanced features.

## Status

Product discovery and the v1 product/architecture baseline are complete. Implementation has not started.

See [AGENTS.md](./AGENTS.md) for project constraints and engineering workflow. Detailed PRD and architecture documents will be added after the next design review.

## Guiding principle

**Build a reliable understanding of the codebase before building intelligence on top of it.**
