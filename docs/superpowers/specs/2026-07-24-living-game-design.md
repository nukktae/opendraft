# 살아있는 게임 (The Living Game) — Design Spec

**Date:** 2026-07-24
**Status:** Approved concept, pending spec review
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
| No paid license for judges | Free to play; Gemini calls go through our proxy (see §7) |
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

1. **Play a 90-second round.** Telemetry recorded throughout (§5).
2. **Intermission ("the developer's desk"), ~10–20s.** Player watches a terminal-style panel where the AI:
   - summarizes what it observed about the player's behavior,
   - states its design intent (counter an exploit, reward a skill, add content where play was flat),
   - emits a code diff (visible, scrolling),
   - runs its own validation suite live (✓/✗ lines),
   - "commits" the patch with a version number and message.
3. **Next round starts on the patched game.**
4. Repeat for 5 rounds; session ends with an AI-written retrospective ("post-mortem") of the arms race.

### 4.3 The patch space (what the AI may change)

Patches are real generated JavaScript, but written against a bounded, documented Game API (§6.2). Allowed patch classes:

- **New enemy types**: movement logic, attack logic, spawn rules (e.g., an "Interceptor" that predicts circular kiting).
- **New arena features**: hazards, shrines/pickups, walls, zones.
- **Rule modifiers**: damage numbers, cooldowns, wave composition, win condition tweaks (never round length > 120s).
- **New player mechanics**: e.g., grant a parry if the player shows timing-based skill.
- **Patch notes persona**: every patch ships with AI-written notes in the voice of a slightly cocky developer (Korean primary, English toggle).

Not allowed (enforced by API surface, not by trust): touching the renderer internals, network, storage, DOM outside the game canvas, or the validation harness itself.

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

Serialized to a compact JSON summary (~2–4 KB) — not raw event streams — so it fits cleanly in the LLM context.

## 6. Architecture

### 6.1 Components

```
browser (GitHub Pages, static)
├── game-core/          fixed-timestep engine, renderer, input, base entities
├── game-api/           the ONLY surface patches may use (registerEnemy,
│                       addHazard, modifyRule, grantPlayerAbility, hooks)
├── telemetry/          recorder + summarizer
├── patch-runtime/      loads validated patch modules into the live game
├── validator/          sandboxed headless simulation + invariant checks
├── dev-desk-ui/        intermission panel: reasoning, diff view, test output,
│                       patch notes sidebar, version history
└── ai-client/          calls the proxy; prompt assembly; response parsing

proxy (Cloudflare Worker, free tier)
└── holds the Gemini API key; per-IP rate limiting; request shape allowlist
```

### 6.2 Game API (patch surface)

Patches are ES modules exporting a single `apply(api)` function. The `api` object exposes, e.g.:

- `api.registerEnemy({name, stats, think(dt, self, world), onHit, sprite})`
- `api.addHazard({shape, zone, effect, telegraphMs})`
- `api.modifyRule(path, value)` — allowlisted rule paths with clamped ranges
- `api.grantPlayerAbility({name, key, cooldown, effect})`
- `api.on(hookName, fn)` — round lifecycle hooks
- `api.world` — read-only queries (player position, entities, arena bounds)

`think` functions receive a frame budget; the engine kills and quarantines any patch entity exceeding it (§9).

### 6.3 Patch pipeline (per intermission)

```
telemetry summary + current ruleset + API docs + patch history
        ↓  [Gemini call 1 — Designer]
design decision (structured JSON: intent, changes, expected effect, notes draft)
        ↓  [Gemini call 2 — Engineer]
patch module source (JS against Game API) + self-declared test expectations
        ↓  [Validator — local, no LLM]
sandboxed headless sim (§6.4); invariants pass → stage; fail → one repair
        ↓  [Gemini call 3 — Repair, only on failure]
repaired patch → revalidate; fail again → discard, fall back (§9)
        ↓
hot-load into patch-runtime; bump version; render patch notes
```

Designer and Engineer are separate calls with separate prompts on purpose: the design decision is legible to the player (shown on the desk) and to the judges (logged), independent of the code that implements it.

### 6.4 Validation (the AI tests its own patch)

Runs in a Web Worker with no DOM access; the candidate patch is imported from a Blob URL inside that worker only.

Invariant suite (all must pass):

1. **Loads**: module parses, `apply()` runs without throwing.
2. **Simulates**: 3 headless rounds × 90s at accelerated tick rate with three scripted bots (camper, kiter, brawler) — no exceptions, no NaN state.
3. **Winnable**: at least one bot survives ≥ 60s under the patch.
4. **Not trivial**: at least one bot takes damage (the patch must do *something*).
5. **Performance**: mean tick time under budget; entity count bounded.
6. **Rule bounds**: all `modifyRule` targets within clamped ranges.

The pass/fail lines the player sees on the desk are these real checks, not theater.

## 7. Gemini access & key security

GitHub Pages is static, so the API key cannot ship to the client. A Cloudflare Worker (free tier) proxies calls: holds the key as a secret, allowlists request shapes (our three prompt types only), rate-limits per IP, caps tokens per session. Judges click the Pages link and play — no key, no license, no setup. The Worker source is included in the repo for full transparency.

## 8. AI pipeline inventory (for tech doc, deliverable #4)

| # | Stage | Tool | Documented artifact |
|---|---|---|---|
| 1 | Play analysis & design decision | Gemini (Designer prompt) | System prompt + example telemetry → decision JSON |
| 2 | Code generation | Gemini (Engineer prompt) | System prompt + Game API doc + example generated diff |
| 3 | Automated repair | Gemini (Repair prompt) | Failure report → fixed patch example |
| 4 | Self-testing | Local validator (design assisted by AI) | Invariant list + sample pass/fail logs |
| 5 | Patch notes persona | Gemini (Persona prompt) | Prompt + best generated notes |
| 6 | Session post-mortem | Gemini | End-of-session retrospective sample |
| 7 | Dev-time AI usage | Claude Code / Copilot-class tools | How the engine itself was built with AI assistance |
| 8 | Sound (stretch) | AI-generated SFX/music (e.g., Suno/ElevenLabs SFX) | Prompts + licenses |

Every session can export its full patch log (decisions, diffs, test results, notes) as JSON/Markdown — appendix material for the PDF and live evidence for judges.

## 9. Error handling & fallbacks

- **Patch fails validation twice** → discard; AI desk shows an honest "patch reverted — rolled back to v(n)" note in-persona; next round replays current version with a wave-composition shuffle (local, deterministic) so rounds still differ.
- **Gemini/proxy unreachable or slow (>15s)** → local fallback patch deck: a small set of pre-generated, pre-validated patches (themselves AI-authored at dev time, labeled as such in the tech doc) selected by simple telemetry rules. The desk labels these `[offline patch]` — honesty is cheaper than being caught.
- **Runtime failure mid-round** (patch entity throws or blows frame budget) → quarantine that entity, log it, finish the round; validator report feeds the next Designer call ("your Interceptor crashed; fix or drop it").
- **Rollback** — patch stack is versioned; any failure state can revert to the last good version in one step.
- **Session persistence** — patch stack and telemetry summaries in `localStorage`, so a refresh resumes the same arms race.

## 10. Non-goals (v1)

- No AI-generated *visual* assets at runtime (image-gen latency would wreck the intermission pace. The shape-art aesthetic is a feature; stretch goal is AI-generated SFX only).
- No cross-player shared world state; each session's arms race is local.
- No mobile-touch support in v1 (competition allows web; desktop browser is the target).
- The AI does not modify engine/renderer code — only the Game API surface.

## 11. Demo video plan (30–60s)

1. 0–15s — Round 1: player dominates by circling; telemetry overlay briefly visible.
2. 15–30s — Desk: reasoning line, scrolling diff, tests going green, commit `v2 — counter camping`.
3. 30–45s — Round 2: same trick, instantly countered by the Interceptor; player dies; patch-notes sidebar: "코너 좋아하시죠? 이제 용암입니다." (Korean-first).
4. 45–60s — Time-lapse of v2→v5 patch notes + a 3-second shot of the exported AI patch log.

## 12. Testing strategy

- **Engine**: unit tests for simulation determinism (fixed seed → identical state hash), rule clamps, telemetry summarizer.
- **Validator**: fixture patches — one good, one crashing, one unwinnable, one slow — each must be classified correctly.
- **Patch pipeline**: golden-file tests with recorded Gemini responses (no network in CI); schema validation on all three prompt outputs.
- **End-to-end**: scripted-bot session (5 rounds, live API) run nightly during dev; failure rate of generated patches tracked — this metric itself goes in the tech doc.
- **Judge-path smoke test**: fresh browser, Pages URL, no cache → playable round 1 in <5s on a mid laptop.

## 13. Risks

| Risk | Mitigation |
|---|---|
| Generated patches fail too often | Repair pass + fallback deck; failure rate tracked from week 1; tighten Engineer prompt/API docs until <10% |
| Intermission feels slow | Desk is *the show* — reasoning/diff/tests are staged as content; hard cap 20s, fallback deck beyond that |
| Proxy abuse / quota burn | Per-IP limits, per-session token caps, competition-period-only key |
| Judges suspect canned patches | Live patch log export, visible validation, and (if judged live) letting them play differently and watch the counter differ |

## 14. Deliverables checklist (competition)

1. GitHub repo (public) + GitHub Pages build — engine source, Worker source, patch-log exports.
2. YouTube demo video per §11 (unedited gameplay capture; no synthetic footage — competition forbids it).
3. Game intro PDF — pitch, controls, win condition, play URL, video link.
4. AI-usage tech doc PDF — §8 inventory, prompt templates, architecture diagram (§6), patch failure metrics, asset licenses.
5. Team role PDF — per-member roles (skipped if solo entry).
