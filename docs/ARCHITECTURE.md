# Architecture overview

This page is the map for contributors: where code lives, which parts may import which, how a chat
request travels through the system, and what the database holds. It is meant to be readable in about
ten minutes. Setup, operations and design decisions live in their own documents — see
[Where things are decided](#where-things-are-decided) at the end.

PromptPrinter is a Next.js app backed by Supabase (Postgres with row-level security). A signed-in user
chats with an assistant that turns what they want into one finished, copy-ready prompt. The model call
runs on the server, either on the operator's key (a small free allowance, or unlimited for admins) or
on the user's own API key (BYOK). There are no payments and no paid plans; the old generation pipeline
is gone too. Both were removed on purpose and will not come back.

## Folder map

| Folder | What lives there | What does not |
| --- | --- | --- |
| `src/app/` | Routing only: pages, layouts and route handlers that mount code from elsewhere. `(marketing)` is public (including `(legal)`), `(app)` is for signed-in users, `(auth)` is login, signup and password reset, `api/` holds the route handlers, and `auth/callback` is a real URL segment. | Business logic. The one exception is `src/app/api/chat/`, see [Layer rules](#layer-rules). |
| `src/features/` | Vertical slices, one per product area: `auth`, `chat`, `marketing`, `projects`, `prompts`, `settings`. Each has `components/` and `lib/`; `chat`, `marketing` and `prompts` also have `hooks/`. | Code another feature needs — that belongs in `src/shared/`. Features never import each other. |
| `src/shell/` | The app frame around the signed-in pages: sidebar, mobile navigation, command palette, account menu (`components/`, `hooks/`, `lib/`). | Feature logic. The shell may mount features; features do not know the shell. |
| `src/server/` | Everything that must never reach the browser: model calls (`llm/`, `llm-retry.ts`, `llm-failover.ts`, `model-call.ts`), the free allowance (`free-trial.ts`), own-key handling (`byok.ts`), the system prompt (`system-prompt.ts`), security helpers (`security/`), project memory (`brain/`), terminal sign-in (`cli-login/`), mail (`mail/`), HTTP helpers (`http/`), Supabase server clients (`supabase/`) and observability (`observability/`). | Anything a browser component imports. Every file starts with `import "server-only"`. |
| `src/shared/` | Code usable from everywhere: UI primitives (`ui/`), brand (`brand/`), translations (`i18n/`), plain helpers (`lib/`), motion (`motion/`), React providers (`providers/`) and the browser Supabase client plus generated database types (`supabase/`). | Imports from any layer above it. `shared/` is the bottom layer and knows nobody. |
| `tests/guards/` | Repository-wide invariant tests: layer boundaries, route lists, cookie list, text contrast, file and function size, database grants, documentation links and more. | Tests for a single module — those live next to the module. |
| `e2e/` | Playwright browser tests against a local Supabase stack, with helpers in `e2e/support/`. `e2e/prod/` runs against the production build. | Unit tests; nothing here runs in the normal test command. |
| `cli/` | The terminal app: its own npm package with no dependencies (Node 22 or newer), its own tests in `cli/test/` and a contract with the server in `cli/contract/`. | Imports from `src/`; the root type check and lint leave it out. |
| `skill/` | The `/pp` agent skill (`skill/pp/`), its installer and tests. No longer developed. | New features. |
| `supabase/migrations/` | The database schema as numbered SQL files, applied in order: tables, row-level security, grants and hardened functions. | Hand-edited generated types — `src/shared/supabase/database.types.ts` is regenerated from the schema. |

A quick way to place a new file: if it touches a secret, it goes to `src/server/`; if it belongs to
exactly one feature, it goes to that feature; if two features need it, it goes to `src/shared/`.

## Layer rules

Imports only point one way:

```text
app/  ──►  features/  ──►  shared/
  │           │              ▲
  │        shell/ ───────────┘
  └──────►  server/ ─────────┘
```

In words:

- Nobody imports from `src/app/`. Routes are the top, not the base. Inside `src/app/`, files import
  each other with relative paths, never through `@/app/...`.
- Features do not import each other, and they do not import the shell. Code two features need moves
  to `src/shared/`.
- `src/shared/` imports nothing above it — only itself and outside packages.
- `src/server/` imports neither features nor the shell. The reverse is allowed: a feature may import
  from `src/server/` when a module needs both (for example the chat persistence in
  `src/features/chat/lib/chat-persistence.ts`).
- Server code never runs in the browser. Every file under `src/server/` starts with
  `import "server-only"`, which turns an accidental browser import into a build error.

These rules are not just documentation. [tests/guards/layer-boundaries.test.ts](../tests/guards/layer-boundaries.test.ts)
scans every import in `src/` and fails on a forbidden direction; the diagram above is the one in its
first comment. [tests/guards/server-only.test.ts](../tests/guards/server-only.test.ts) checks that every
server module carries the marker.

The one deliberate exception to "app is routing only" is `src/app/api/chat/`. Next to `route.ts` it
holds the steps of a chat turn (`gate.ts`, `allowance.ts`, `turn.ts`, `reply-stream.ts`), because a
chat turn has to combine the chat feature, the projects feature (project context) and `src/server/` —
and only `app/` may combine features. No feature could hold that code without importing another
feature.

## Path of a chat request

```text
Browser (src/features/chat/)
  hooks/use-chat-turn.ts     state machine of one turn
  hooks/run-chat-turn.ts     sends the request, reads the stream
        │  POST /api/chat
        ▼
src/app/api/chat/
  route.ts                   only the order of the steps
  gate.ts                    session, request body, attachments
  allowance.ts               free allowance, hourly limit, daily budget
  turn.ts                    system prompt, open the turn, model history
  reply-stream.ts            produce the reply, store it, stream it back
        │
        ▼
src/server/llm/              one file per provider, behind src/server/llm/index.ts
  + src/server/llm-retry.ts, src/server/llm-failover.ts
        │  server-sent events (SSE)
        ▼
Browser renders the reply as it arrives
```

Step by step:

1. In the browser, `src/features/chat/hooks/use-chat-turn.ts` holds the state of a turn (history,
   running request, error, retry, regenerate, edit, abort). `src/features/chat/hooks/run-chat-turn.ts`
   does the request itself: it posts to `/api/chat` and reads the event stream.
2. `src/app/api/chat/route.ts` is only the order of the steps; each step either returns a response
   (the route answers with it at once) or its value. `gate.ts` checks the session before the body is
   touched, then validates the transcript and any attachments.
3. `allowance.ts` decides who pays for the model call. It delegates to `src/server/model-call.ts`,
   the shared cost chain also used by the trial run and the project-memory analysis: the user's own
   key if they stored one, otherwise the free allowance (`src/server/free-trial.ts`, a few finished
   prompts per account) or an admin account, then an hourly rate limit
   (`src/server/security/rate-limit.ts`) and the server key's daily budget. Every exit after a
   reservation returns it, so a refused or failed turn costs the user nothing.
4. `turn.ts` builds what the model sees. The system prompt itself is `CHAT_SYSTEM_PROMPT` in
   `src/server/system-prompt.ts`; for a project chat, a compact project-context block is appended,
   and the user's optional "about me" text from their profile. Then the turn is opened in the
   database before the model is asked: `openTurn` in `src/features/chat/lib/chat-persistence.ts`
   writes the conversation and the question, so closing the tab mid-reply does not lose the question.
5. `reply-stream.ts` calls the model through `src/server/llm/` — the only place that talks to a
   provider. One file per provider (`zai.ts`, `gemini.ts`, `anthropic.ts`, `openai.ts`, `custom.ts`
   for a user-supplied OpenAI-compatible endpoint), with retries in `src/server/llm-retry.ts` and
   failover between the server providers in `src/server/llm-failover.ts`. Callers never touch a
   provider SDK directly.
6. The reply streams back as server-sent events. When it completes, `completeTurn` in
   `src/features/chat/lib/chat-persistence.ts` stores the assistant message; on a provider error the
   opened turn is rolled back instead, so the database and the screen stay in agreement.

## Data model

The schema is defined by the SQL files in `supabase/migrations/` and mirrored in the generated types
in `src/shared/supabase/database.types.ts`. The tables:

| Table | Holds |
| --- | --- |
| `profiles` | One row per account: display name, avatar, settings, "about me" text, the admin flag (`is_admin`). |
| `conversations`, `messages` | Chats and their turns. A conversation may belong to a project (`project_id`) and may record the saved prompt it started from (`source_prompt_id`). |
| `message_attachments` | Files attached to a message; the file itself sits in Supabase Storage, the row holds name, type, size and storage path. |
| `projects`, `project_files` | A user's projects (idea, context, instructions) and the files uploaded to them. |
| `project_brains` | The distilled project memory: facts analysed once from the project files or a public GitHub repository, then carried into every chat of that project. Written only by the server. |
| `saved_prompts`, `saved_prompt_versions` | Finished prompts the user saved, with their earlier versions. |
| `prompt_shares` | Share links for a saved prompt, addressed by a token. |
| `user_api_keys` | The user's own provider keys, encrypted. Written only through the server. |
| `cli_device_requests`, `cli_sessions` | Terminal sign-in: short-lived device-login requests, and the signed-in terminal sessions. Server-only. |
| `mfa_recovery_codes` | Hashed recovery codes for the second factor. |
| `security_events` | The security log: notable account events, written by the server. |

Leftovers from removed features are still in the schema and are marked as such in the code:
`billing_events` is the log the former payment provider's webhooks wrote, and `profiles` still carries
`plan` and the `subscription_*` columns. Nothing reads their values any more — every account is Free,
and an old row saying otherwise is treated as Free. `saved_prompts` was renamed from the old
generation pipeline's table, which is why some early migrations speak of `generations`.

Who may write what: the browser talks to Supabase directly with the user's own session (the client in
`src/shared/supabase/client.ts`), and row-level security plus explicit grants in the migrations decide
what that session may read and write — in practice, only its own rows. The service-role client in
`src/server/supabase/admin.ts` bypasses row-level security and exists only on the server; it is used
for the few things a user session must not do itself, such as writing `project_brains`, the terminal
sign-in tables, `security_events` and account deletion.

## Where to test what

- **Unit tests** live next to their code: `name.ts` and `name.test.ts`, running in Node.
- **Component tests** are `name.test.tsx` next to the component and run in jsdom with Testing Library.
- **Guards** — rules for the whole repository — are tests in `tests/guards/`. A failing guard usually
  says what to do. A new safeguard counts only once breaking it makes a test fail.
- **Browser tests** are Playwright specs in `e2e/`. They need Docker and the local Supabase stack;
  [docs/SETUP.md](SETUP.md#end-to-end-tests) explains how to run them and what they deliberately do
  not check.
- **The terminal app** in `cli/` is a separate package with its own tests (`node --test`). If you
  change a server file listed in `cli/contract/pins.json`, the root tests fail on purpose until the
  change is carried over to `cli/`.

Which command runs which:

```bash
npm run test        # unit tests, component tests and guards (Vitest)
npm run test:e2e    # browser tests (Playwright, needs the local Supabase stack)
cd cli && npm test  # terminal app tests
```

Before a pull request, the full chain has to pass — see
[Checks in CONTRIBUTING.md](../CONTRIBUTING.md#checks). Type check, lint and the unit tests need no
database and no API key.

## Where things are decided

This page describes the shape of the code. The decisions behind it, and the rules that are easy to
miss when changing it, live elsewhere and are not repeated here:

- [docs/SETUP.md](SETUP.md) — setup, self-hosting, environment variables, operations, limits, and
  why some things are the way they are (for example, why there are no embeddings).
- [docs/DESIGN.md](DESIGN.md) — the design system: colour tokens, typography, motion. It is in
  German.
- [docs/DOCKER.md](DOCKER.md) — running the app with Docker, in development and production.
- The ["Rules that are easy to miss" table in CONTRIBUTING.md](../CONTRIBUTING.md#rules-that-are-easy-to-miss)
  — the checklist for changes that have a second place to update: translations, route lists, cookies,
  environment variables, migrations, and more.
- [CLAUDE.md](../CLAUDE.md) — the maintainer's project rules for working with a coding agent, in
  German. Its rules for branches, merging and releases are written for the maintainer; for
  contributions, [CONTRIBUTING.md](../CONTRIBUTING.md) counts.

Most code comments are in German, because that is how the project grew. The documentation for users
and contributors, including this page, is in English.
