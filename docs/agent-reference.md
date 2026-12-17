# Task-specific contributor reference

Read only the sections required by the task, as routed from [AGENTS.md](../AGENTS.md). These repository contracts remain mandatory for affected work. Current progress belongs in the KOS handoff; runtime defaults belong in source configuration and `.env.example`.

## What this repo is

A **dashboard-controlled Node.js content production system** based on the n8n workflow **"Video Script Generation Flow Agentic v4"** (`Zl1MpttLGWdWFqRU`). It preserves the original NicheForm pipeline while adding explicit Airtable project management, project-bound idea generation, sequential script runs, progress/retry APIs, and weekly scheduling.

Pipeline (see `src/pipeline.js`):

```
Operator CLI pipeline (the implicit-project POST /niche endpoint is retired)
  -> Save Project (Airtable)
  -> Trend Scout (yt-dlp search metadata, optional)
  -> Research Agent (Gemini)
  -> Idea Agent -> N ranked concepts (Gemini, structured)
  -> per concept: Save Idea (upsert) -> Script Agent -> Script Validation Agent -> Save Script (Airtable)
  -> Telegram "scripts generated" alert
```

The Storyboard Agent (the workflow's Schedule-trigger branch) is ported in `src/storyboardPipeline.js`: it polls Scripts with `{status} = 'Approved'` (approved in Airtable or the dashboard), resolves the Project (niche/platform/character+style references), generates the storyboard, upserts into the **"Storyboard"** table (keyed on `storyboard_id` = the script's `video_id`), and flips the script to `Story Generated`. Script lifecycle: `Draft -> Approved (manual) -> Story Generated`. Run via `npm run storyboard` (one-shot, cron it — n8n polled every 15 min) or set `STORYBOARD_POLL_MS` for an in-process interval in the server.

## Layout

The React frontend lives in `client/src/`; generated `dist/` assets are served by Express and are gitignored.

```
src/
  config.js            env-backed config (dotenv)
  index.js             server entry; starts dashboard, weekly scheduler, and optional storyboard poll
  app.js               testable Express app and authenticated dashboard APIs
  runPipeline.js       standalone one-shot runner
  pipeline.js          orchestrator — per-concept loop (see Hard rules below)
  ideaGeneration.js    project-bound Research -> Idea persistence
  scriptWorker.js      authoritative idempotent one-idea -> one-script worker
  http/                authentication, Zod body validation, throttling, bounded task queue
  runs/                pipeline run state and idea/script run controllers
  schedules/           durable weekly schedule store and due-checker
  schemas.js           zod schemas (replace n8n Structured Output Parsers)
  transforms.js        flattenConcept / flattenScript (ports of the workflow's Code nodes)
  agents/<name>/       ONE folder per agent (research, idea, script, scriptValidation, storyboard, trendScout):
    system.js            agent definition — the n8n node's SYSTEM MESSAGE, verbatim
    prompt.js            user prompt template — the n8n node's "text" (prompt) field
    index.js             runner (builds prompt, calls Gemini, validates schema)
  clients/             gemini (primary+fallback), airtable, telegram, ytdlp (spawns yt-dlp binary)
  utils/               logger (heap/RSS snapshots), json extractor
```

### Naming convention (n8n terms — important context)

The structure deliberately mirrors **n8n's mental model**, per the owner's request. In n8n, an
agent node has two prompt-ish fields: the **system message** (the agent's identity/rules — "the
agent") and the **prompt/text** field (the per-run user message). An earlier iteration of this
repo used generic LLM-app naming (`src/prompts/` held system messages; user prompts were inline
in agent functions), which the owner found inverted. It was restructured so that everything about
one agent lives in one folder:

- `agents/<name>/system.js` → the agent definition (n8n system message)
- `agents/<name>/prompt.js` → the user prompt builder (n8n prompt/text field)
- `agents/<name>/index.js`  → the run function

Keep this convention when adding agents. Do not reintroduce a shared `src/prompts/` directory.

## Hard rules

- Run/schedule JSON stores use short synchronous, same-host locked read-modify-write transactions. Keep provider calls outside these transactions. Share the configured paths across local processes; queues, sessions and Gemini cooldowns remain process-local. Cross-host deployment needs a coordinated database/session/limit strategy. Abandoned state locks fail closed: stop all servers before using `node scripts/recover-state-locks.mjs --servers-stopped`.
- Storyboard operator/server execution converges on `src/storyboardWorker.js`: lock by video identity, re-read Script status, reuse usable persisted output, then complete status. Preserve lenient schemas and original prompts; the separate usability gate must reject empty or promptless packages. Storyboard/recovery activity must be scoped to a resolved owning project.
- Phase 4 storyboard fidelity is enforced in `src/utils/storyboardValidation.js` by the shared worker before persistence/completion and before reusing cached output. Every populated structure independently covers the approved scenes once in order; narration, scene/panel timestamps, panel membership and total duration must match. Invalid source timelines fail before Gemini. Keep the lenient schema and the three supported formats; no extra model repair call is introduced. Already completed Scripts are not retroactively revalidated.
- Production brief language, planning duration and character/style descriptions join output selection and creative guidance in immutable per-video snapshots before the first Script provider call. Cloud APIs/workflows inject `CloudBriefStore` (server-only `app_project_briefs` and `app_item_briefs`); local operators inject file-backed `BriefStore`. Await store operations, preserve injected locks/cooldowns/checkpoints and the full factual/editorial review. New snapshots require all selected formats and persist only those formats. Legacy usable caches are not enrolled retroactively; first new storyboard conversion without a Script snapshot is marked `legacy-storyboard`. Defaults updates merge supplied fields; retain existing selection-only snapshots unchanged. Requested duration guides planning, while approved narration/timing remain authoritative. Descriptions do not attach or approve images. Four versioned guidance packs apply through user prompts; preserve old pack IDs/text for retries and keep original system.js files unchanged.

- **`src/agents/*/system.js` files are VERBATIM copies of the n8n workflow's agent system messages.** Do not condense, paraphrase, or "improve" them. Intentional quirks (odd spacing, duplicated bullets) are kept for output fidelity — only change them if the user explicitly edits/asks. If the n8n workflow's prompts change, re-extract through an available n8n integration for workflow `Zl1MpttLGWdWFqRU`, or use a user-provided workflow export. Claude-specific MCP tools are not guaranteed to exist in Codex; do not invent tool names or silently rewrite prompts when the source is unavailable. The `prompt.js` templates also follow the n8n nodes' text fields closely, with one intentional exception: the Script Agent prompt is adapted to take ONE concept per call (see Hard rules). The Trend Scout agent (`agents/trendScout/`) is a Node-only addition with no n8n counterpart — the verbatim rule does not apply to it, and `research/prompt.js` only appends an optional data section (absent = byte-identical to the n8n port).
- **Never print, echo, or log credential values.** Secrets live in `.env` (gitignored); reference env var names only. `.env.example` documents the required keys.
- **Preserve the memory-conscious design** in `src/pipeline.js`: scripts are generated and persisted ONE concept at a time; large intermediates (e.g. the research report) are released when no longer needed; no chat memory on agents. Do not refactor back to batch-generating all scripts in one call — that pattern caused the >500MB OOM in the n8n original.
- **Manual, recovery, and scheduled script generation converge on `src/scriptWorker.js`.** Do not introduce separate generation implementations. Idea-backed scripts use deterministic `video_id = idea_<Airtable record ID>`, Airtable `performUpsert`, and a shared-filesystem lock to avoid duplicate Gemini work across processes. Ideas upsert atomically on title and the scalar `Projects` key.
- Schemas in `src/schemas.js` are intentionally **lenient** (`.passthrough()`, defaults) to match n8n's forgiving parsing. Don't tighten them without checking real agent output first.
- `agents/scriptValidation/` is a Node-only agent explicitly added by the owner, so its new system message is not an n8n verbatim port. All newly generated scripts pass its semantic review and the deterministic `utils/scriptTiming.js` gate before persistence. Enforce 150–180 WPM per narrated scene after TTS pauses, preserve the chosen scene duration, split overflow into more scenes, and keep full voiceover aligned with scene narration. One review/repair and at most one correction call are allowed; unresolved validation errors must never save a Script or mark its Idea generated. Reused legacy scripts retain their existing idempotency behavior.

## Conventions

- Airtable field names in `transforms.js` mirror the workflow's Airtable schemas. Ideas match on `title` only within the same project; `selected_structure` is normalized `"STRUCTURE 07: X" -> "X"` uppercase — the separator may be a colon or an arrow/dash variant, keep both accepted.
- Dashboard project creation is explicit and retry-safe: a browser-generated request UUID becomes `project_id`. The operator CLI pipeline retains implicit niche/platform matching; HTTP `/niche` is retired (410) to prevent cross-account access. Dashboard login uses Users records with salted password hashes, session cookies, and linked Projects.
- All Airtable writes pass `typecast: true` (config flag `AIRTABLE_TYPECAST`, default on) so near-miss values (numeric strings, new select options) coerce server-side instead of rejecting the record. Keep it on new write methods.
- No silent-empty writes: the flatten transforms warn (`warnIfMostlyEmpty`) when a concept/script maps to mostly empty fields — agent drift should be visible in logs, not masked by `|| ''` fallbacks. Preserve this when adding fields (and nudge the thresholds if the field count grows).
- Telegram alerts are count-safe (dynamic map over saved scripts) — the n8n original's hardcoded `data[0..9]` bug is deliberately not replicated.
- Log memory at stage boundaries with `logger.mem(label)` when adding pipeline stages.

## Relationship to the n8n workspace

The companion repo `D:\n8n-project-claude` holds the n8n workflow JSON files and instance-MCP guidance. Changes here do NOT affect the live n8n workflow, and vice versa. The live workflow remains the source of truth for prompts and Airtable schema.

## Vercel cloud execution

- `npm run build` builds React plus Nitro/Vercel API and Workflow handlers; `npm run build:ui` builds React alone. Deployment uses `vercel.json`, not the previous Vite-only `dist` configuration. See `VERCEL_MIGRATION.md`.
- `src/vercel.js` injects PostgreSQL-backed sessions, runs, schedules, limits and locks. It must never construct the default JSON stores, memory queue or in-process scheduler in cloud mode.
- Cloud orchestration lives in `src/cloud/workflows.js`; shared script and storyboard workers remain authoritative. A `DEFERRED` error releases its execution slot and becomes a durable sleep, not a failed item or an ungrounded research result.
- Keep provider work outside database transactions. Lease guards fence subsequent calls after heartbeat failure. Provider responses and YouTube metadata are checkpointed to prevent successful calls from repeating on replay. Do not serialize API keys or database URLs into Workflow inputs/outputs.
- Vercel uses official YouTube Data API metadata, configured by server-only `YOUTUBE_API_KEY`. Local operator execution still supports yt-dlp. `DATABASE_URL` and `CRON_SECRET` are server-only.
- Local-to-cloud state import requires stopped servers: `npm run db:migrate -- --import-local --servers-stopped`. Do not run local and cloud schedulers concurrently against production Airtable; their locking systems differ.

## Owner-authorized creative and evidence updates

- Research, Idea, Script, validation, and Storyboard instructions include the owner-authorized creative/evidence corrections: project audience context, requested concept count, immediate-value and suitable static openings, and optional CTAs. Preserve the sixteen structure options and deterministic timing budgets.
- Research separates canonical YouTube metadata observations from unverified model hypotheses; retention, sentiment, growth, and Facebook performance remain unknown. Retrieval timestamps are captured at the provider boundary and retained on cloud replay.
- New Ideas persist compact evidence alongside editorial notes in the existing `strategy_notes` text field using an `idea_evidence_version: 1` JSON envelope. `flattenConcept` / `unflattenIdea` preserve it across manual, scheduled, and recovery runs; legacy plain notes remain supported. Do not treat cited search metadata as factual verification of video content.

## Phase 3 editorial acceptance

- Newly generated scripts require complete per-scene claim/usefulness reviews and a hook/payoff/originality review, with at most the existing two validation calls. Missing reviews or unresolved editorial issues stop Script persistence and Idea completion. Reused legacy Scripts keep their idempotent behavior.
- Factual narration needs matching supplied `evidence.factual_sources` URL/excerpt citations and an explicit support verdict. Search metadata and model knowledge do not qualify. Factual excerpts are retained from supplied context, never from model-invented sources; this phase does not automatically retrieve articles. Unsupported assertions must be removed or rejected, not disguised as hedged safety advice.
- `recentProjectContent` supplies a bounded sample (up to twenty rows per table from the last thirty days, twenty summaries returned) scoped to the custom project key, including completed Scripts. Shared Script generation excludes its own Idea/video; cloud execution checkpoints history to keep replay prompts stable. This is a sample, not exhaustive originality verification.
- Accepted editorial reviews persist inside `scenes_json`, with the overall summary on the first scene. Keep timing, explicit human approval, and existing Airtable mappings.

## Vercel migration V1–V2 contracts

- Owner-authorized V1 supports mixed Script scene durations. Preserve each original duration through source_scene_number and ordered associations, including splits; use original-duration pause-aware repair budgets rather than rejected candidate timing. Keep 150–180 WPM and the existing two logical review calls.
- Full and compact corrections require fresh complete final scene reviews and hook/payoff/originality review. Hypothesis uncertainty uses an explicit semantic verdict and a quote in the final narration language; sensitive factual advice still needs supplied excerpts. Compact pacing uses JSON mode with a prompt-embedded format, not provider responseSchema.
- Gemini JSON parse errors expose only safe model/finish-reason/optional numeric position metadata. Failures/deferrals are not successful cloud checkpoints. Keep cloud leases, cooldowns, checkpoints and shared workers.
- V2 accepts clock or numeric start/end timeline representations against the same approved source, with 0.01-second timing tolerance and contradictory aliases rejected. Structure 1 can use unambiguous first_frame_prompt/panel_prompt image aliases. Compatible separate legacy structure JSON columns can be reused; do not mutate stored raw packages, bulk revalidate completed Scripts or add a storyboard repair loop.

## Vercel migration V3–V5 contracts

- Cloud-only injected creation jobs freeze topic/supplied-script input, factual excerpts, profile, project identity/defaults and approved blueprint before ID-only durable Workflow dispatch. Use shared processIdeaScript with idea_entry_<job UUID>; do not create an Airtable Idea. New Scripts remain Draft until manual approval. Save-only retries retain successful provider checkpoints; invalid generation/review uses a new provider attempt.
- Reference transcripts/images are untrusted bounded input. Validate PNG/JPEG MIME/signature/base64 and decoded ≤512,000 bytes; use the authenticated endpoint's bounded parser and inline media support. Analysis produces DRAFT blueprints; explicit session-bound approval and reason are required. Version content is immutable. Archive blocks new selection without changing frozen jobs. Public history excludes source bodies/image bytes and execution owners.
- New cloud storyboard generation enrolls before provider work, persists the current audit intent after saving usable content and before completing Script status. Preserve recovery across Airtable/PostgreSQL gaps. STORYBOARD_AUDIT_AUTO_ENABLED=false skips future automatic enrollment, never existing enrolled recovery. Completed legacy packages remain unaudited until explicit opt-in.
- Independent production-plan audits use narrated-plan@2, full input ≤180,000 JSON bytes/report ≤60,000 bytes, deterministic source fidelity and validated quote/pointer/timing evidence. Media has zero weight. Failure/oversize cannot remove saved content or regenerate Script/storyboard; retries preserve report revisions. Readiness checks current package/brief/rubric identity. V6 findings/review/production-export remain separate, and older measured-media/channel analytics Phase 5 remains on hold.
- Apply the additive server-only app_creation_jobs/app_blueprints/app_audit_enrollments/app_audits migration before deploying matching code. Preserve data on rollback; stop new dispatch/enrollment and drain incompatible Workflows. Never import local state or silently certify an unaudited/stale package. See docs/vercel-v3-v5-implementation-2026-10-24.md for bounds, API, verification and release gaps.

## Audit handoff and opening-state corrections

- Shared storyboard execution persists the current audit intent, then invokes optional onAuditPending before completing Script status. Cloud Workflows inject ID-only audit dispatch. Dispatch outages keep content and pending intent for reconciliation. Cron reconciles production state directly with the current handler, independently of the long-lived maintenance owner.
- Keep the original agent system files and frozen guidance-pack text unchanged. The shared runtime OPENING FRAME CONTRACT defines image Prompt A as the initial state and motion Prompt B as the transition to the final state. Writer/review/conversion use the same rule. Approved initial_state takes precedence over a conflicting old image suggestion; conversion receives an explicit approved state map. Structure 2 retains its panel overview, Structure 3 retains per-keyframe opening images and one panel animation. Static scenes can keep equal endpoints.
- Prompt instructions do not replace the independent audit or guarantee semantic correctness. Retain timing/narration/coverage gates and previous audit reports; no automatic regeneration, verdict override or bulk rewrite.

## Vercel migration V6 review/export contracts

- The existing Storyboards reader exposes independent production-plan audit state, evidence navigation, opt-in/retry and immutable editorial acknowledgements. Production readiness is server-authoritative. An acknowledgement requires the authenticated reviewer, reason (10–2000 characters), exact current audit ID, matching package/brief/rubric fingerprint, passed deterministic checks and no blocking findings. It preserves NEEDS_REVIEW and cannot carry into another revision. Paused projects allow reads/exports but no audit/review mutations.
- Production export re-reads the owned Script, storyboard, frozen brief and latest audit on every request. Export the same checked snapshot and reject observed concurrent changes; Airtable/PostgreSQL do not provide a cross-service atomic freeze. Draft exports remain available and are never production certification. Review/export makes no provider calls. New review/export routes share existing authentication, ownership, same-origin and throttling middleware.

## Runtime configuration

Read `src/config.js` and `.env.example` for current environment variable names and defaults. Never print or copy credential values or open environment backups. Provider model identifiers are repository configuration, not evidence of current provider availability. Preserve configured identifiers unless the task calls for changing them.

Gemini transient 503 retries, fallback and key rotation are implemented in the client and key pool; preserve that behavior when changing provider code. The old resolved content-score TODO is not an open task.
