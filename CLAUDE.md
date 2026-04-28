# cyrius-chellys-beach-adventure — Claude Code Instructions

> **Core rule**: this file is **preferences, process, and procedures** — durable rules that change rarely. Volatile state (current version, milestone status, symbol count, RTP target, bonus-round count) lives in [`docs/development/state.md`](docs/development/state.md). Do not inline state here.
>
> **Agent: before touching this project, read [project_robert_pets_in_library.md](../../memory/project_robert_pets_in_library.md) in the private memory.** This project carries private-layer weight that affects every character-design decision. Proceed with care.

## Project Identity

**cyrius-chellys-beach-adventure** — 2.5D cascade-reel slot machine in Cyrius.

- **Type**: Binary (game), also a **B2B platform demonstration artifact**
- **License**: GPL-3.0-only
- **Language**: Cyrius
- **Version**: `VERSION` at project root is source of truth
- **Genesis repo**: [agnosticos](https://github.com/MacCracken/agnosticos)
- **Studio banner**: LIGHT*OCEAN*STUDIOS

## Two simultaneous purposes (both load-bearing)

### 1. B2B commercial demo

This game is designed as a **carrier-wave** for pitching Cyrius as a secure gaming-industry operating system to Konami / IGT / Scientific Games / Light & Wonder / Aristocrat and the certification labs (GLI / BMM / Eclipse) they work with. Every technical decision is in service of that pitch:

- Zero-dep Cyrius toolchain = smaller audit surface than any Linux-based slot-OS
- Byte-identical cross-platform builds = reproducible QA, tamper-evident audit
- sigil provable-fair RNG = native capability, not bolted on
- kavach sandboxing = game-to-game isolation on cabinet
- abaco RTP math = first-party math verification

**This is a $30B+ enterprise market.** The game IS the argument.

### 2. Personal remembrance

Chelly's Beach Adventure honors **Chelly**, Robert's Black Bichpoo who passed late 2025. Chelly's specific remembered poses (running, looking) appear as high-tier symbols. Her sister **Mykala** (German Shepherd/Chow mix, alive) appears alongside. This layer is PRIVATE — public framing is "beach-themed slot demo starring two dog characters." Remembrance-layer surfacing in public copy is Robert's explicit decision at release-time, not a default.

**Both purposes coexist. Neither diminishes the other.** People grieve through making things; commercial arguments land harder when they carry real meaning. Hold both.

## Goal

Ship a cascade-reel slot demo that is (a) commercially compelling enough to open doors at slot-manufacturer boardrooms, (b) technically clean enough to demo the Cyrius sovereignty thesis to cert labs, and (c) worthy of being a remembrance of Chelly.

## Current State

> Volatile state lives in [`docs/development/state.md`](docs/development/state.md).

## Scaffolding

Scaffolded 2026-04-24 via `cyrius init cyrius-chellys-beach-adventure`.

## Quick Start

```bash
cyrius deps
cyrius build src/main.cyr build/cyrius-chellys-beach-adventure
cyrius test src/test.cyr
CYRIUS_DCE=1 cyrius build src/main.cyr build/cyrius-chellys-beach-adventure
```

## Key Constraints

- **Slot MECHANICS are industry-convention (not IP-infringement).** Cascade-reels, wild-cascades, free-spins bonus, paytable structure are standard across the industry and not owned by any manufacturer. We use them freely. See ADR 0001.
- **Slot THEMES / specific-game art / mathematical-structure are IP.** We don't copy Konami's Chili Chili Fire, IGT's Cleopatra, Aristocrat's Lightning Link, etc. Our theme + characters + art + audio + math are original. See ADR 0001.
- **Column-cascade (not tile-cascade) is our signature mechanical twist.** Wilds trigger whole-column cascades, not individual-tile cascades. See ADR 0002. This is the thing that distinguishes the demo as "designed" rather than "commodity."
- **Chelly's remembered behaviors are preserved, not genericized.** "Chelly running" and "Chelly looking" are specific animation slots for specific remembered poses. Do NOT paint over them with generic dog-sprite work. See private pet memory.
- **Mykala is alive. Her design can evolve with real observation.** Don't treat her as memorial; she's a living character who happens to be in the game.
- **Provable-fair RNG via sigil is the primary technical argument.** Every RNG-consuming code path uses sigil-signed sequences. This is non-negotiable — it's the whole point.
- **Reproducible builds are audit-critical.** Byte-identical output across builds; no timestamp embedding, no non-deterministic ordering, no environment-dependent behavior.
- **Deterministic game behavior given a seed.** Given the same seed, the game produces the same sequence of results. Cert labs audit this; we ship with it.
- **RTP (Return-To-Player) mathematically validated via abaco.** Target 94-96% range (industry-standard); configurable per build; validated before release.
- **No real-money handling in the demo binary.** No accounting integration, no TITO, no jurisdiction-reporting, no player-tracking hooks. Those are platform concerns for AFTER a manufacturer commits.
- **No FFI.** Same rule as rest of AGNOS.

## Development Process

### Work Loop

1. Pick next item from `docs/development/roadmap.md`
2. Implement against mabda / kiran / sigil / kavach / abaco / shravan
3. `cyrius build` → `cyrius test` → run binary
4. Math-validate RTP + paytable via abaco before merging any mechanics change
5. Verify byte-identical build output via `CYRIUS_DCE=1 cyrius build` twice
6. Update CHANGELOG + `state.md` on milestone boundary

### Closeout Pass

1. Full test suite green
2. RTP mathematical validation within configured target
3. RNG sequence signature verification via sigil
4. Byte-identical build verification (two builds produce identical binaries)
5. Manual multi-session playthrough (minimum 1000 spins, verify cascade-wild mechanic reads well, bonus round triggers correctly)
6. `cyrius lint` clean
7. Version triple in sync

## Key Principles

- **The demo is the argument.** Every technical decision serves the platform-sale pitch. If a feature doesn't make the sovereignty / auditability / reproducibility story stronger, it's optional.
- **Provable-fair is NOT an afterthought.** It's the first architectural decision, not the last. Every RNG touchpoint uses sigil from day one.
- **Chelly's specific self is preserved, not abstracted.** Her running gait, her looking posture — these are remembered specifics, not generic dog-sprite slots.
- **Column-cascade is the signature.** When the mechanic fires, it should feel distinctive — not like every other cascade-reel slot.
- **Beach theme is warm, not corporate.** Casino slot art often defaults to glitzy-gold-Vegas register. We're warm sand, gentle surf, real-dog charm. The cozy-register even in a casino title is a competitive distinction.

## Rules (Hard Constraints)

- **Read genesis repo CLAUDE.md first**
- **Read private pet memory first**: `~/.claude/projects/-home-macro-Repos-agnosticos/memory/project_robert_pets_in_library.md`
- **Do not commit or push** — user handles git
- **NEVER use `gh` CLI** — curl to GitHub API only
- **Never treat Chelly as a generic pet-mascot.** Memorial layer is load-bearing.
- **Never surface the private remembrance layer in public artifacts** without explicit user opt-in. Public framing = "beach-themed slot demo." That's the default.
- **Never mention Chelly's passing, Alex's friend, or the three-generational naming lineage in public artifacts.** Private by default; user-opt-in only.
- **No incumbent-manufacturer asset references** in code / comments / assets (no Konami / IGT / Scientific Games / etc. named slot mechanics, character mascots, or math patterns).
- **No real-money plumbing.** Demo only.
- **No ML-generated assets.** Especially not ML-generated dog images trained on any dog-image dataset.
- **No FFI, no ROM-derived anything.**
- **Do not inline volatile state in this file.**

## Docs

- [`docs/adr/`](docs/adr/) — ADR 0001 (original-game-not-homage), ADR 0002 (column-cascade mechanic + symbol roster), ADR 0003 (B2B commercial-demo positioning)
- [`docs/architecture/`](docs/architecture/) — non-obvious invariants (RNG pipeline, cascade state machine, paytable encoding, determinism guarantees)
- [`docs/design/`](docs/design/) — character / symbol / beach-theme / audio direction
- [`docs/development/roadmap.md`](docs/development/roadmap.md), [`state.md`](docs/development/state.md)

## CHANGELOG Format

Keep a Changelog. RTP / paytable changes get a **Math** subsection. RNG / determinism changes get an **Audit** subsection. Character-art updates get a **Characters** subsection. Platform-pitch-relevant changes get a **Demo** subsection.
