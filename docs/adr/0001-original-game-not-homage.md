# 0001 — Original game, not homage from observation

**Status**: Accepted
**Date**: 2026-04-24

## Context

Unlike the rest of the Cyrius game library — which is homage-from-observation of specific landmark games (Galaga, Outrun, SMB, Breakout, Braid, DOOM, etc.) — cyrius-chellys-beach-adventure is an **original game**, not a homage to any specific slot-machine title.

This is because slot-machine **mechanics** are industry-convention, not IP:

- **Reel-spinning** dates to Charles Fey's Liberty Bell (1895). Industry standard.
- **5-reel grid** is industry standard since the mechanical-to-electronic transition in the 1970s.
- **Wild / scatter / bonus-round / free-spins / multiplier** mechanics are all industry-convention, shared across Konami / IGT / Scientific Games / Aristocrat / Light & Wonder / hundreds of smaller studios.
- **Cascade-reels** (tumble / avalanche mechanics) are a widely-used industry mechanic, originating arguably with Big Fish's "Match-3" crossover patterns in the early 2010s but adopted by nearly every major manufacturer since.
- **9-10-J-Q-K-A playing-card symbols for low-tier** are a universal industry convention.
- **Paytable + RTP + hit frequency** are mathematical structures required by regulation and universal across the industry.

What **is** IP-protected in the slot industry:

- **Specific game themes and art** (Konami's Chili Chili Fire, IGT's Cleopatra, Aristocrat's Lightning Link, Scientific Games's Monopoly titles, Light & Wonder's Willy Wonka, etc.)
- **Specific character mascots** (IGT's specific Cleopatra silhouette, Aristocrat's specific Miss Kitty character, etc.)
- **Specific mathematical structures** (exact reel strips, exact paytables, exact RTP curves) — these get game-specific filings
- **Specific audio compositions** (music, voice, SFX — each specific track)
- **Specific feature names and trademarks** (Lightning Link, Megaways, Cash Wizard, etc. are all trademarked specific-mechanic names)

## Decision

**cyrius-chellys-beach-adventure is an original slot-machine game.** It uses industry-convention mechanics freely and does not homage any specific manufacturer's title. All theme, characters, art, audio, feature names, and mathematical structures are original.

### Industry-convention mechanics used freely

- Cascade-reels (tumble mechanic)
- Wild / scatter / bonus-round
- Free-spins bonus trigger
- Paytable + configurable RTP
- 5-reel grid (standard)
- 9-10-J-Q-K-A low-tier symbols

### Original design elements

- **Theme**: beach / seaside (original execution, not homage to any specific beach-themed slot)
- **Characters**: Chelly and Mykala as high-tier symbols (original dog characters; private-layer meaning to creators per [private pet memory](../../../../.claude/projects/-home-macro-Repos-agnosticos/memory/project_robert_pets_in_library.md))
- **Column-cascade mechanic** (whole-column-cascades-on-wild instead of individual-tile-cascade) — our specific mechanical twist on generic cascade-reels. Per ADR 0002.
- **Music**: original composition in slot-industry-feel register via shravan. No sampling / copying of any existing slot title's music.
- **Mathematical structure**: original paytable, original RTP curve, original hit-frequency distribution. Validated via abaco.
- **Feature names**: original (Wild is called "Wild" — a generic industry term; any specifically-named feature is original to this game).

### Distinctiveness discipline

No references to any specific incumbent slot title in code / comments / assets. No "inspired by X" framing. If a design decision surfaces that would make us directly evoke an incumbent title, we choose differently or abandon the element. The demo's credibility depends on it being *original*, not derivative.

## Consequences

- **Positive**
  - Clean IP posture. Zero risk of Konami / IGT / Scientific Games / etc. claiming the demo copies their titles — because we literally don't copy any specific title.
  - Simplifies certification-lab conversations if the demo progresses toward production. Cert labs want to see original math, original mechanics-identification, original art — they can all verify.
  - Keeps the creative focus on the Chelly / Mykala characters + beach theme + column-cascade mechanic, which is where this game's distinctive identity actually lives.
- **Negative**
  - No "ride-the-wave-of-a-famous-slot-title" marketing angle. The game has to stand on its own thematic / mechanical merits. Fine for a B2B demo; would be harder for a consumer title.
  - Industry-convention-slot mechanics research is required to ensure we don't accidentally step on a trademarked feature-name. Ongoing vigilance.
- **Neutral**
  - Diverges from the rest of the Cyrius game library's homage-from-observation pattern. Grapevine already set a precedent for non-homage games (genre-synthesis); Chelly's Beach Adventure extends that to "original game, not synthesis either."

## Alternatives considered

- **Homage to a specific incumbent slot title**. Rejected — IP risk unacceptable for a game designed to be pitched to the manufacturers whose IP we'd be using.
- **Homage to a pre-digital slot machine (Liberty Bell etc.)**. Considered — Liberty Bell (1895, Charles Fey) is clearly public-domain. Rejected because the demo is meant to showcase modern cascade-reel mechanics, which Liberty Bell doesn't have. Homaging the mechanical era would undermine the "modern slot" pitch.
- **Public-domain classic-fruit-machine theme (cherries / bars / bells)**. Considered — classic symbols are public domain. Rejected because the Chelly / Mykala characters carry private-layer meaning that's load-bearing for this specific project. Classic-fruit theme wouldn't honor that.
- **Generic beach theme with no character characters**. Rejected — Chelly / Mykala characters are non-negotiable per the private pet memory.
