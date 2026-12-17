# Current cloud/localhost comparison and Next.js assessment

Date: 2026-10-25. Assessment and proposed work only; no application merge, migration, live provider call, push or deployment.

## Recommendation

Keep the current React/Vite + Express/Nitro/Workflow architecture for now. Finish a few targeted two-way ports and reduce eager dashboard reads/polling first. Next.js can be a useful UI/routing architecture choice, but it is not a Gemini quota or automatic RAM fix. “nex” is interpreted as Next.js.

## Compared sources and evidence

| Checkout | Verified revision | Role |
| --- | --- | --- |
| `D:\GitHub\storyboard-automation-project-v4` | `bd4b208` | Canonical Vercel source |
| `D:\GitHub\storyboard-automation-project-version-4` | `924a5dc` | Localhost source, branch `localhost-merge-2026-10-23` |

Compared tracked/nonignored application files in src, client, shared, tests, scripts, package manifests and named build configs. After line-ending normalization: 55 identical, 74 differing, 38 cloud-only, 25 local-only. These are file counts, not feature counts. Nitro's actual `nitro.config.mjs` is included. Real environment files, backups, generated builds and histories are excluded. Only `.env.example` was hashed; its values are not reproduced.

Both configured code graphs were consulted; cloud was refreshed after a stale-revision result, and its separate status check now reports current. Important leads were checked against source/diffs. Preserve existing uncommitted release/acceptance notes, routing edits, generated graphs and other user files.

Private reproducibility artifacts: `data/parity-inventory-20261025.json`, `data/parity-diffs-20261025.json`, `data/compare-current-checkouts-20261025.py`, `data/parity-normalization-probe-20261025.mjs`. The pure probe imports both validators and makes no external calls.

## What is already ported

| Capability | Current comparison |
| --- | --- |
| Dashboard tabs, counts and manual full pipeline | Present in both. Manual pipeline is separate from weekly scheduling. Storyboards have their own display, separate from Draft approval. |
| Output selection and creative guidance | Present in both. Cloud OutputSettings and local BriefEditor are separate implementations of substantially the same settings. |
| Production briefs | Both freeze item-level settings and retain identity/references. Cloud uses async PostgreSQL storage; localhost uses locked files. |
| Direct topic/brief/script creation, what-if, reference blueprints | Present in both, with cloud-specific bounded/paginated storage and dispatch. |
| Script timing/editorial validation and evidence | Present in both. Both have one review plus at most one correction; source authority and timing rules remain enforced. |
| Storyboard coverage and independent audit | Present in both. Cloud now has V6 review/export and V7 acceptance; old reports saying these phases are missing are superseded. |
| JSON fence parser fix, scoped history, exact Idea count | Present in both. Several differing files have only wording/comments/format changes. |
| Statistics | Active Airtable projectStats logic matches. Cloud retains commented-out older methods; deleting those is cleanup, not a count fix or network/RAM optimization. |

Cloud's recorded V7 completion includes the explicitly approved lantern audit acknowledgement and real API/browser production export. The audit verdict remains NEEDS_REVIEW. No second acknowledgement or repeat generation is needed.

## Remaining localhost → cloud candidates

| Priority | Narrow proposed port | Benefit and affected surface | Compatibility condition |
| --- | --- | --- | --- |
| P1 | Reusable storyboard canonicalization | Local `src/utils/storyboardValidation.js` exposes normalizeStoryboard/normalizeSavedStoryboard; cloud already accepts aliases but normalizes again privately in `src/audits/contract.js`. A common canonical representation can make generation, display and audit agree. Touch validator, storyboard agent/worker, audit input and fidelity tests together. | This is consolidation, not a missing coverage gate. Preserve cloud's rejected conflicting image aliases, selected-only structures, immutable saved history, audit fingerprints/rubric and existing legacy reads. Do not copy the whole local validator. |
| P2 | Script stage diagnostics | Local `src/scriptWorker.js` wraps generation/review failures with stage and cause. This makes failures easier to identify without changing prompts or adding calls. | Preserve cloud DEFERRED propagation, validation/persistence error codes and checkpoint identity. Add focused error classification tests. |
| P2 | Shared project/Idea form builder | Local `src/utils/project.js` exports formFrom; cloud repeats mappings in controller/recovery/workflow code. Reuse only after resolving owning project. | Preserve Idea niche/platform overrides, project references and account ownership. This does not save Gemini calls by itself. |
| P3 | Local frozen-brief presentation | Local StoryboardPackage/printable output labels the brief and explicitly identifies legacy packages without one. Cloud already has FrozenOutputs plus raw brief display. Port only the useful labels/missing-brief explanation. | Do not duplicate editors or invent defaults for historical items. Preserve cloud safe rendering and authoritative export gating. |
| P3 | Portable acceptance fixtures | Local normalization/coverage and restart fixtures can strengthen equivalent cloud tests, or the cloud checkout's optional local operator mode. | Adapt assertions to cloud contracts. Process restart/file-lock tests do not prove distributed Vercel recovery. |

Offline probe result: cloud and local both accept a faithful frame using `frame: 1` and a clock timestamp. Local additionally writes canonical scene_number/start_seconds/end_seconds. Cloud rejects conflicting image_prompt/first_frame_prompt; local currently chooses image_prompt. Thus a wholesale local validator replacement would weaken cloud validation. The pure probe's assertions pass; no historic package was rewritten.

Local jsonStateFile lock recovery additionally checks live owners in audits/jobs as well as runs. Only consider that change if bringing the corresponding local file stores into the cloud checkout's local mode; PostgreSQL runtime state must continue using database coordination.

## Remaining cloud → localhost candidates

| Priority | Proposed backport | Why it matters | What must accompany it |
| --- | --- | --- | --- |
| P1 | Bind editorial acknowledgement to the displayed audit ID | Cloud review requires auditId + reason, verifies current package/report, and prevents acceptance being applied to a different current audit. Local currently sends only reason and acknowledges whichever audit is current at request time. | Local audit UI, route schema, file-store acknowledgement transaction and a concurrent-audit regression test. Preserve immutable reports and NEEDS_REVIEW. |
| P1 | Recheck package/readiness during production export | Cloud compares snapshots and audit identity/readiness before returning export; local reads one snapshot. | Adapt to local file/record boundaries. Neither implementation can atomically freeze Airtable and another store; fail on observed changes rather than claiming absolute atomicity. |
| P1 | Opening-frame contract | Cloud appends OPENING_FRAME_CONTRACT to relevant generation/review guidance and supplies opening/action/final-state context. Local lacks that addition. Helps prevent an already-completed image paired with a video describing the action happening. | Runtime guidance append/prompt tests and source-faithful A/B tests. Preserve original n8n system-message constants; do not rewrite them wholesale. No new model stage. |
| P1 | Explicit factual support in direct creation | Cloud CreationWorkspace and EntrySchema accept URL/excerpt factual_sources and retain them for variants. Local has no equivalent entry field. | UI, schema, durable entry/evidence propagation, validation/history and variant tests together. A blueprint remains creative guidance, not factual evidence. |
| P2 | Bounded creation-history reads | Cloud pages saved jobs and fetches full entry on demand; local variants use entry.content from the list response. | Add local pagination/detail APIs and UI as one change; verify legacy saved jobs and abort/error behavior. Useful when history grows, not urgent for a tiny installation. |
| P2 | Paused-project audit UI/route alignment and safer display | Cloud disables audit mutations for inactive projects, requires active review, renders malformed values defensively and displays Structure 2 scene references. | Preserve local read/draft-export behavior; test inactive review/audit and malformed historical records. |
| P3 | Selected structure boundary tests | Cloud persistence gate rejects unselected structures and requires every selected one. Local coverage explicitly checks selected presence; inspect filtering callers before choosing where to enforce exclusion. | Port invariant tests first, then only the responsible missing boundary. Avoid adding redundant gates. |

Do not indiscriminately backport cloud error classes, database calls or dispatch. Local Gemini client has optional provider responseSchema support, but current agent callers put the compact correction schema in prompt text in both checkouts. Its presence alone does not establish a live schema-compilation bug.

## Intentional differences to retain

- Cloud: PostgreSQL runtime state, shared sessions/key cooldowns/leases/checkpoints, durable Workflow steps and cloud-safe YouTube search. Airtable remains content storage. Keep retry/defer contracts and server-only database access.
- Localhost: one server process, file transactions/locks, process-local coordination, local yt-dlp binary, explicit restart recovery. A local yt-dlp process is not a Vercel worker replacement.
- Keep sequential one-concept Script generation. A framework move must not restore a batch-in-memory agent loop.
- Do not merge `.env`, credentials, generated data, saved audit reports or historical frozen briefs between installations.
- Local missing-Idea-ID recovery is an unresolved operating gap in its handoff, not a proven safe algorithm to port. Missing IDs do not prove there were no Airtable writes.
- Analytics phase remains held. This assessment neither resumes it nor adds paid channel APIs.

## Where calls currently come from

### Dashboard HTTP and Airtable

Source-derived counts, not a timed production network benchmark:

- `client/src/App.jsx` ProjectView refresh starts six GETs: project, ideas, runs, schedule, scripts, storyboards.
- Mounted OutputSettings adds a brief GET; enabled CreationWorkspace adds a creation GET. That is eight project-level initial GETs with creation enabled, excluding login/project list, assets, retries and per-storyboard audits.
- Panels use HTML hidden rather than conditional mounting. Storyboard details children are rendered even when closed. Each loaded package with audit capability mounts a StoryboardAudit and performs a status GET. With S loaded packages, add S initial audit requests.
- Project runs poll every 3 seconds even when idle: nominal 20 GETs/minute per open ProjectView, subject to request duration, browser throttling and failures. Each changed run ID/status signature adds four refresh GETs. Initial nonempty history also differs from the empty initial signature.
- Each pending/running audit polls every 2 seconds: nominal 30 GETs/minute. CreationWorkspace similarly refreshes at 2 seconds while it has pending jobs. Hidden panels do not stop their effects.
- Every authenticated API read rechecks the Airtable user in `src/http/auth.js`. Routes may also read projects/scripts and list pages. Browser requests therefore do not equal upstream Airtable requests.
- `projectStats` scans the filtered Ideas and Scripts tables in pages of 100, in batches of at most 25 project keys. For one project its statistics portion is approximately ceil(Ideas/100) + ceil(Scripts/100) page requests (empty-table handling and SDK transport retries can add details). Repeated project refreshes repeat that work. The per-record accumulation is bounded; it does not retain whole table rows.

Lowest-cost optimization order: mount heavy packages/audits on expansion; defer inactive tab data; pause hidden-document polling and back off idle polling with explicit resume/refresh; avoid resending large raw storyboard data in summaries; deduplicate request-local access reads and selectively invalidate stats. Preserve drafts when changing tab mounting. Any cross-request cache must define ownership, expiry and revocation behavior; do not cache authentication indefinitely to save reads.

These changes are all possible in the existing React/Express stack. They are proposed, not implemented or assigned a measured savings percentage here.

### Gemini calls

With successful first attempts, trend planning enabled, N concepts and one validation review per Script:

- Research/Ideas portion: trend planner 1 + Research 1 + Idea 1.
- Scripts: N generation + N review calls. Normal total to Drafts: 3 + 2N. At most one correction adds up to N more logical calls. Disabling Trend Scout removes its planner call.
- Approved storyboard plus independent audit adds two logical calls per Script when auto audit is enabled. One full concept therefore normally needs 7 logical agent calls across generation, approval and audit; 8 if Script correction is needed.
- Direct creation skips Research/Idea stages; reference analysis is its own additional call. Reusing usable persisted output/checkpoints can skip work.

These are logical agent calls, not a ceiling on provider HTTP attempts: primary/fallback, transient retries, quota waits and recovery affect transport attempts. Weekly/manual control-plane requests and YouTube metadata reads are separate. Selecting fewer storyboard structures can reduce output size/tokens; it does not automatically remove the single storyboard call. Replacing Vite/Express routing with Next.js changes none of this arithmetic unless agent behavior is also deliberately changed.

## Next.js: expected effects and limits

| Resource | A straight framework port | A deliberate redesign |
| --- | --- | --- |
| Gemini quota/calls | Same agents and retries => same logical calls | Better checkpoints/reuse or fewer required stages could help; not a Next.js feature |
| Dashboard browser HTTP | Existing client effects still issue the same reads | Server-loaded initial data/combined views can reduce browser round trips; measure underlying Airtable/SQL calls too |
| Airtable calls | Same data-access methods still scan/read | Request deduplication, bounded summaries and correct invalidation can reduce reads in either stack |
| Browser JS/heap | Marking the entire current App use-client retains its imported client graph | Small interactive islands, lazy packages and smaller payloads can help; route/RSC responses also have cost |
| Server RSS/heap | No guaranteed reduction; introduces server rendering/module/cache work | A controlled production benchmark is required; bound cache and serialized payload sizes |
| Build/development RAM | Different toolchain, not a promised saving | Measure build peak and dev separately from deployed runtime |

Official Next.js documentation supports Server Components for reduced browser JS, while state/effects require Client Components. Marking a large client boundary includes its imports. See [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components).

Identical fetches in a component render tree can be memoized, but fetch responses are not cached by default; SDK/database calls still need deliberate reuse/caching. Route Handlers are not cached by default either. See [fetching data](https://nextjs.org/docs/app/getting-started/fetching-data) and [Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers). User-specific data must remain correctly authenticated and scoped.

Server Components should call data sources directly rather than call the app's own Route Handlers and add a server HTTP round trip. See [backend-for-frontend guidance](https://nextjs.org/docs/app/guides/backend-for-frontend). The current Nitro config already uses workflow/nitro; an official [Workflow Nitro integration](https://workflow-sdk.dev/docs/getting-started/nitro) exists, so Next.js is not required to keep durable work.

Next.js itself documents dependency/build/cache memory tradeoffs and server page-module preloading increasing initial memory footprint. That supports measurement, not a claim that it will necessarily exceed or beat this application. See [memory usage guidance](https://nextjs.org/docs/app/guides/memory-usage). Gemini's remote inference memory is separate from the browser/Node process.

## Proposed execution sequence

1. Finish the small semantic ports: local audit identity/export protection; cloud opening guidance and factual-source input back to local. Each gets a meaningful regression fixture first and narrow implementation.
2. Compare canonical storyboard representations with real sanitized fixtures, consolidate only the common normalization, and preserve each adapter's validation/error/history contract.
3. Optimize the existing dashboard's mounting, payload and polling behavior. Establish mocked network census plus production read-only metrics before/after; do not spend Gemini quota to measure dashboard idle reads.
4. Consider Next.js only if route-level server rendering or broader product routing is independently desired. Prototype a read-only project route with the same data and authorization, keeping workers unchanged. Compare browser requests, upstream reads, payload/JS bytes, browser heap, warm/cold runtime RSS, p95 latency and build peak under equal workload.
5. Full migration, if justified, must also cover auth/cookies, project ownership, API compatibility, Workflow emission/recovery, cron, database-only runtime state, exports/downloads and release rollback. Do not put long agent work directly in page rendering or ordinary request lifetimes.

## Verification and limits

Fresh checks for this assessment: source inventory/diffs, graph freshness status, focused offline cross-validator assertions, official documentation review. No product source was edited; no live model/content call was made. Full application suites were not rerun for this documentation-only assessment.

Last recorded gates, not new test claims: cloud V7 248 backend / 17 browser / Vercel build; localhost Phase 6 271 backend / 20 browser / build. Read the linked acceptance/handoff notes for their mocked/live scope and recorded timing/lock flakes. No Next.js prototype, equivalent-load memory profile or production network census was run, so RAM percentages and guaranteed quota/cost savings would be speculation.
