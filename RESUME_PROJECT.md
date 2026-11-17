# Sentinel — AI Quality Engineering Platform

## Resume entry

**Sentinel | AI Quality Engineering Platform**  
*Next.js 16, TypeScript, React, Supabase, PostgreSQL, Drizzle ORM, Inngest, LangGraph, Gemini, E2B, GitHub API*

- Built a multi-tenant AI QA platform that converts testing instructions into durable, reviewable test workflows with organization, project, repository, and run-level authorization.
- Implemented Supabase authentication with email/password and Google OAuth, protected routes, organization onboarding, role-based access control, collaborator invitations, and join-request approval flows.
- Designed a PostgreSQL persistence layer with Drizzle ORM, bounded queries, pagination, idempotent test-run intake, transactional outbox events, retry-aware attempts, and explicit `needs_review` outcomes.
- Orchestrated multi-agent test generation with Inngest and LangGraph, including repository analysis, sandbox execution through E2B, parallel API/E2E/unit test agents, quality gates, reviewer feedback loops, human approval, and GitHub pull-request creation.
- Added safety controls for untrusted repositories: command policies, path/write allowlists, secret redaction, test-quality checks, guardrail diff filtering, platform re-verification, and human-in-the-loop approval before pull requests.
- Delivered a responsive dashboard with organization switching, project and run management, mobile navigation, streaming/Suspense boundaries, lazy-loaded motion, accessibility-aware UI, and SEO metadata.
- Added automated quality gates with ESLint, TypeScript checks, Vitest tests, Conventional Commits, Husky hooks, and production build validation.

## Short version

Built **Sentinel**, a multi-tenant AI QA platform using Next.js, TypeScript, Supabase/PostgreSQL, Drizzle, Inngest, LangGraph, and E2B. Implemented organization-based authorization, durable idempotent test-run workflows, multi-agent test generation, repository safety guardrails, human approval before GitHub PR creation, and a responsive production dashboard.

## Skills demonstrated

- Full-stack TypeScript and Next.js App Router
- Supabase Auth, PostgreSQL, RLS, and server-side authorization
- Drizzle ORM and database schema design
- CQRS-style service/repository separation
- Durable workflows, retries, outbox events, and idempotency
- LangGraph multi-agent orchestration
- E2B sandboxed execution
- GitHub API and pull-request automation
- Input validation, SSRF protection, secret redaction, and prompt-injection defenses
- React responsive UI, Suspense streaming, accessibility, and SEO
- Automated testing, linting, type checking, and CI-oriented Git hooks

## Interview note

The browser-execution and evidence pipeline is intentionally treated as incomplete unless deterministic assertions, required evidence, and durable result persistence succeed. Do not describe an AI-generated test as passed without that verification.
