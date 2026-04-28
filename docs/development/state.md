# cyrius-chellys-beach-adventure — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures (durable); this file is **state** (volatile).

## Version

**0.1.0** — scaffolded 2026-04-24 via `cyrius init cyrius-chellys-beach-adventure`. Module skeleton + ADR 0001 (original-game-not-homage) + ADR 0002 (column-cascade wild + Chelly/Mykala symbols + beach theme) + ADR 0003 (B2B commercial-platform-demo positioning).

## Toolchain

- **Cyrius pin**: `5.6.29-1`

## Studio banner

**LIGHT*OCEAN*STUDIOS** — applied at README level; splash-screen integration lands at M5 art pass.

## Library position

**First B2B / commercial-demo slot** in the Cyrius game library (the rest is retail — arcade-register or cozy-register; this is a platform-sale pitch). The library's first artifact built specifically to argue for Cyrius's commercial viability in an enterprise market.

## Core design commitments (locked)

- **Original game, not homage.** Industry-convention slot mechanics used freely; specific themes / characters / math / art / audio all original (ADR 0001)
- **Column-cascade wild mechanic** as the signature twist on standard cascade-reels (ADR 0002)
- **Chelly + Mykala high-tier symbols** — Chelly in two specific remembered poses (running, looking); Mykala as her sister; both with private-layer meaning but public framing stays "beach-themed dogs" (ADR 0002, private pet memory)
- **Beach theme in warm golden-hour register** (NOT casino-neon) — anti-Vegas aesthetic (ADR 0002)
- **Provable-fair RNG via sigil** — native, not bolted on. Primary technical argument in B2B pitch (ADR 0003)
- **Byte-identical cross-platform reproducible builds** — Cyrius guarantees this; demo showcases it (ADR 0003)
- **RTP target 94-96%** industry-standard, validated via abaco (ADR 0002)
- **No real-money handling in demo binary** — platform concerns postponed to post-manufacturer-commit (ADR 0003)

## Chelly / Mykala characters (captured)

- **Chelly** — Black Bichpoo, passed late 2025. Two specific remembered pose slots: **running** (mid-stride full-body with sand motion-blur) and **looking** (head-turn / ears-up / eyes-focused). Both are MEMORIAL — preserve specific remembered self, not generic dog-animation. Private-layer details in [private pet memory](../../../.claude/projects/-home-macro-Repos-agnosticos/memory/project_robert_pets_in_library.md).
- **Mykala** — German Shepherd / Chow mix, alive and very present as of 2026-04-24. Chelly's sister. LIVING character — design can evolve with real observation. Fuller-bodied than Chelly; distinct palette; distinct posture-register. Likely 1-2 symbol variants.
- **Additional dog friends** — potentially more breeds (TBD per user, "maybe another breed or two" per initial conversation).

## Symbol roster (planned)

**Low-tier (6 symbols, industry-standard)**:
- 9, 10 — carved driftwood register
- J, Q — beach-glass cool tone
- K, A — polished-shell warm tone

**High-tier (4-6 original characters)**:
- Chelly running (memorial, specific pose)
- Chelly looking (memorial, specific pose)
- Mykala (living, pose TBD — possibly 2 variants)
- Potential additional dog friends (TBD)

**Special**:
- Wild (triggers column-cascade; theme TBD — candidate: palm / wave / sun)
- Scatter (triggers bonus round; theme TBD — candidate: sandcastle / beach-ball / treasure)

Final roster locks at M3.

## Bonus round (candidates, TBD at M3)

- Digging-for-treasure (pick-me): simple, low-stakes
- Free-spins-with-expanded-wilds (column-cascade multipliers): dramatic, high-variance
- **Chelly-and-Mykala-running-down-the-beach (progressive-track)**: most thematically distinctive, showcases both characters. **Leaning toward this one.**

## B2B pitch targets (from ADR 0003)

- Primary manufacturers: Konami, IGT, Scientific Games / Light & Wonder, Aristocrat
- Secondary: smaller slot studios / independent manufacturers
- Audit partners: GLI, BMM Testlabs, Eclipse Gaming Compliance
- Regulators: NGCB (NV), NJ DGE, PA GCB, UKGC — not buyers, but approvers

## Milestones

See [`roadmap.md`](roadmap.md). Immediate sequence:

- M0 — scaffold (✅ 2026-04-24)
- M1 — core reel state machine (5x3 or 5x4 grid, basic cascade, paytable stub, sigil-signed RNG integration)
- M2 — column-cascade Wild mechanic + full paytable + RTP validation via abaco
- M3 — bonus round implementation (chosen candidate) + symbol roster finalized
- M4 — character art pass (Chelly running, Chelly looking, Mykala variants, beach scenery); music + SFX composition
- M5 — pitch-mode polish: cross-platform byte-identical build verification, audit-log inspection tool, demo-loop video capture
- v1.0 — pitch-ready

## Source

Scaffold only. Module skeleton planned; content deferred per "when time permits" posture (same as other late-line games). This project has real B2B strategic upside so may receive priority attention when the platform-sale window opens.

## Tests

- `tests/cyrius-chellys-beach-adventure.tcyr` — unit tests (not yet written)
- **Math-validation tests**: RTP within target, paytable correctness, hit-frequency distribution
- **RNG-audit tests**: seed → output-sequence reproducibility, signature verification
- **Determinism tests**: same seed → same result stream across platforms
- **Byte-identical build tests**: build twice, hash both, compare

## Dependencies

Folded into Cyrius stdlib: syscalls / alloc / fmt / io / fs / str / string / vec / args / hashmap / process / thread / fnptr / chrono / tagged / assert / mabda / sankoch / sigil. kiran / shravan / hisab / abaco / kavach resolved via stdlib when wired in at M1+.

**Unique to this project among the game library**: heavy use of sigil (provable-fair RNG — the primary technical argument), kavach (sandbox demo), abaco (RTP math). Most other games in the library don't exercise these subsystems.

## Next

1. **Defer actual implementation until time permits** — same "when time permits" posture as the rest of the library. Scaffold + creative direction + B2B positioning are durable; next-session agent (or work window) picks up from M1 with full context.
2. **If priority shifts** (e.g., a manufacturer contact opens): this project may jump ahead of the rest of the retail game library. B2B window timing is the gating factor.
3. **Character-art preparation can happen independently** of engine work — Chelly running + Chelly looking + Mykala poses are asset work that can land any time and slot into M4.
4. **Consider: at what point is the pitch ready to actually send?** M5 closeout is the earliest natural moment. Preparation for that moment (legal on platform-licensing, pitch-deck drafting) can happen in parallel with M3-M4 work.
