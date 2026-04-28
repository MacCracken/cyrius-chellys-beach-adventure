# cyrius-chellys-beach-adventure

> *Chelly's Beach Adventure* — 2.5D cascade-reel slot machine in Cyrius.
> A **LIGHT\*OCEAN\*STUDIOS** production.

---

## What this is

A 2.5D cascade-reel slot machine game starring **Chelly** (a Black Bichpoo) and her sister **Mykala** (a German Shepherd / Chow mix) on a sunlit beach. Modern slot mechanicism: cascade-reels with column-cascade wilds, scatter-triggered bonus rounds, standard 9-10-J-Q-K-A low-tier symbols paired with original beach-themed high-tier character symbols.

Under the carrier-wave game is a **B2B platform demonstration**: Chelly's Beach Adventure is designed to pitch Cyrius as a secure, sovereign, audit-ready gaming-industry operating system to manufacturers currently running their floors on embedded Linux / Windows / QNX stacks.

## The pitch (B2B positioning — the real purpose)

Slot machines on casino floors are mission-critical systems: they handle real money, are regulated down to the RNG byte, and sit inside extensive supply chains (kernel + userland + libraries + drivers + firmware + middleware) that certification labs (GLI, BMM, Eclipse) have to audit line-by-line before the machine can run on the floor.

Cyrius offers structural advantages over the incumbent stacks:

| Incumbent slot-OS problem | Cyrius advantage |
|---------------------------|------------------|
| Massive supply-chain surface (Linux kernel + libc + glibc + dozens of libs) | **Zero-dep 29KB Cyrius compiler**, no external deps — there's nothing to audit beyond the sovereign stack |
| Build reproducibility is fragile (different CI runs produce different binaries) | **Byte-identical cross-platform builds** — reproducible QA, tamper-evident audit |
| Provable-fair RNG requires bolting cryptographic primitives onto the stack | **sigil is native** — cryptographic signing of RNG sequences is a built-in Cyrius capability, not an add-on |
| Game-to-game isolation requires additional security layers | **kavach sandbox** provides game-state isolation natively |
| Attack surface scales with library count | **Smaller attack surface than any Linux-based slot-OS** |
| Certification-lab re-audits are expensive per platform | **Cross-platform byte-identical builds** mean one audit covers Linux / Windows / Apple Silicon / aarch64 |

The game IS the argument: *if this runs clean on a reproducible sovereign stack with native provable-fair RNG, imagine your whole floor on it.* Target audience: **Konami / IGT / Scientific Games / Light & Wonder / Aristocrat** and the certification labs those manufacturers work through.

## The game (what the demo actually is)

### Core mechanic: cascade-reel with column-cascade wild

- **5-reel grid** (industry-standard; expandable to 6 if design calls for it). 3 or 4 rows per reel.
- **Cascade-reels**: winning combinations clear; remaining symbols fall; new symbols fill from the top. Sustained-win cascades are the signature mechanic.
- **Wild symbol activates COLUMN-cascade**, not tile-cascade. When a Wild lands, the entire column cascades as a unit — all tiles in that column fall together, refilled as a column. This is the game's distinctive mechanical twist on generic cascade-reels and the thing that makes the demo read as "designed" rather than "commodity slot."
- **Scatter triggers bonus round** — typical 3+ scatters launches a free-spins or pick-me bonus round.
- **Paytable + RTP** — configurable Return-To-Player (industry-standard 94-96% target). Mathematical validation via abaco.

### Symbol roster

**Low-tier (standard playing card symbols, 9 through Ace)**:
- 9, 10, J, Q, K, A — rendered in beach-theme register (driftwood wood-grain, beach-glass colors) but mechanically standard

**High-tier (original beach / dog characters)**:
- **Chelly running** — Chelly mid-stride, full-body, beach-sand motion-blur behind her. A specific remembered pose; not generic dog-running art.
- **Chelly looking** — Chelly head-turn / ears-up / eyes-focused. Another specific remembered pose; the look she gave.
- **Mykala** — German Shepherd / Chow mix character, distinct silhouette. Fuller-bodied than Chelly; different color palette; different posture-register. (Additional Mykala symbol variants TBD — she has her own on-screen moments.)
- Potential additional friends — other breeds / characters TBD. Beach-theme appropriate.
- **Wild** — themed as a beach-signature (shell / palm / wave?), triggers the column-cascade mechanic.
- **Scatter** — themed as a beach-signature distinct from Wild (sandcastle / beach-ball / treasure?), triggers bonus round.

### Bonus round (shape TBD)

Beach-themed bonus round to be designed in detail at M3. Candidate shapes: digging-for-treasure (pick-me), free-spins-with-expanded-wilds (cascade-multipliers), Chelly-and-Mykala-running-down-the-beach (progressive-track).

## What this isn't

- **Not a consumer retail game.** This is a commercial demo for B2B platform sales. It's not going on Steam or an app store. It's a carrier-wave artifact shown in boardrooms + cert labs + GLI conferences.
- **Not gambling infrastructure shipped to end-users.** No real-money handling in the demo binary. No integration with accounting systems, jurisdiction-reporting, TITO ticketing, player-tracking, responsible-gambling frameworks. Those integrations live on the *platform* (Cyrius + sigil + kavach) and get proven AFTER a manufacturer commits.
- **Not IP-infringing on existing slot themes.** We don't copy Konami's Chili Chili Fire, IGT's Cleopatra, Scientific Games's Monopoly titles, etc. Slot MECHANICS (cascade-reels, wild-cascades, free-spins bonus) are industry-convention. Specific THEME / characters / art / audio / mathematical-structure are original.
- **Not a reveal of private information.** The specific meaning the Chelly + Mykala characters carry for their creators is a private layer. Public framing is "beach-themed slot demo starring two dog characters." Whether the creators choose to publicly attribute the characters to real dogs is their call at release time, not a default.

## Tech stack (via Cyrius stdlib)

- **Render**: `mabda` (GPU 2.5D reel rendering, cascade animations, bonus-round scenes, beach parallax)
- **Engine**: `kiran` (input, scene, reel state machine)
- **Audio**: `shravan` (slot-industry-feel celebration music, bonus fanfare, SFX)
- **Math**: `hisab` + `abaco` (hisab for transforms; abaco for RTP + paytable + expected-value math)
- **Provable-fair RNG**: `sigil` — **the primary technical argument.** RNG sequences are cryptographically signed; manufacturer / cert-lab / regulator / player can all verify a spin was fair. Native to Cyrius, not bolted on. This is the single biggest platform-sale advantage over incumbent slot OSes.
- **Game isolation**: `kavach` — demonstrates the multi-game-on-one-cabinet isolation story casino manufacturers need
- **Save / session state**: `sankoch` + `sigil` (compressed + integrity-hashed session state)

## Regulatory context (for context, not compliance)

**Not a certified slot.** Full GLI-11 / GLI-19 certification comes after a manufacturer commits to the platform. For the demo, we need:

- Reproducible binary (byte-identical build)
- Deterministic game behavior given a seed
- Signed / verifiable RNG output stream
- Mathematical validation (RTP within configured target)
- Audit log of game events

...which is exactly what Cyrius's sovereign stack provides natively. The demo makes the argument; certification happens per-jurisdiction / per-manufacturer after.

## License

GPL-3.0-only for the game source. Cyrius platform licensing terms (for commercial gaming-industry adoption) are separate — a manufacturer-partnership conversation, not an open-source decision.

## See also

- [ADR 0001](docs/adr/0001-original-game-not-homage.md) — slot mechanics as industry-convention; original game design; no IP-infringement on existing slot themes
- [ADR 0002](docs/adr/0002-cascade-column-not-tile-chelly-mykala-symbols.md) — column-cascade wild mechanic; Chelly / Mykala symbol roster; beach theme
- [ADR 0003](docs/adr/0003-b2b-commercial-platform-demo-positioning.md) — B2B commercial-platform-demo positioning; regulatory framing; provable-fair RNG as primary technical argument
- [CLAUDE.md](CLAUDE.md) — agent working context
- [docs/development/state.md](docs/development/state.md) — current state
- [docs/development/roadmap.md](docs/development/roadmap.md) — milestone plan

---

*Part of [AGNOS](https://github.com/MacCracken/agnosticos). Cyrius game library: [cyrius-doom](https://github.com/MacCracken/cyrius-doom), [cyrius-braid](https://github.com/MacCracken/cyrius-braid), [cyrius-bb](https://github.com/MacCracken/cyrius-bb), [cyrius-nba-jam](https://github.com/MacCracken/cyrius-nba-jam), [cyrius-stellar-swarm](https://github.com/MacCracken/cyrius-stellar-swarm), [cyrius-sunset-drive](https://github.com/MacCracken/cyrius-sunset-drive), [cyrius-super-plumber-twins](https://github.com/MacCracken/cyrius-super-plumber-twins), [cyrius-grapevine](https://github.com/MacCracken/cyrius-grapevine), [encom-hits](https://github.com/MacCracken/encom-hits).*
