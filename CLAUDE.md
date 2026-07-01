# CLAUDE.md — project memory template

> Copy this to your repo root and edit it. Claude Code reads it automatically at the
> start of every session, so this context follows the repo instead of living in your head.
> Delete the comments (`>`) once you've filled it in. 15 good lines beats 15 re-explanations.

## Project
- **What this is:** <one line — e.g. "Next.js + Supabase SaaS for X">
- **Stack:** <language, framework, package manager — e.g. TypeScript, Next 15, pnpm>
- **Run it:** <dev/build/test commands — e.g. `pnpm dev`, `pnpm test`, `pnpm build`>

## Conventions (how we write code here)
- <e.g. Functional components, no default exports>
- <e.g. Prefer server components; client only when needed>
- <e.g. Errors: never swallow — surface with context>
- Match the surrounding file's style; don't reformat untouched code.

## Rules (non-negotiable)
- **Always** run tests before saying a task is done.
- **Never** touch: <folders/files that are off-limits — e.g. `/infra`, `*.generated.ts`>
- **Never** commit secrets; env vars live in `.env` (gitignored).
- Ask before: destructive migrations, force-push, deleting data.

## Where things live
- <e.g. UI: `src/components` · API: `src/app/api` · DB schema: `prisma/schema.prisma`>

## Gotchas
- <the thing that always trips people up — e.g. "auth is mocked in dev; real tokens only in staging">
