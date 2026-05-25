# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server (Next.js + Turbopack) at http://localhost:3000
npm run setup        # Install deps + generate Prisma client + run migrations
npm test             # Run all tests with Vitest
npm run db:reset     # Reset the SQLite database and re-run migrations
npx prisma generate  # Regenerate Prisma client after schema changes
npx prisma migrate dev --name <name>  # Create and apply a new migration
```

Run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

## Architecture

UIGen is a Next.js 15 App Router app where Claude generates React components into a **virtual (in-memory) file system** that renders live in an iframe.

### Request flow

1. User types a prompt → `ChatInterface` → `chat-context.tsx` calls `useAIChat()` (Vercel AI SDK)
2. POST `/api/chat` streams back a response using `streamText()` with two tools:
   - `str_replace_editor` — create/view/edit files (view, create, str_replace, insert commands)
   - `file_manager` — rename/delete files
3. Tool calls are intercepted by `file-system-context.tsx` which updates the in-memory `VirtualFileSystem`
4. `PreviewFrame` re-renders the iframe whenever the file system changes, transforming JSX via Babel Standalone
5. On finish, if the user is authenticated, the project (messages + serialized FS) is saved to SQLite via Prisma

### Key abstractions

**`src/lib/file-system.ts`** — `VirtualFileSystem` class backed by a `Map`. No disk I/O. All files live under a virtual `/` root. Serialize/deserialize methods convert to/from JSON for DB persistence.

**`src/lib/provider.ts`** — `getLanguageModel()` returns either a real `@ai-sdk/anthropic` model (`claude-haiku-4-5` by default) or `MockLanguageModel` (LanguageModelV1 shim with canned multi-step responses). Falls back to mock if `ANTHROPIC_API_KEY` is missing or is still the placeholder value.

**`src/lib/prompts/generation.tsx`** — System prompt sent to Claude. Key constraints: every project needs `/App.jsx` as its entry point; use `@/` import alias for local files; Tailwind CSS for styling; keep responses brief.

**`src/lib/contexts/`** — Two React contexts:
- `chat-context.tsx`: wraps Vercel AI SDK, manages messages/status, tracks anonymous usage limits
- `file-system-context.tsx`: owns the `VirtualFileSystem` instance, handles tool call responses, auto-selects the active file

**`src/app/main-content.tsx`** — Three-panel layout: Chat (35%) | Preview/Code tabs (65%). Code view splits into FileTree (30%) + Monaco editor (70%).

**`src/lib/auth.ts`** — JWT sessions via `jose`, stored in httpOnly cookies (7-day TTL). Server actions in `src/actions/` handle sign-up/in/out and project CRUD.

### Data model (SQLite via Prisma)

- `User`: email + bcrypt password
- `Project`: belongs to optional User; stores `messages` (JSON) and `data` (serialized VirtualFileSystem JSON); cascade deletes with user

Prisma client is generated to `src/generated/prisma` (not the default location).

### Entry point resolution for preview

`PreviewFrame` looks for the component entry point in this order: `/App.jsx` → `/App.tsx` → `/index.jsx` → `/index.tsx`.

## Important

Do not run `npm audit fix`. Dependencies are pinned to specific versions that work together. The vulnerability warnings are cosmetic for this local-only project, and `audit fix` can bump packages past compatible versions and break the app.

## Environment

- `ANTHROPIC_API_KEY` — required for real generation; app falls back to mock provider if absent
- `JWT_SECRET` — session signing key; defaults to a hardcoded dev secret if not set
