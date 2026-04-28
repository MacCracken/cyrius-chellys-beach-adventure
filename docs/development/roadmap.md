# cyrius-chellys-beach-adventure — Roadmap

> Milestone plan through v1.0 (pitch-ready). State lives in [`state.md`](state.md); this file is sequencing.

## Guiding objective

Ship a cascade-reel slot machine demo in Cyrius that is (a) commercially compelling enough to open doors at slot-manufacturer boardrooms, (b) technically clean enough to demo the Cyrius sovereignty thesis to cert labs, and (c) worthy of being a remembrance of Chelly.

All three load-bearing. None of them can be dropped.

## Milestones

### M0 — Scaffold (v0.1.0) — ✅ shipped 2026-04-24

- `cyrius init cyrius-chellys-beach-adventure`
- ADR 0001 (original-game-not-homage — IP posture)
- ADR 0002 (column-cascade Wild + Chelly / Mykala symbols + beach theme — game design)
- ADR 0003 (B2B commercial-platform-demo positioning — target audience + technical arguments)
- Private pet memory + names-carry-weight feedback memory (context capture)

### M1 — Core reel + RNG pipeline (v0.2.0)

*Proves Cyrius runs a slot machine + sigil-signed RNG works end-to-end.*

- `src/rng.cyr` — sigil-backed RNG pipeline: seed → signed sequence → consumable stream. Audit log captures seed + output + signature for every spin.
- `src/reel.cyr` — 5-reel × 3-row (or 4-row — TBD) grid; standard cascade-reel behavior (winning tiles clear, remaining tiles fall, new tiles drop from top)
- `src/paytable.cyr` — stub paytable with placeholder multipliers; abaco-validated line math
- `src/spin.cyr` — spin lifecycle: bet → RNG-consume → grid-fill → evaluate wins → cascade → repeat-until-no-wins → settle
- `src/main.cyr` — game loop, input handling (spin button), win display
- Placeholder assets — solid-color symbol sprites, basic grid layout
- Render via mabda; RNG via sigil

**Acceptance**: player can spin the reels, see standard cascade behavior on wins, see audit log capturing the RNG sequence with signatures. Spin is deterministic given a seed.

### M2 — Column-cascade Wild + full paytable + RTP validation (v0.3.0)

*The signature mechanic + the math-validation story.*

- Wild symbol with COLUMN-cascade behavior (entire column cascades atomically on Wild-inclusive winning combination; other columns cascade standard tile-cascade)
- Full paytable — low-tier (9/10/J/Q/K/A) + high-tier symbols (placeholder) + Wild + Scatter
- RTP validation via abaco — configurable target (94-96% industry-standard); validated via Monte-Carlo simulation + analytical paytable math
- Hit-frequency distribution validated — spins-between-wins + bonus-trigger-frequency within target
- Byte-identical build verification in CI — `CYRIUS_DCE=1 cyrius build` twice → hash-compare → CI gates on identical-ness

**Acceptance**: column-cascade Wild fires distinctively (visually and mechanically); full paytable is mathematically correct; RTP validated; byte-identical build gate in place.

### M3 — Bonus round + symbol roster finalization (v0.4.0)

*Bonus round is where the characters shine.*

- Bonus round implementation (candidate 3: Chelly-and-Mykala-running-down-the-beach progressive-track — final call at M3 planning)
- Scatter-triggered bonus entry (3+ scatters)
- Symbol roster finalized — all 6 low-tier + 4-6 high-tier + Wild + Scatter sprite-slots locked
- Bonus-round paytable validated via abaco
- Bonus-round determinism tests — same seed → same bonus outcome

**Acceptance**: bonus round plays end-to-end; both dogs on-screen during bonus; bonus math integrated into total RTP; full symbol roster final.

### M4 — Character art + music + SFX pass (v0.5.0)

- **Chelly running** — specific remembered pose, full-body, beach-sand motion-blur. Per ADR 0002 + private pet memory, this is memorial work — not generic dog-animation.
- **Chelly looking** — specific remembered pose, head-turn / ears-up / eyes-focused.
- **Mykala** variants — 1-2 poses, distinct silhouette from Chelly. Can evolve with real observation per private pet memory.
- Low-tier playing-card symbols in beach-theme material vocabulary (driftwood / beach-glass / polished-shell)
- Wild + Scatter symbol art (themes final at M4: candidate palm-frond / wave-crest for Wild, candidate sandcastle / beach-ball for Scatter)
- Beach parallax background: far horizon, mid-surf, near-sand, foreground-reel-structure (golden-hour warm palette)
- Subtle ambient animation: wave motion, distant gull, foreground sand-drift particles
- Music — original composition, slot-industry-feel celebration register, not sampling any incumbent slot
- SFX — reel-spin, reel-stop, cascade, win-celebration, bonus-trigger, Chelly-moment, Mykala-moment, bonus-track-step-landing
- LIGHT*OCEAN*STUDIOS splash-screen integrated

### M5 — Pitch-mode polish (v0.6.0)

*Preparing to actually pitch the thing.*

- Cross-platform byte-identical build verification on Linux x86_64 / aarch64 Pi / Apple Silicon / Windows PE — all four targets produce identical binary hashes
- Audit-log inspection tool — user can pull a spin-sequence audit log and verify RNG integrity independently
- Demo-loop video capture — 2-5 minute gameplay loop showing key mechanics (column-cascade, bonus round, character showcases)
- Pitch-deck-ready one-page technical comparison sheet (Cyrius-advantages-vs-incumbent-stacks — already in README but pitch-deck-formatted)
- Determinism test report — documented evidence that same-seed → same-outcome across platforms
- RTP final math report — paytable + bonus-math + total RTP + hit-frequency distribution, signed off

**Acceptance**: demo can be shown in a boardroom or cert-lab conversation cold, with video + live-demo + hash-verification + RNG-audit-replay all working.

### v1.0 — Pitch-ready (date TBD)

- All M1–M5 complete
- CI matrix green across all four platforms (byte-identical verified)
- Demo-mode polished
- **Ready to send** — when the pitch-window opens (manufacturer-contact dependent; no committed date)

Possible pitch-window candidates:
- **G2E (Global Gaming Expo, October — Las Vegas)** — major industry trade show; annual
- **ICE Gaming (February — London)** — European equivalent of G2E
- **Direct manufacturer outreach** — Konami / IGT / Scientific Games / Light & Wonder / Aristocrat corporate-development contacts
- **Certification lab preview** — GLI / BMM conversation before a manufacturer engages

## Post-v1.0 (contingent on manufacturer engagement)

These milestones only apply IF a manufacturer engages seriously:

- **Full GLI-11 / GLI-19 certification** — per-jurisdiction compliance work
- **TITO / accounting / jurisdiction-reporting integration** — platform plumbing
- **Player-tracking hooks** — manufacturer-specific integration
- **Responsible-gambling self-exclusion** — regulatory requirement in multiple jurisdictions
- **Cabinet-specific port** — manufacturer-specific hardware calibration
- **Multi-game-cabinet demo** — show kavach isolation with multiple titles on one Cyrius cabinet
- **Additional slot titles** — build out the platform's game library with manufacturer input

## What could derail this

- **No manufacturer interest** — B2B sales cycles are slow; demo landing doesn't mean a sale lands. Possible outcome: great pitch artifact, nobody buys. Fallback: demo becomes an article / conference-talk artifact instead of a product.
- **Regulatory complexity** — certification work after a manufacturer commits could be scope-heavy. Not a blocker for v1.0 (demo-only) but important for any real deployment.
- **Commercial licensing model for Cyrius-as-gaming-OS** — GPL-3.0 isn't standard for commercial gaming-industry software. Needs alternative-licensing-tier structure for platform adoption. Legal work required.
- **Character-art quality** — Chelly's specific-remembered-pose work requires care; if the character art doesn't land with the appropriate warmth, the remembrance-layer is wasted. Art direction review before M4 locks.
- **Attention / priority** — the rest of the Cyrius game library is retail-register and has its own summer-arc timing. Chelly's Beach Adventure is B2B-register; it competes for attention differently. Balance is required.

## Why this scope

Modest engineering scope compared to the cozy-sim cyrius-grapevine (which has NPC depth + quest engine + dialogue trees + real-time seasons). This game's engineering surface is narrower — reel state machine, RNG pipeline, paytable math, cascade logic, bonus round — all contained.

The difficulty lives in two places:

1. **Math correctness** — paytable + RTP + hit-frequency + bonus-math all need to be mathematically validated. abaco helps but the math-design is real design work.
2. **Character-art care** — Chelly's specific-remembered-self and Mykala's ongoing-living-self are not stock-sprite work.

The B2B pitch is the strategic multiplier. If this lands, Cyrius enters a $30B+ enterprise market. That's the unique upside of this project vs. the rest of the game library.

See [ADR 0001](../adr/0001-original-game-not-homage.md), [ADR 0002](../adr/0002-cascade-column-not-tile-chelly-mykala-symbols.md), [ADR 0003](../adr/0003-b2b-commercial-platform-demo-positioning.md).
