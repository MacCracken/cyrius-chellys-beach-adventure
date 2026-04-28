# 0002 — Column-cascade wild + Chelly / Mykala symbol roster

**Status**: Accepted
**Date**: 2026-04-24

## Context

Per [ADR 0001](0001-original-game-not-homage.md), cyrius-chellys-beach-adventure is an original slot-machine game using industry-convention mechanics freely. This ADR pins:

1. The game's **signature mechanical twist** on cascade-reels — column-cascade (not tile-cascade) wilds
2. The **symbol roster** — including Chelly and Mykala as high-tier characters
3. The **beach theme** execution

## Decision

### Column-cascade wild mechanic (signature twist)

Standard cascade-reel slots work like this:

1. Initial reel spin fills the grid
2. Winning paylines / ways-to-win evaluate
3. **Winning TILES** (individual symbols that participated in a win) clear
4. Remaining tiles fall to fill gaps
5. New tiles drop in from the top to fill vacated positions
6. Cascade repeats until no wins are found
7. Spin ends

**Chelly's Beach Adventure reverses step 3-4 behavior when a Wild is on screen:**

- **When a Wild symbol is on the grid AND participates in a winning combination**:
  - The **entire column containing the Wild** clears (not just winning tiles)
  - All tiles in that column fall together / refill together as a column (atomic cascade)
  - Other columns cascade normally (winning tiles clear, non-winning tiles stay)

- **Visual result**: when a Wild triggers, the player sees one column dramatically evacuate and refill in a single animation beat, while other columns do the normal tile-by-tile cascade. The column-cascade reads as "this is a bigger event" and pays out more often (entire-column-refill = more chances for chain-reactions).

- **Mathematical implication**: column-cascade wilds increase the chain-cascade probability and hit rate on Wild-inclusive spins. The paytable and RTP are tuned to account for this elevated hit rate so total RTP stays within the 94-96% industry-standard range per ADR 0003.

### Symbol roster

#### Low-tier (standard playing-card symbols, 9 through Ace)

6 symbols, mechanically standard, thematically rendered:

- **9** — carved driftwood "9" silhouette
- **10** — carved driftwood "10" silhouette
- **J** — beach-glass "J" in cool tone
- **Q** — beach-glass "Q" in cool tone
- **K** — polished-shell "K" in warm tone
- **A** — polished-shell "A" in warm tone, highest of low-tier

Rendered with beach-theme material vocabulary (driftwood wood-grain, beach-glass frosted translucency, polished-shell iridescence) — distinct from the generic glossy-chrome casino-slot aesthetic.

#### High-tier (original beach / dog characters)

4-6 high-tier symbols, all original:

- **Chelly running** — **Chelly**, a Black Bichpoo, mid-stride on sand, beach-sand motion-blur behind her. Full-body sprite. *This is a specific remembered pose — see private pet memory. Treat as memorial, not generic dog-animation.* One of the two highest-tier base symbols.
- **Chelly looking** — **Chelly** in head-turn / ears-up / eyes-focused posture. *Another specific remembered pose — see private pet memory.* Paired with "Chelly running" as the two highest base symbols.
- **Mykala** — German Shepherd / Chow mix, distinct silhouette (fuller-bodied than Chelly, different palette, different posture-register). **Mykala is alive — her design can reference her current ongoing self**, which means her animation can evolve with real observation through development. Likely 1-2 Mykala symbol variants (pose TBD).
- **Potential additional friends** — TBD. Other breeds / beach-beach-character ideas. Placeholder slots. Beach-theme appropriate.

#### Special symbols

- **Wild** — themed as a beach-signature (candidate: palm-frond / wave-crest / sun-over-water — TBD at M2 design-pass). Triggers column-cascade per above. "Wild" is a generic industry term, not a trademark of any manufacturer.
- **Scatter** — themed as a distinct beach-signature from Wild (candidate: sandcastle / beach-ball / treasure-chest — TBD). Triggers bonus round on 3+ landings.

### Beach theme execution

- **Sand and surf**, not casino-neon. Warm sand palette + soft-blue water + golden sun register. The anti-Vegas palette.
- **Time-of-day**: late-afternoon / golden-hour lighting. Not dawn, not midday, not sunset — specifically that warm golden-hour register where every photo of dogs at a beach looks like a good memory.
- **Parallax**: multi-layer 2.5D depth (via mabda) — far horizon, mid-surf, near-sand, foreground-reel-structure. The reels sit "in" the beach, not on top of it.
- **Background animation**: subtle wave motion, gull occasionally flying through distant parallax, gentle sand-drift foreground particles. Not aggressive animation — ambient.
- **Win celebration**: dogs appear on-screen briefly (Chelly running across, Mykala looking up) during significant cascades. Distinct from "confetti + coin-shower" standard slot celebration — our celebration is *the dogs showing up to share in the moment.*

### Bonus round (shape TBD at M3)

Beach-themed bonus round to be designed in detail at M3. Candidates:

1. **Digging-for-treasure** (pick-me): scatter-triggered screen where the player picks 3-5 spots in the sand; each reveals a prize or a multiplier. Low-stakes, easy-to-read.
2. **Free-spins-with-expanded-wilds**: scatter-triggered set of 8-10 free spins where all Wilds expand to full column-wilds + carry cascade-multipliers across spins. High-variance, dramatic.
3. **Chelly-and-Mykala-running-down-the-beach** (progressive-track): scatter-triggered track where the two dogs run across the beach; each step-landing reveals a prize; the track continues until a "stop" marker. Thematically distinctive; narrative register.

Leaning toward #3 (progressive-track running) because it's the most thematically distinctive and best showcases the characters. Final call at M3.

## Consequences

- **Positive**
  - Column-cascade wild mechanic gives the demo a distinctive mechanical identity that's easy to explain in a pitch ("it's cascade-reels, but Wilds cascade whole columns — more drama, more chain-reaction").
  - Chelly / Mykala high-tier symbols carry genuine design intent (remembrance-layer for creators, warmth for players). Much stronger than generic dog-mascot.
  - Beach-theme warm palette + golden-hour light distinguishes the demo from the glitzy-gold-Vegas aesthetic default — the demo looks different from every other slot on the floor.
  - Bonus round candidate #3 (running-track) specifically features both dogs, making the character-showcase moment of the whole game.

- **Negative**
  - Column-cascade mechanic requires careful mathematical tuning — the elevated hit rate on Wild-inclusive spins must be compensated in the paytable to keep total RTP in target. Extra math work.
  - Specific-remembered-pose character animation requires more care than stock dog-sprite work. Slower art pass.
  - Progressive-track bonus round (candidate #3) is more animation-heavy than pick-me or free-spins. Larger asset budget.

- **Neutral**
  - Industry-convention distinctiveness: column-cascade is a *novel execution* of an industry-convention mechanic (cascade-reels). Not trademarked by anyone; not IP-risky. Just distinctive.

## Alternatives considered

- **Tile-cascade (standard cascade-reel behavior)**. Rejected — column-cascade is specifically the demo's signature mechanical twist. Defaulting to tile-cascade would make the game mechanically indistinguishable from the market.
- **Whole-grid cascade (everything clears on Wild)**. Rejected — too dramatic, too rare, poor hit-rate economics. Column-cascade is the right middle-ground.
- **Wild-locks-in-position-for-multi-spin (sticky wild)**. Considered as an additional mechanic layered on top of column-cascade. Rejected for v1.0 — one signature mechanic is enough; adding sticky on top would dilute the identity. Could be added post-v1.0 if a manufacturer commits.
- **Only one dog character (Chelly alone, or a single composite dog)**. Rejected — Mykala is a load-bearing part of the remembrance layer (she's Chelly's sister, alive, still present in Robert's life). A single-dog design would cut the character layer we care about.
- **Slot themes other than beach (e.g., forest, mountain, city)**. Rejected — beach is specifically the setting for dog-remembrance (dogs at the beach is a universal good-memory register). Other settings would lose the emotional warmth that makes this demo land.
- **Realistic-photographic dog art**. Rejected — the library's 2.5D house style is illustrated-painted, not photographic. Realism would break library coherence + make Chelly's specific-remembered-self feel uncanny rather than warm.
