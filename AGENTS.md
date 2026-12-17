# Storyboard Automation v4 — Vercel

Cloud and local operator adapters share content workers. Keep their storage, scheduling and locking boundaries distinct; see the KOS handoff for current release scope.

## Canonical context

- KOS router: `D:\Ranz Knowledge OS\AGENTS.md`
- Project context: `D:\Ranz Knowledge OS\02 - Projects\Active\Storyboard Automation v4\PROJECT-CONTEXT.md`
- Current handoff: `D:\Ranz Knowledge OS\02 - Projects\Active\Storyboard Automation v4\handoff.md`

Read and follow these authorities before work, including their Graphify, coding checks, handoff and permission rules. KOS owns notes and decisions; this repository owns code. If KOS is unavailable, report the continuity gap and follow repository guidance; this does not grant publishing or deployment permission.

## Task-specific contracts

Before editing the affected area, read the matching sections of [docs/agent-reference.md](docs/agent-reference.md):

- Pipeline, agent prompts, validation, persistence, schemas or Airtable mappings: **Hard rules**, **Conventions**, **Layout**, and **Relationship to the n8n workspace**.
- Agent prompts, creative/evidence guidance, script review, shared validation or storyboard conversion: **Owner-authorized creative and evidence updates**, **Phase 3 editorial acceptance**, **Vercel migration V1–V2 contracts**, and **Audit handoff and opening-state corrections** also apply to local operator execution in this repository.
- Cloud execution, creation jobs, audits, review or exports: **Vercel cloud execution**, **Owner-authorized creative and evidence updates**, **Phase 3 editorial acceptance**, all **Vercel migration** sections, and **Audit handoff and opening-state corrections**.
- Architecture or new agents: **What this repo is** and **Layout**, including the system/prompt/index naming convention.
- Configuration: **Runtime configuration**, then `src/config.js` and `.env.example`; source owns defaults.

## Always preserve

- Keep original `src/agents/*/system.js` prompt text unchanged unless the user explicitly authorizes edits. Preserve the documented owner-authorized adaptations and exceptions; see **Hard rules** before synchronizing prompts. The runtime agents use Gemini; Codex use does not imply an OpenAI migration.
- Keep shared script/storyboard workers, project ownership, explicit human approval, source narration/timing, validation gates, idempotency, locks, cooldowns and retry checkpoints. Never mark invalid or unreviewed content complete or bulk rewrite legacy records.
- Keep provider work outside storage transactions. Cloud mode must use injected database stores and durable Workflows, never local JSON stores, memory queues or in-process scheduling.
- Airtable record IDs differ from custom project keys. Preserve the identity/BOM translation in `AirtableClient` and verify the base schema before changing field mappings.
- Never print credentials or inspect environment backups. Limit searches to relevant source/tests; exclude `.history/`, `.superpowers/`, dependencies and generated output. Preserve existing user changes.

## Commands

- `npm start` — builds the React dashboard when Vite is installed, then starts Express (`GET /health` and authenticated dashboard APIs), port from `PORT` (default 3000). Deployments without build dependencies must include prebuilt `dist/`.
- `npm run dev` — backend with `--watch`; run `npm run dev:ui` in a second terminal for Vite hot reload on port 5173, proxying `/api` to Express.
- `npm run build` — build React and the Nitro/Vercel backend plus durable Workflow handlers. `npm run build:ui` builds only React into `dist/` for the local Express server.
- `npm run test:ui` — build and run browser workflow tests with mocked external services; install Chromium with `npx playwright install chromium` first. `npm run test:all` runs both suites.
- `npm run pipeline` — one-shot run with the sample form in `src/runPipeline.js`.
- `npm run storyboard` — one-shot storyboard poll (`src/runStoryboard.js`); schedule with cron.
- `npm run recover-ideas [-- N]` — one-shot recovery (`src/runIdeaRecovery.js`): Ideas rows stuck in `Idea Status` = Draft **or blank** (script generation previously failed) are rebuilt into concepts (`unflattenIdea`), run through the Script Agent, and flipped to `Script Generated`. Default limit 50 per run.
- `npm test` — `node --test "tests/**/*.test.js"` (unit and local HTTP integration tests; external Gemini/Airtable/Telegram calls are mocked). Note: the glob is deliberate — on current Node (verified v24) a bare directory (`node --test tests/`) is treated as a module path and fails. Syntax check: `node --check <file>`.

ESM project (`"type": "module"`, Node 20.19+ or 22.12+). Vite builds the React frontend; backend agents remain plain Node ESM.

## Safe verification

- When dependencies need installation and a lockfile exists, use `npm ci`. Validate code changes with focused tests first, then the relevant suite.

- Run from the repository root; use `npm.cmd` if PowerShell blocks npm.ps1. `npm test` runs mocked backend tests; `node --test "tests/**/*.test.js"` is the direct equivalent. For browser flows use `npm run test:ui`; it starts isolated mocked servers on ports 3107 and 5175, so run the two checkouts' browser suites separately.
- `npm run build` builds React plus Nitro/Vercel handlers; `npm run test:vercel` also checks emitted routing. Neither command deploys.
- `npm start`, `npm run dev`, pipeline/storyboard/recovery commands, migration scripts and configured schedulers can call providers, write records, send Telegram messages or process persisted work. Run only when those effects are authorized; never use them as routine smoke tests.
- Use fake services and isolated state. Report pre-existing failures and skipped checks separately; mocked tests do not verify live providers, production data or deployment health.
- Preserve shared project rules for Claude users when changing `CLAUDE.md`; Codex does not require Claude-specific hooks or settings.
