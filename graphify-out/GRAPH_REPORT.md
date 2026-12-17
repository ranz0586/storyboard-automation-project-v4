# Graph Report - storyboard-automation-project-v4  (2026-10-17)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 638 nodes · 1699 edges · 28 communities (23 shown, 5 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 24 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `7461071f`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27

## God Nodes (most connected - your core abstractions)
1. `AirtableClient` - 39 edges
2. `RunStore` - 35 edges
3. `ScheduleStore` - 26 edges
4. `createApp()` - 25 edges
5. `CloudState` - 24 edges
6. `normalizeRecord()` - 24 edges
7. `config` - 24 edges
8. `logger` - 23 edges
9. `projectKey()` - 17 edges
10. `TaskQueue` - 16 edges

## Surprising Connections (you probably didn't know these)
- `withServer()` --calls--> `RunStore`  [EXTRACTED]
  tests/auth.test.js → src/runs/runStore.js
- `testApp()` --calls--> `RunStore`  [EXTRACTED]
  tests/http.test.js → src/runs/runStore.js
- `serverTest()` --calls--> `RunStore`  [EXTRACTED]
  tests/lifecycle.test.js → src/runs/runStore.js
- `withServer()` --calls--> `ScheduleStore`  [EXTRACTED]
  tests/auth.test.js → src/schedules/scheduleStore.js
- `testApp()` --calls--> `ScheduleStore`  [EXTRACTED]
  tests/http.test.js → src/schedules/scheduleStore.js

## Import Cycles
- None detected.

## Communities (28 total, 5 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.08
Nodes (45): headers, result, ideaAgent(), airtable(), gemini(), telegram(), executeItem(), config (+37 more)

### Community 1 - "Community 1"
Cohesion: 0.06
Nodes (29): pg, workflow, searchYouTubeApi(), cloudContext(), createCloudContext(), guards, cloudControllers(), createDatabaseLock() (+21 more)

### Community 2 - "Community 2"
Cohesion: 0.06
Nodes (47): @google/generative-ai, control, result, RESEARCH_SYSTEM, SCRIPT_SYSTEM, normalizeReview(), scriptValidationAgent(), ValidationOutputSchema (+39 more)

### Community 3 - "Community 3"
Cohesion: 0.08
Nodes (32): buildIdeaPrompt(), IDEA_OUTPUT_JSON_SCHEMA, IDEA_SYSTEM, researchAgent(), buildResearchPrompt(), formatYoutubeData(), normalizeScripts(), scriptAgent() (+24 more)

### Community 4 - "Community 4"
Cohesion: 0.09
Nodes (33): zod, root, vite, createUserAuth(), activeSession(), authenticate(), issueSession(), mount() (+25 more)

### Community 5 - "Community 5"
Cohesion: 0.13
Nodes (3): AirtableClient, escapeFormulaValue(), normalizeRecord()

### Community 6 - "Community 6"
Cohesion: 0.11
Nodes (7): TaskQueue, RunStore, ScriptRunController, terminal(), fixture(), output(), terminal()

### Community 7 - "Community 7"
Cohesion: 0.13
Nodes (25): request(), write(), App(), defaults, Field(), firstPage(), formValues(), Login() (+17 more)

### Community 8 - "Community 8"
Cohesion: 0.11
Nodes (15): description, main, name, private, type, version, airtable, dotenv (+7 more)

### Community 9 - "Community 9"
Cohesion: 0.14
Nodes (6): flow, root, routing, server, StoryboardPoller, scriptRecord

### Community 10 - "Community 10"
Cohesion: 0.22
Nodes (4): run, run, runProcess, run

### Community 11 - "Community 11"
Cohesion: 0.27
Nodes (9): createApp(), createRateLimiter(), withServer(), login(), testPassword, userClient(), testApp(), validBody (+1 more)

### Community 12 - "Community 12"
Cohesion: 0.12
Nodes (16): scripts, build, build:ui, db:migrate, dev, dev:cloud, dev:ui, pipeline (+8 more)

### Community 13 - "Community 13"
Cohesion: 0.18
Nodes (7): GeminiClient, generateWithServerRetry(), pool(), extractJson(), KeyPool, sleep(), clientFixture()

### Community 14 - "Community 14"
Cohesion: 0.16
Nodes (12): account, app, client, delay(), directory, ids, provider, result (+4 more)

### Community 15 - "Community 15"
Cohesion: 0.20
Nodes (13): app_effects, app_key_slots, app_leases, app_maintenance, app_rate_limits, app_rate_limits_expiry, app_run_occurrence, app_runs (+5 more)

### Community 16 - "Community 16"
Cohesion: 0.15
Nodes (13): dependencies, airtable, dotenv, express, @google/generative-ai, nitro, pg, react (+5 more)

### Community 17 - "Community 17"
Cohesion: 0.28
Nodes (6): isProcessOwnerAlive(), JsonStateFile, recoverStateLocks(), waitBuffer, execute, schedule

### Community 18 - "Community 18"
Cohesion: 0.27
Nodes (7): normalizeQueries(), trendScoutAgent(), buildTrendScoutPrompt(), TREND_SCOUT_SYSTEM, parseNdjsonVideos(), searchYouTube(), toRow()

### Community 21 - "Community 21"
Cohesion: 0.33
Nodes (5): buildCommand, crons, framework, installCommand, outputDirectory

### Community 22 - "Community 22"
Cohesion: 0.40
Nodes (5): devDependencies, @electric-sql/pglite, @playwright/test, vite, @vitejs/plugin-react

### Community 23 - "Community 23"
Cohesion: 0.40
Nodes (5): overrides, devalue, qs, @workflow/core, nanoid

### Community 25 - "Community 25"
Cohesion: 0.40
Nodes (3): approved, reads, valid

## Knowledge Gaps
- **1 isolated node(s):** `rollup`
  These have ≤1 connection - possible missing edges. (Counts symbols only; 192 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `react` connect `Community 7` to `Community 8`?**
  _High betweenness centrality (0.077) - this node is a cross-community bridge._
- **What connects `rollup` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.08347676419965576 - nodes in this community are weakly interconnected._
- **Why does `AirtableClient` connect `Community 5` to `Community 0`, `Community 9`, `Community 14`?**
  _High betweenness centrality (0.072) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.05711849957374254 - nodes in this community are weakly interconnected._
- **Why does `express` connect `Community 8` to `Community 4`?**
  _High betweenness centrality (0.060) - this node is a cross-community bridge._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.056189640035118525 - nodes in this community are weakly interconnected._