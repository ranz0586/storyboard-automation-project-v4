---
title: V7 acceptance — 2026-10-25
ai_generated: true
review_status: draft
---

# V7 acceptance complete

All remaining functional V7 acceptance passed on 2026-10-25 (Asia/Singapore). No application code, migration, remote, push or deployment was changed. Existing reports and validation rules remain intact. Content limitations below are not production-media certification.

## Release and final gates

Repository main: `8e390b394ef1c9051c7c3631259349655c5156d1`; runtime source unchanged from `6e37925`. Vercel status for 8e390b3 succeeds. Production exactly matches the local bundle `/assets/index-BsLv7AOM.js`, SHA-256 `c9ef94ac54101ed7a90e743e7d7fb06f20413a116f7ee6c471c225b93b5c46cb`.

| Command/check | Result | Scope |
|---|---|---|
| `node --test --test-concurrency=1 tests/cloudProduction.test.js` | 17 passed, exit 0 | Mocked external services; isolated real SQL/HTTP |
| `node --test --test-concurrency=1 "tests/**/*.test.js"` | 248 passed, exit 0 | Unit/integration regression |
| `npm run test:ui` | Final 17 passed, exit 0 | Browser workflows, external services mocked |
| `npm run test:vercel` | Passed, exit 0 | Production build, routing, Workflow emission, fail-closed DB |
| Production health/auth/project/brief | Passed | Live |
| Runtime-state protection | 14 tables retain RLS; browser roles denied direct access | Live read-only SQL |
| Cron authentication | Unauthenticated request 401 | Live; no due production schedule fired |

First browser run: 16 passed, one lifecycle reactivation assertion failed while expecting Generate ideas enabled. The focused case passed, followed by the full sequential 17/17 rerun, without code/test changes. The timing-sensitive failure is retained in evidence; it is not represented as a fixed regression.

October 24's unchanged additive two-pass migration and isolated six-table backup/restore proof remain applicable. No full database/PITR restore was performed. No implementation diff was introduced, so no new implementation scanloop/greploop cycle was needed. The pre-existing AGENTS.md routing edit and graphify-out were preserved.

## Legacy Idea → Script: live pass

Isolated project `recM50KV3bawT6rmJ` contains Idea `recgcOOjZ3YasB7Ne` with a persistent excerpt from the [Wolfram MathWorld triangle definition](https://mathworld.wolfram.com/Triangle.html). The source remained saved throughout recovery. Original neuroscience Idea/notes were not modified.

Controlled failure/retry: selected generation while this test project was Inactive returned 409 and created zero runs/provider calls. Reactivation/retry of the same item created exactly one run, `84d03e38-56dd-4406-b321-4fff23fe883d`. Dashboard throttling returned 429 once; the runner honored its 52-second Retry-After without bypass or duplicate submission.

The run completed 1 processed / 1 successful / 0 failed, saving Draft Script `recSQ1dgsIGfOP9Jg` with video identity `idea_recgcOOjZ3YasB7Ne`, five 3-second scenes/15 seconds, correct custom project key and one matching Script row. Persisted timing/editorial reviews were independently checked against the saved source and checkpointed history. Idea status is Script Generated; source notes are unchanged; the frozen brief retains the 15-second plan and Structure 1. Two successful provider-response checkpoints exist. The Script remains Draft; the isolated project was paused afterward and has no enabled schedule.

Execution ran 17:19–17:43 Asia/Singapore. Heartbeat plateau near the configured 300-second function boundary was followed by lease expiry/resumption on the same run ID. No locks were forcibly removed or replacement run submitted. Recovery is proven; exact provider/platform timeout cause and transport retry/fallback counts remain unconfirmed without hosted logs.

## Approved Script → storyboard → audit → export: live pass

Owner-approved Script `rec8k6ZG4P4iV5dQT` produced storyboard `reczWnZLzBdoAFtOg`: five approved scenes, exact narration/timing, Structure 1 only, unchanged frozen brief, matching saved representations, no duplicate Script/Storyboard. Automatic audit `b024f049-483d-4728-9ba9-0915690182e4` completed without manual audit dispatch. All five deterministic checks pass, issues are empty, assessed scene dimensions score 10/10; brand is unassessed and media not applicable.

The owner explicitly acknowledged this specific report's brand limitation. Current API production export and real browser download passed at 1440px/390px, without page errors or horizontal overflow. Report and NEEDS_REVIEW verdict are unchanged; readiness is true through the immutable acknowledgement. No older acknowledgement was transferred.

The direct-entry and approved-reference-blueprint paths passed in the prior continuation and remain unchanged: direct creation produced the lantern Script; approved blueprint c02efd85 generated validated Draft recuQbZHvzuqmLwtH. Manual pipeline, weekly scheduling, selected/count generation, recovery and legacy/draft-export compatibility pass the final isolated backend/browser gates. No unrelated live weekly occurrence or destructive crash was triggered.

## Operating limits and handoff

- Original unsupported neuroscience run remains FAILED, Idea Draft, original notes restored. The new supported case closes acceptance without bypassing factual validation.
- Brand fit and rendered media/retention remain unassessed. Owner acceptance permits fictional test export and requires brand review before publication.
- No Vercel CLI/connected integration was available for hosted timeout logs. A Vercel integration was discovered/offered, but connection was not confirmed. Execution-limit explanation remains an inference; no model/quota guarantee is made.
- Full database restore, destructive live crash windows and live production weekly schedules were intentionally excluded; limited restore proof and isolated coverage are identified above.

These are operating limits/content restrictions, not remaining V7 functional acceptance tasks. V0–V7 is complete. The separately held channel-analytics phase remains on hold.

Private evidence: data/vercel-v7-final-acceptance-20261025.json, vercel-v7-geometry-20261025.json, vercel-v7-release-binding-20261025.json, v7-final-* gate logs, vercel-v7-lantern-browser-production-20261025.html. No credential values appear in this document.

Rollback remains unchanged: preserve additive state/content/history, disable incompatible starts/review/export first, reconcile only with a compatible worker. This report is local; it was not pushed or deployed.
