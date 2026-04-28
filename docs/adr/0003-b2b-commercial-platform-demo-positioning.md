# 0003 — B2B commercial platform-demo positioning

**Status**: Accepted
**Date**: 2026-04-24

## Context

cyrius-chellys-beach-adventure is not a retail consumer game. It's a **commercial demonstration artifact** designed to pitch Cyrius as a secure, sovereign, audit-ready operating system to the slot-machine industry.

The slot-machine industry is structurally ready for this pitch:

- **Scale**: $30B+ annual global market (commercial + tribal casinos + online + VLT)
- **Stack fragility**: most modern slot machines run embedded Linux, Windows CE/IoT, or proprietary OSes — each with supply-chain surface, each with certification-lab exposure, each with tamper-evidence gaps.
- **Regulatory pressure**: GLI-11 (US commercial + tribal), GLI-19 (online gaming), NGCB (Nevada), NJGE (New Jersey), UKGC, EGBA (EU), and jurisdiction-specific regulators all require audit-ready software. Every library in the stack gets line-audited. Supply-chain reduction is measurable regulatory value.
- **Certification cost**: full certification of a new game / platform combination costs $100K-$1M+ depending on jurisdiction spread. Cross-platform byte-identical builds (a Cyrius native capability) reduce per-jurisdiction re-certification cost significantly.
- **Provable-fair RNG**: legally required in every regulated jurisdiction. Most incumbent stacks bolt this on; Cyrius's sigil integrates it natively.

This ADR locks the B2B-demo positioning and the technical arguments the demo is making.

## Decision

### Positioning

cyrius-chellys-beach-adventure is pitched as:

> **"A 2.5D cascade-reel slot machine that demonstrates Cyrius as a secure, sovereign gaming-industry operating system — ready to run on any cabinet with a smaller attack surface, reproducible builds, and native provable-fair RNG."**

**Target audience** (in priority order):

1. **Konami Gaming** — Japanese-parent, strong Asia / US presence, innovation-open
2. **International Game Technology (IGT)** — largest US manufacturer, extensive EGM installed base
3. **Scientific Games / Light & Wonder** — post-split L&W owns the game portfolio; Sciplay splits out
4. **Aristocrat Leisure** — Australian parent, strong US Lightning Link franchise
5. **Smaller studios / independent manufacturers** — potential first-movers if major manufacturers are slow

**Target secondary audience**:

- **Certification labs**: GLI (Gaming Laboratories International), BMM Testlabs, Eclipse Gaming Compliance. These labs audit platforms; our demo is *their* kind of object-under-test.
- **Regulatory commissions**: Nevada Gaming Control Board, NJ Division of Gaming Enforcement, Pennsylvania Gaming Control Board, UKGC. They don't buy platforms but they approve them; a demo that makes their job easier is strategic.

### The technical arguments the demo is making

#### Argument 1: provable-fair RNG is a native Cyrius capability (not bolted on)

- **Incumbent reality**: slot-OS stacks pull RNG from Linux kernel `/dev/urandom` or manufacturer-specific HSM (hardware security module), then separately cryptographically sign it for audit. Multiple stages, multiple failure modes, multiple integration points.
- **Cyrius reality**: `sigil` provides cryptographically-signed RNG sequences natively — signature is part of the RNG call pattern, not a post-hoc attestation. Every spin's RNG output is reproducibly verifiable.
- **Demo behavior**: every spin's RNG seed + output + signature is logged to an audit stream. Anyone (manufacturer / cert lab / regulator / jurisdiction auditor) can replay the sequence from seed and verify it matches the logged output. Native, not bolted on.

#### Argument 2: reproducible builds = tamper-evident deployment

- **Incumbent reality**: most slot-OSes produce builds that differ slightly across build runs (timestamps / parallel-build-ordering / CI-environment-leak). Cert labs get a specific binary; any drift from that binary invalidates certification.
- **Cyrius reality**: byte-identical builds across platforms. Same Cyrius source → same binary hash on Linux x86_64, aarch64 Pi, Apple Silicon, Windows PE. Cert labs hash-verify in seconds.
- **Demo behavior**: `CYRIUS_DCE=1 cyrius build` twice produces identical binaries. Hash verified in CI. Cross-platform hash-comparison published with release.

#### Argument 3: smaller attack surface = less to audit

- **Incumbent reality**: Linux-based slot-OS has kernel (15M+ LOC) + libc (1M+ LOC) + various libs (dozens of MB across hundreds of packages). Cert labs audit "the software stack" — with Linux that's a massive boundary.
- **Cyrius reality**: zero-dep 29KB compiler + sovereign stdlib + this game. Total auditable surface is *orders of magnitude smaller* than any Linux-based slot-OS.
- **Demo behavior**: "here's every line of code on the cabinet — all of it fits in a reviewable review window." That's an argument nobody else in the industry can make.

#### Argument 4: game-isolation via kavach sandboxing

- **Incumbent reality**: multi-game cabinets (common in modern casinos) run each title in a sandboxed partition of the host OS. The partitioning mechanism varies by manufacturer; audit coverage varies.
- **Cyrius reality**: `kavach` provides native game-state isolation — each title runs in its own kavach sandbox by construction. Inter-title tampering is prevented by design.
- **Demo behavior**: at the demo level, we run just this one game — but the platform architecture statement is "any game you add to this cabinet gets the same isolation by default."

### What this demo is NOT

- **Not jurisdiction-compliant.** Full GLI-11 / GLI-19 / NGCB / etc. certification requires audit work beyond the scope of a demo binary. The demo MAKES the compliance argument; actual compliance happens after a manufacturer commits.
- **Not for consumer deployment.** No real-money handling. No TITO ticketing. No accounting integration. No player-tracking. No responsible-gambling self-exclusion hooks. Those are platform concerns, not demo concerns.
- **Not open for commercial reuse by a manufacturer without partnership conversation.** GPL-3.0 covers the *game source*; the Cyrius platform licensing for commercial gaming-industry adoption is a separate negotiation.
- **Not a product launch.** This is a **pitch artifact**. It opens doors; it doesn't go on casino floors in its current form.

### How the demo is intended to be shown

1. **Video capture / live demo in boardroom settings** — 2-5 minute loop showing gameplay + column-cascade mechanic + bonus round + cross-platform deployment on Linux / Apple / Windows.
2. **One-page technical comparison sheet** — Cyrius-advantages-vs-incumbent-stacks summary (see the README's pitch table).
3. **Hash-verification demonstration** — live byte-identical build across platforms, audited on screen.
4. **RNG-audit demonstration** — live replay of a spin sequence from its signed seed, showing the integrity guarantee.
5. **GLI / cert-lab conversation** — demo + compliance-approach documentation, showing how the sovereign-stack approach maps to existing GLI test suites.

## Consequences

- **Positive**
  - B2B positioning is clearly documented and defensible. Any agent / reviewer / future-Robert picking up the project sees immediately that this is a demo, not a retail launch.
  - Every technical decision (provable-fair RNG, reproducible builds, sandboxing, small attack surface) ties directly to a platform-sale argument. No wasted work.
  - Regulatory framing is documented — the demo makes the compliance argument; actual compliance is manufacturer-timed.
  - Target audience is named explicitly (Konami / IGT / Scientific Games / Light & Wonder / Aristocrat + cert labs + regulators). Future agent work has clear audience-in-mind.

- **Negative**
  - B2B sales is a slow, relationship-driven cycle. The demo landing doesn't mean a sale lands; it means a conversation starts. Patience required.
  - Manufacturer-partnership commercial licensing terms for Cyrius-as-gaming-OS are undefined. Will require legal work if a manufacturer engages seriously.
  - GPL-3.0 is not standard for commercial gaming-industry software. Manufacturers may want a different license tier for platform adoption. Addressed in manufacturer-partnership conversations, not here.

- **Neutral**
  - Diverges significantly from the rest of the Cyrius game library, which is retail / cozy / narrative. This is the library's first B2B artifact; grapevine / SPT / etc. are all retail-register.
  - Possibly generates article material — "Sovereign OS enters the casino industry" is a real story for late-2026 or 2027 articles, but **does not pre-commit**. Let the demo do the work; articles come if and when they're earned.

## Alternatives considered

- **Retail consumer game (ship to Steam / Apple / itch.io)**. Rejected — this would pit Cyrius against the actual casino-game-clone consumer market which is saturated and low-margin. The B2B platform-sale pitch is the strategic value.
- **Target online casino operators instead of hardware manufacturers**. Considered — online casino platform operators (Pragmatic Play, Evolution Gaming, NetEnt, etc.) are a different buyer segment with lower certification overhead. Could be a parallel target once the manufacturer pitch lands. Not primary.
- **Focus on certification labs first (skip manufacturers, pitch labs directly)**. Rejected — labs audit what manufacturers send them. They don't choose platforms. Labs are secondary audience.
- **Skip the demo and pitch Cyrius as abstract platform sale**. Rejected — nobody buys an OS without seeing a game run on it. The carrier-wave game IS the pitch. This is a game-industry-specific discipline.
- **Partner with an existing slot-developer on the demo** (e.g., small indie studio, co-branded). Considered — would bring slot-industry credibility but dilute the Cyrius-sovereignty-story. Also surfaces partnership complexity. Save for post-demo manufacturer conversations.

## Related

- [ADR 0001](0001-original-game-not-homage.md) — original-game-not-homage (IP posture)
- [ADR 0002](0002-cascade-column-not-tile-chelly-mykala-symbols.md) — column-cascade wild + Chelly/Mykala symbols (game design)
- Cyrius platform's commercial licensing terms — TBD, manufacturer-partnership-timed
