# 살아있는 게임 (The Living Game) — Design Spec

**Date:** 2026-07-24 (rev 2, post spec-review)
**Status:** Approved concept, pending final review
**Target:** NHN AI Game Competition (browser-playable, AI-usage documented, 30–60s demo video)

---

## 1. One-line pitch

An arcade arena game whose developer is an AI: between every round, Gemini watches how you played, then writes, tests, and ships real code changes — new enemies, new rules, new mechanics — so the game you play in round 5 is not the game you started.

The player is not playing a game. The player is playing against its developer.

## 2. Why this concept

- Maps to the frontier trend in our research paper (world models / Microsoft Muse: AI generating *gameplay*, not just assets).
- Stacks four more paper findings: adaptive difficulty (engagement lift), player analytics as AI input, LLM-as-developer (Copilot/Cursor trend), and automated self-testing (modl.ai trend).
- The AI-usage tech document (competition deliverable #4) becomes uniquely strong: it shows AI-authored diffs and a patch log generated during play, not just asset prompts.

## 3. Competition requirements mapping

| Requirement | How we satisfy it |
|---|---|
| Browser playable via GitHub Pages | Static HTML/JS/Canvas game, no build step required to run |
| No paid license for judges | Free to play; Gemini calls go through our proxy (§7) |
| Full source + commit history | Public GitHub repo; human commits for the engine, plus exported AI patch logs from sessions |
| 30–60s video of real play | Demo script in §11 |
| AI tool/prompt documentation (PDF) | §8 pipeline + prompt templates are the document's skeleton |
| External asset licensing disclosure | All named assets AI-generated or CC0; listed in tech doc |

## 4. Core gameplay

### 4.1 Base game (round 1)

Top-down arena survival, deliberately minimal:

- WASD/arrow movement, one attack (auto-aim melee sweep), one dash (cooldown).
- Waves of basic chaser enemies. Survive 90 seconds to win the round.
- Canvas 2D rendering, fixed-timestep simulation (60 Hz logic, decoupled render).
- Minimal vector/shape art style ("developer placeholder art") — an intentional aesthetic: the game looks like a prototype because, fictionally, it *is* one; the AI developer is still working on it.

### 4.2 Session loop

1. **Play a 90-second round.** Telemetry recorded throughout (§5). The patch pipeline *starts during the round* (§6.3.1) so most AI latency is hidden inside play time.
2. **Intermission ("the developer's desk"), target 8–15s of staged reveal.** The pipeline's outputs (already partially or fully computed) are presented as a show: observation summary, design intent, scrolling code diff, live validation lines, commit. If the pipeline is still running, the desk stages what it has; hard cap 30s, after which the fallback deck fires (§9).
3. **Next round starts on the patched game.**
4. Repeat for 5 rounds; session ends with an AI-written retrospective ("post-mortem") of the arms race — generated after round 5, outside any latency budget.

### 4.3 The patch space (what the AI may change)

Patches are real generated JavaScript, written against the normative Game API contract (§6.2). Allowed patch classes:

- **New enemy types**: movement logic, attack logic, spawn rules (e.g., an "Interceptor" that predicts circular kiting).
- **New arena features**: hazards, shrines/pickups, walls, zones.
- **Rule modifiers**: damage numbers, cooldowns, wave composition — always within the clamp table in §6.2.3. Round length is not patchable.
- **New player mechanics**: e.g., grant a parry if the player shows timing-based skill.
- **Patch notes persona**: every patch ships with AI-written notes in the voice of a slightly cocky developer (Korean primary, English toggle — EN toggle is de-scopable, §10.1).

Containment (honest statement of mechanism): patches cannot use the DOM, network, storage, timers, or ambient nondeterminism. This is enforced by three layers — (a) the Game API is the only object handed to the patch; (b) a static AST scan (acorn, client-side) rejects any patch whose source references forbidden identifiers (`window`, `document`, `globalThis`, `fetch`, `XMLHttpRequest`, `WebSocket`, `localStorage`, `indexedDB`, `eval`, `Function`, `import`, `Math.random`, `Date`, `setTimeout`, `setInterval`, `postMessage`); (c) the patch module body is executed inside a wrapper scope that shadows those globals with throwing stubs. This is containment against a *cooperating-but-buggy* code generator (our own proxied Gemini), not a hostile-adversary sandbox, and the tech doc will say exactly that.

### 4.4 Design stance of the AI developer

The AI is not purely adversarial. Its system prompt gives it two goals in tension: *counter what the player abuses* and *keep the player engaged* (rescue mechanics when the player struggles, novelty when input cadence drops). This mirrors the adaptive-difficulty finding and prevents the game from becoming pure punishment.

## 5. Telemetry (the AI's eyes)

Collected per round, all client-side, no PII:

- Position heatmap (arena discretized to a 24×16 grid, dwell time per cell).
- Ability usage: attack/dash counts, timing distributions, cooldown wastage.
- Damage events: taken/dealt, by enemy type, with positions.
- Movement signature: dominant rotation direction, average speed, corner/wall proximity ratio.
- Engagement proxies: input events per second over time, idle gaps, deaths, near-deaths.
- Outcome: waves cleared, time survived, patch version played.

Serialized to a compact JSON summary (~2–4 KB) — not raw event streams — so it fits cleanly in the LLM context. A partial summary (same schema, `partial: true`) can be produced at any point mid-round for pipeline overlap (§6.3.1).

## 6. Architecture

### 6.1 Components

```
browser (GitHub Pages, static)
├── game-core/          fixed-timestep engine, renderer, input, base entities
├── game-api/           the ONLY surface patches may use (§6.2)
├── telemetry/          recorder + summarizer (full + partial snapshots)
├── patch-runtime/      static AST gate, scope wrapper, versioned patch stack,
│                       rebuild-and-replay rollback (§6.5)
├── validator/          Web Worker: headless simulation + invariant checks (§6.4)
├── dev-desk-ui/        intermission panel: reasoning, diff view, test output,
│                       patch notes sidebar, version history, 새 게임 (reset)
└── ai-client/          calls the proxy; prompt assembly; response parsing

proxy (Cloudflare Worker, free tier)
└── holds the Gemini API key; session-token issuance; request shape
    allowlist; CORS pinned to the Pages origin (§7)
```

### 6.2 Game API contract (normative, v1)

A patch is a plain-script source that defines a single top-level `function apply(api) { … }` (no `import`/`export` statements — the AST gate rejects them). **Loading mechanism (shared verbatim by runtime and validator):** after the AST gate passes, the loader builds `new Function('api', ...shadowNames, source + '\n;return apply;')` — the shadow parameters (`window`, `document`, `fetch`, etc., §4.3) are bound to throwing stubs, so forbidden globals are lexically shadowed. `new Function` is used only by our loader on gated source; patches themselves cannot call it (statically rejected). No Blob-URL module import anywhere — one loader, two call sites.

**Purity requirement:** `apply(api)` must be *pure at registration* — it may only call registration methods and read `api.world`/`api.rules`. All behavior lives in the callbacks it registers. This is what makes replay-based rollback (§6.5) and deterministic simulation possible. The Engineer prompt states this; the validator enforces it (§6.4 invariant 7).

#### 6.2.1 Registration methods

- `api.registerEnemy({ name, hp, speed, damage, spawnWeight, think, onHit?, draw? })`
  — `think(ctx)` is called per tick with `ctx = { dt, self, world, rng }`.
- `api.addHazard({ name, shape, effect, telegraphMs, activeFrom?, activeUntil? })`
- `api.addPickup({ name, effect, spawnRule })`
- `api.setRule(path, value)` — only paths in the clamp table (§6.2.3).
- `api.grantPlayerAbility({ name, key, cooldownMs, effect })` *(de-scopable, §10.1)*
- `api.on(hook, fn)` — hooks: `roundStart`, `waveStart`, `enemyKilled`, `playerHit`, `roundEnd`. Multiple patches on one hook run in patch-stack order.

#### 6.2.2 Determinism services

Patches never touch ambient randomness or time (statically rejected, §4.3):

- `api.rng()` / `ctx.rng()` — seeded PRNG (per-round seed; scripted-bot sims use fixed seeds).
- `api.simTime()` — milliseconds of simulation time this round.

#### 6.2.3 Rule clamp table (complete for v1)

| Path | Base | Clamp |
|---|---|---|
| `player.attackDamage` | 10 | 5–20 |
| `player.attackCooldownMs` | 400 | 250–900 |
| `player.dashCooldownMs` | 2000 | 1000–6000 |
| `player.maxHp` | 100 | 60–150 |
| `waves.sizeMultiplier` | 1.0 | 0.6–2.0 |
| `waves.intervalMs` | 8000 | 5000–15000 |
| `enemies.<name>.spawnWeight` | varies | 0–5 |

`setRule` on the same path across patches: **last write wins**; the desk UI shows overridden values as strikethrough history. Enemy/hazard/pickup names are auto-namespaced `v{n}:{name}` — collisions are impossible by construction.

#### 6.2.4 World queries (read-only)

`api.world`: `playerPos()`, `playerHp()`, `entities()`, `arenaBounds()`, `currentWave()`, `elapsedMs()`.

This contract (this section, verbatim) is a prompt input to the Engineer call — keeping it small and closed is the main lever on patch reliability.

### 6.3 Patch pipeline

```
partial telemetry (mid-round)                       [starts at t≈60s of the round]
        ↓  [Gemini call 1 — Designer, gemini-flash, ≤1k output tokens]
design decision JSON: { intent, changes[], expectedEffect, patchNotes }
        ↓  [Gemini call 2 — Engineer, gemini-flash, ≤2k output tokens]
patch source (JS against §6.2) — call fires as soon as Designer returns.
Engineer prompt inputs: §6.2 contract + decision JSON + **current entity
registry (namespaced names) and effective rule values**, so cross-patch
references (e.g., retuning v2's Interceptor) resolve correctly
        ↓  [static AST gate — local, <100ms]
        ↓  [Validator — Web Worker headless sim, ~3–5s wall clock (§6.4)]
pass → staged, waiting for round end          fail → [Gemini call 3 — Repair,
                                                      once] → re-gate → re-validate
                                                      fail again → fallback deck (§9)
        ↓
round ends → desk UI replays the (already computed) pipeline as a staged reveal
        ↓
hot-load via patch-runtime; bump version; show patch notes
```

#### 6.3.1 Latency budget (the load-bearing numbers)

| Stage | When | Budget |
|---|---|---|
| Designer (flash, small output) | in-round, t≈60s | 2–5s |
| Engineer (flash, ≤2k tokens) | in-round, after Designer | 5–12s |
| AST gate | in-round | <0.1s |
| Validator sims | in-round / round end | 3–5s |
| Repair (only on failure) | intermission | 5–12s |

Happy path: the patch is fully validated *before the round ends* — perceived intermission latency is zero; the 8–15s desk reveal is pure theater pacing. Failure path: one repair cycle fits inside the 30s hard cap. Late-round player behavior (last 30s) that the Designer didn't see is captured in the *next* round's telemetry — an acceptable one-round lag, and fictionally coherent (developers always patch yesterday's meta).

Model choice: `gemini-flash` tier for Designer/Engineer/Repair (speed over depth; the API contract is small enough that flash-class models handle it). Persona voice is part of the Designer output (`patchNotes` field) — not a separate call. **The pipeline does not fire during round 5** (there is no round 6 to patch), so a session has 4 patch cycles. Call arithmetic: 4 cycles × (Designer + Engineer + optional Repair) = 8–12 calls, plus one post-mortem after round 5 ⇒ **worst case 13 calls/session**; the §7 per-session cap is 16 for headroom.

### 6.4 Validation (the AI tests its own patch)

Runs in a Web Worker with no DOM; the candidate patch is loaded inside that worker via the same gate + `new Function` loader as the live runtime (§6.2) — provably one code path.

Headless sim runs at maximum tick rate (no rendering, no vsync): a 90s round ≈ 5,400 ticks ≈ ~1s wall clock; three bots ≈ 3–5s total (measured budget, §6.3.1).

Invariant suite (all must pass):

1. **Loads**: source passes AST gate; module parses; `apply()` runs without throwing.
2. **Simulates**: 3 headless rounds × 90s, fixed seeds, three scripted bots (camper, kiter, brawler) — no exceptions, no NaN state.
3. **Winnable**: at least one bot survives the full 90s (the actual win condition).
4. **Not trivial**: at least one bot takes damage (the patch must do *something*).
5. **Performance**: mean tick time under budget; entity count bounded (≤120 live entities).
6. **Rule bounds**: all `setRule` targets exist in the clamp table and values are in range (also clamped at runtime as defense in depth).
7. **Registration purity**: `apply()` performs no calls other than registration/reads (enforced by a recording proxy over `api` during a dry apply).
8. **Determinism**: two runs of the same bot+seed produce identical end-state hashes.

The pass/fail lines the player sees on the desk are these real checks, not theater.

### 6.5 Patch stack, rollback, persistence

- The patch stack is an ordered list of validated patch *sources* (v1…vn) plus each version's decision JSON and notes.
- **Hot-load** = construct next round's game instance from base + `apply()` replay of the full stack (registration purity makes this cheap and exact). There is no in-place mutation to undo.
- **Rollback** = rebuild with a shorter stack. One step, always available.
- **Persistence** = stack sources + telemetry summaries in `localStorage`. On revisit, the player gets a prompt: **이어하기 (continue) / 새 게임 (new session)**. A fresh browser profile (judges) always starts clean at v0. The per-session patch log is exportable (JSON/Markdown) at any time; ended sessions append to a local archive that the export includes.

## 7. Gemini access, key security, and quota

GitHub Pages is static, so the API key cannot ship to the client. A Cloudflare Worker (free tier) proxies calls:

- Key stored as a Worker secret; **paid-tier Gemini key with a hard billing cap**, valid through the announced judging end date + 2 weeks — not a "competition-period" key that dies before judges play (spec-review issue). Nightly dev e2e runs use a *separate* key so dev can never exhaust the judge quota.
- **Session tokens, not raw per-IP limits**: the Worker issues a session token on first request; limits are per-token (≤16 Gemini calls/session — worst case is 13, §6.3.1 — and ≤40k output tokens/session) with a generous per-IP burst so several judges behind one corporate NAT are never locked out.
- Request shape allowlist (our four prompt types only), CORS pinned to the Pages origin.
- **Proxy slow (>30s intermission cap)** → fallback deck patch, labeled `[offline patch]` (§9). **Proxy down/quota exhausted** → the whole session runs in labeled offline mode; the desk says so in-persona. Honesty is cheaper than being caught.
- Worker source is in the repo for full transparency.

Quota math (documented in tech doc): ≤11 calls × ~3k tokens/session ⇒ hundreds of judge sessions fit inside a modest hard cap.

## 8. AI pipeline inventory (for tech doc, deliverable #4)

Matches §6.3 exactly — four prompt programs at runtime, plus dev-time usage:

| # | Stage | Tool | Documented artifact |
|---|---|---|---|
| 1 | Play analysis, design decision + patch notes persona | Gemini flash (Designer prompt) | System prompt + example telemetry → decision JSON |
| 2 | Code generation | Gemini flash (Engineer prompt) | System prompt + §6.2 contract + example generated diff |
| 3 | Automated repair | Gemini flash (Repair prompt) | Failure report → fixed patch example |
| 4 | Session post-mortem | Gemini flash (Post-mortem prompt) | End-of-session retrospective sample |
| 5 | Self-testing | Local validator (AI-assisted design) | Invariant list + sample pass/fail logs + measured patch-failure rate |
| 6 | Fallback deck authoring | Gemini (dev time, pre-validated) | Deck patches labeled as pre-generated, with prompts |
| 7 | Dev-time AI usage | Claude Code / Copilot-class tools | How the engine itself was built with AI assistance |
| 8 | Sound (stretch) | AI-generated SFX (e.g., ElevenLabs SFX) | Prompts + licenses |

Every session's exported patch log (decisions, diffs, test results, notes) is appendix material for the PDF and live evidence for judges.

## 9. Error handling & fallbacks

- **Patch fails validation twice** (initial + one repair) → discard; desk shows an honest in-persona note ("patch reverted — rolled back to v(n)"); the **fallback deck** supplies that round's change instead: 8–10 pre-generated, pre-validated patches (AI-authored at dev time, §8 row 6), selected by simple telemetry rules, always labeled `[offline patch]` in the notes sidebar.
- **Pipeline exceeds the 30s intermission hard cap** → same fallback deck path; the in-flight result, if it eventually lands, is discarded (never applied late).
- **Runtime failure mid-round** (a patch callback throws or exceeds frame budget despite validation) → quarantine that entity/hook, log it, finish the round; the failure report feeds the next Designer call ("your Interceptor crashed; fix or drop it").
- **Proxy down / quota out** → labeled offline mode (§7).
- **Rollback** — §6.5; always one rebuild away.

## 10. Scope

### 10.1 Non-goals and de-scope order (cut from the top when behind)

1. AI-generated SFX (stretch; cut first)
2. English toggle (Korean-only is fine for NHN)
3. `grantPlayerAbility` / `addPickup` (patch space still rich without them)
4. Session post-mortem call
5. Local archive of past sessions (keep single-session export)

Never cut: Designer/Engineer/Repair pipeline, validator, desk UI with real diff view, fallback deck, reset control. Also v1 non-goals: runtime image generation (latency), cross-player shared state, mobile touch support, AI modification of engine/renderer internals.

### 10.2 Milestones (~4 weeks + slack)

| Week | Playable outcome | Gate |
|---|---|---|
| 1 | Base game + telemetry + **frozen §6.2 API contract** + validator harness with 3 bots | Fun for 90s; deterministic replays pass |
| 2 | Full pipeline live end-to-end: real Gemini patches applying between rounds (ugly UI is fine) | ≥5-round session completes; failure rate measured |
| 3 | Desk UI (diff view, staged reveal, notes persona), prompt tuning, proxy + session tokens, fallback deck | Patch failure rate <10%; happy-path intermission feels instant |
| 4 | Polish, persistence/reset, offline mode, judge-path smoke test, video, three PDFs | Full dry-run submission |

Prompt reliability is the unbounded-risk item — it gets dedicated tuning time in weeks 2–3 with the failure-rate metric tracked from the first live patch, and the §6.2 contract may only *shrink* after week 1 (shrinking the contract is the main reliability lever).

## 11. Demo video plan (30–60s)

1. 0–15s — Round 1: player dominates by circling; telemetry overlay briefly visible.
2. 15–30s — Desk: reasoning line, scrolling diff, tests going green, commit `v2 — counter camping`.
3. 30–45s — Round 2: the circling trick gets countered by whatever counter-enemy the AI actually shipped in that take; player dies; patch-notes sidebar shows the AI's actual notes.
4. 45–60s — Time-lapse of v2→v5 patch notes + a 3-second shot of the exported AI patch log.

All footage is genuine screen capture of real play — the competition forbids AI-manipulated/synthetic footage; ordinary editing (cuts between segments, a time-lapse) is permitted and used. Because AI behavior is nondeterministic, we record multiple full sessions and select the clearest take; every frame remains real play. If a beat doesn't occur naturally (e.g., no camping counter), we re-record rather than script the AI.

## 12. Testing strategy

- **Engine**: unit tests for simulation determinism (fixed seed → identical state hash), rule clamps, telemetry summarizer, AST gate (fixture sources that must be rejected: DOM, fetch, `Math.random`, `Date.now`, `eval`).
- **Validator**: fixture patches — good, crashing, unwinnable, trivial, slow, impure-apply, nondeterministic — each classified correctly.
- **Patch pipeline**: golden-file tests with recorded Gemini responses (no network in CI); JSON-schema validation on all four prompt outputs.
- **End-to-end**: scripted-bot session (5 rounds, live API, dev key) nightly; generated-patch failure rate tracked — this metric goes in the tech doc.
- **Judge-path smoke test**: fresh browser profile, Pages URL, no cache → playable round 1 in <5s on a mid laptop; second visit shows the continue/new-session prompt; **frame-time assertion** — while the in-round validator sims run in the Worker (§6.3.1), main-thread frame time on a low-core machine profile must stay under 16.7ms (no visible jank in the last 30s of a round).

## 13. Risks

| Risk | Mitigation |
|---|---|
| Generated patches fail too often | Small frozen API contract + repair pass + fallback deck; failure rate tracked from first live patch; contract shrinks (never grows) until <10% |
| Pipeline latency breaks pacing | In-round overlap (§6.3.1) makes the happy path zero-wait; 30s hard cap + fallback deck bounds the worst case |
| Quota exhausted / key dead at judging | Paid key with billing cap valid through judging + 2 weeks; separate dev key; per-session token caps; labeled offline mode as final floor |
| Judges suspect canned patches | Live patch log export, visible real validation, `[offline patch]` labeling of everything pre-generated |
| Scope overrun | §10.2 milestones with weekly gates and an explicit de-scope order (§10.1) |

## 14. Deliverables checklist (competition)

1. GitHub repo (public) + GitHub Pages build — engine source, Worker source, patch-log exports.
2. YouTube demo video per §11 — real gameplay capture, ordinary editing only.
3. Game intro PDF — pitch, controls, win condition, play URL, video link.
4. AI-usage tech doc PDF — §8 inventory, prompt templates, architecture diagram (§6), §6.3.1 latency table, measured patch failure metrics, §4.3 containment statement, asset licenses.
5. Team role PDF — per-member roles (skipped if solo entry).
