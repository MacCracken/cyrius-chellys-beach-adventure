# Design — characters, theme, symbols, music, UI

> Living art / audio direction document. Governed by [ADR 0001](../adr/0001-original-game-not-homage.md) (original-game-not-homage, IP posture), [ADR 0002](../adr/0002-cascade-column-not-tile-chelly-mykala-symbols.md) (column-cascade Wild, Chelly / Mykala symbol roster, beach theme), and [ADR 0003](../adr/0003-b2b-commercial-platform-demo-positioning.md) (B2B commercial-platform-demo positioning). Populated as M4 lands; placeholder notes live here during M1-M3.
>
> **Private-layer note**: this project carries memorial weight for Chelly. See [private pet memory](../../../../.claude/projects/-home-macro-Repos-agnosticos/memory/project_robert_pets_in_library.md). Character design decisions handle that weight with appropriate care. Public docs (this one) describe the characters without private-layer surfacing.

## Theme register

- **Golden-hour beach**, specifically — NOT midday-beach (too bright / flat), NOT sunset-beach (too dramatic / Outrun-coded), NOT dawn-beach (too cool). The specific register is late-afternoon warm-low-light where every photo of dogs at a beach reads as a good memory.
- **Warm palette**: sand-gold + soft-blue water + warm-white foam + deep-gold sun-light on dog fur + long shadows.
- **Anti-Vegas**: casino slot art typically defaults to glitzy-gold-Vegas-neon-chrome. We're warm sand, gentle surf, real-dog charm. This is a competitive differentiation in an industry where most slots look like each other.
- **Not cartoonish**: illustrated-painted 2.5D (library house style) but closer to storybook-warmth than saturated-cartoon-bright.

## Character design direction

### Chelly (memorial — specific remembered self)

- **Breed**: Black Bichpoo (Bichon Frise × Poodle mix). Small-to-medium, curly-dark coat, bright eyes, expressive ears.
- **Color**: rich black fur with subtle warm-brown undertones visible in golden-hour light. Slight reddish-amber catch-light in fur edges.
- **Size on screen**: smaller than Mykala (she's the smaller of the two dogs in real life).
- **Two specific poses — memorial, preserve specific remembered self**:
  - **Chelly running** — mid-stride, all four legs visible, ears flowing back, sand-spray motion-blur behind her. Full-body sprite, side-profile or 3/4-front angle. This is HER running, not a generic dog-running animation. Art direction: reference photos + Robert's memory serve as the source; paint toward those.
  - **Chelly looking** — head-turn, ears perked, eyes focused on something the player can't quite see. Seated or standing. This is HER looking, not a generic attentive-dog pose.
- **Animation style**: illustrated-painted 2.5D (library house style). Two-pose-with-subtle-idle-breathing preferred over complex frame-by-frame walking; dignified, not cartoon-bouncy.
- **Character treatment**: memorial. See private pet memory. Do not paint over with generic dog-sprite iteration. If the art doesn't land with warmth, re-do — don't settle.

### Mykala (living — ongoing real-life character)

- **Breed**: German Shepherd × Chow mix. Larger than Chelly; heavier build; thick coat (chow-influence); shepherd-register face.
- **Color**: palette distinct from Chelly's black — likely tan / brown / darker undercoat with warm highlights. Specific color detail per real observation.
- **Size on screen**: larger than Chelly. They're visibly sisters-of-different-sizes; this is part of what makes their pairing warm.
- **Poses** (likely 1-2 variants, TBD):
  - Candidate 1: Mykala standing / looking (her equivalent of Chelly's "looking" pose, but with her own character-language — a shepherd-register alert-attention)
  - Candidate 2: Mykala lying in the sand, relaxed (contrast to Chelly's running-motion; softer moment)
- **Animation style**: same illustrated-painted 2.5D house style as Chelly. Mykala's larger frame gives her a different silhouette-rhythm — slower, heavier, weightier on the sand.
- **Character treatment**: living. She is alive as of 2026-04-24; her design can reference her real self and evolve with ongoing observation through development. Her role in the game is to be Chelly's sister — the one still here.

### Additional dog friends (TBD)

- Placeholder slots for "maybe another breed or two" per initial user conversation.
- Would need to be real-dog-referenced (house style discipline) not generic-dog-placeholder.
- Locked or omitted at M3 based on symbol-roster capacity.

## Symbol design direction

### Low-tier (playing-card symbols, 9 through Ace)

Beach-theme material vocabulary carries the low-tier symbols:

- **9** — carved driftwood "9", wood-grain visible, slightly weathered
- **10** — carved driftwood "10", matching register
- **J** — beach-glass "J" in sea-green-blue frosted tone, semi-translucent
- **Q** — beach-glass "Q" in sea-green-blue, slightly different frosted finish
- **K** — polished-shell "K" in warm amber / peach tone with iridescent catch-light
- **A** — polished-shell "A" in warm gold tone, highest of low-tier, distinguishable at-a-glance

Each symbol must read at a range of sizes (thumbnail scale during cascading fast-drop motion to full-size-during-static-evaluation). Beach-material treatments give them character without making them hard to read.

### High-tier (dog characters)

See character design direction above. Chelly running + Chelly looking + Mykala (1-2 poses) = 4 high-tier slots. Additional friends would extend.

### Special symbols

- **Wild** — theme candidate: palm-frond or wave-crest or sun-over-water. Must be visually distinct from the Scatter at-a-glance. Triggers column-cascade. Candidate leaning: **palm-frond** (specific, recognizable, beach-iconic without being clichéd).
- **Scatter** — theme candidate: sandcastle or beach-ball or treasure-chest. Must be visually distinct from the Wild. Triggers bonus round. Candidate leaning: **sandcastle** (thematically tied to the beach; universally readable).

Final Wild + Scatter themes locked at M3.

## Beach scenery direction

### Parallax layering (via mabda 2.5D)

- **Far background layer** — horizon line, distant sea-foam, subtle cloud-drift, optional distant-boat silhouette occasionally
- **Mid background layer** — breaking waves (gentle, not dramatic), occasional seagull flight-path
- **Near background layer** — wet-sand shoreline, foreground foam-lines
- **Foreground layer** — dry-sand with subtle drifting particles, occasional shell / driftwood detail
- **Reel frame** — floating IN the beach scene (wooden / driftwood-register frame), not overlaid as floating UI
- **UI layer** — minimal, warm wood-tone, complementary to the scene

### Ambient animation budget

- Waves: slow gentle loop (8-15s cycle)
- Gull: occasional (every 30-60s, random flight-path across parallax)
- Foreground sand-drift particles: subtle, continuous (not distracting)
- Foam-line motion: loops matching wave-cycle
- Clouds: very slow drift

Heavy animation concentrates at win-moments (cascades, Wild-fires, bonus-triggers, big-wins) — ambient stays calm to make the win-moments pop.

### Win-celebration animations

- **Small win**: tile-glow + simple chime + light cascade continuation
- **Medium win**: symbol-zoom + sustained tone + cascade momentum
- **Large win**: screen-shake (gentle, not Vegas-aggressive) + music-swell + **Chelly or Mykala appears on-screen briefly** (running across a parallax layer, or looking up from the sand) — the character-moment-during-win is a distinct-identity choice vs. generic coin-shower celebration
- **Column-cascade Wild fires**: column-specific visual emphasis — entire column briefly illuminates, cascades as a coherent unit, sound-design flags this as bigger-than-standard-cascade
- **Bonus-round trigger**: 3+ scatters land → scatter-zoom sequence → beach-vista pan → bonus-round begins

## Bonus round design direction (candidate: progressive-track)

Leaning toward **Chelly-and-Mykala-running-down-the-beach** progressive-track bonus round per ADR 0002. Design details:

- **Scene**: wide shot of a beach stretch, dogs entering from left
- **Track**: visible sequence of "steps" along the beach (stones / shells / prints / flags) — player watches the dogs run along
- **Progression**: each step-landing reveals a prize (multiplier / coin / free-spin / special-tile)
- **Stop conditions**: a "stop" marker ends the track; or a "big-win" step gives a premium prize and ends the track
- **Character choreography**: Chelly and Mykala running together, occasionally interacting (one looks back at the other, one pulls ahead then waits, etc.) — this is the character-showcase moment of the game
- **Pacing**: 30-90 seconds of progression. Not too short (doesn't feel earned) or long (dilutes impact)
- **Music**: original celebratory theme; warmer + slower than the base-game music

Final bonus-round shape locked at M3. Alternative candidates (pick-me digging, free-spins-with-expanded-wilds) remain backup options if the progressive-track doesn't come together in design.

## Music + SFX direction

### Base-game music

- **Register**: warm slot-industry celebration feel; original composition; NO sampling or paraphrase of any incumbent slot's music
- **Instrumentation**: synth-pad foundation + warm-piano lead + soft percussion + ambient beach SFX bed (distant waves mixed low, occasional seagull)
- **Loop-length**: 60-120 seconds clean loop
- **Mood**: anticipatory but gentle; doesn't punch as hard as an aggressive-Vegas-slot soundtrack; more like "sunny afternoon game" than "casino floor"
- **Variation**: subtle instrument-layering adds during cascading sequences; de-layers during idle

### Bonus-round music

- **Register**: warmer + more celebratory than base; slightly more tempo but still in the cozy-warm-beach family
- **Variation**: builds across the progressive-track; climaxes at track-end

### Win-moment SFX

- **Reel-spin start**: gentle whoosh (NOT aggressive mechanical-slot-spin sound)
- **Reel-spin stop**: soft thud + wooden-frame settle
- **Standard cascade**: soft tile-chime per cascading tile
- **Column-cascade Wild fires**: distinctive column-whoosh + multi-tile-simultaneous-chime chord (reads as "bigger than standard cascade")
- **Win-celebration (small)**: warm chime
- **Win-celebration (medium)**: chime + soft bell-chord
- **Win-celebration (large)**: swell + soft brass-like tone + optional Chelly-or-Mykala character-moment SFX (soft bark / pant — used sparingly so it doesn't become irritating on repeat)
- **Bonus-trigger**: triumphant swell + scatter-reveal chime

All SFX synthesized via shravan. Library-coherent register (same audio toolchain as cyrius-sunset-drive, cyrius-stellar-swarm, etc.).

## UI design direction

### On-screen elements

- **Reel frame**: wooden / driftwood-register panel integrated into the beach scene
- **Spin button**: warm wood-tone button, bottom-center, readable from distance (casino-visibility matters even in demo)
- **Bet display**: subtle, right-side, doesn't dominate
- **Paytable access**: menu button opens overlay showing all symbol values — overlays fade the beach scene to maintain focus
- **Win display**: center-top during win-moments, animated value-count-up with smooth deceleration
- **Audit / demo info panel**: visible in demo-mode only (toggleable) — shows the RNG audit stream for cert-lab / manufacturer viewing

### Demo-mode UX additions

- **Seed-input field**: for deterministic replay demonstrations (type a seed, see reproducible outcome)
- **Audit-log viewer**: live-updating list of recent spins with seed + signature + outcome
- **Byte-identical build indicator**: shows current build hash; matches hash known-stamped in the pitch-deck
- **Platform indicator**: shows what platform the demo is running on (Linux x86_64 / aarch64 / Apple Silicon / Windows PE), reinforces the cross-platform story

These demo-mode-only elements reinforce the technical arguments during live demos — they're optional UI, hideable for pure-gameplay views.

## Reference games (for visual / audio inspiration, NOT for asset copying)

- **Real dog-beach photography and videography** — primary reference material for Chelly and Mykala. Observation-based, not derivative.
- **Studio Ghibli painted-nature backgrounds** — warm-golden-hour palette reference, soft-painted detail
- **Cuphead** (Studio MDHR) — illustrated-painted animation register reference (NOT cuphead's specific 1930s aesthetic; just the painted-care level)
- **Stardew Valley beach-scenes** — reference for warm-sand-at-small-pixel-scale (we're 2.5D not pixel-art but the palette warmth is instructive)
- **Some Konami modern cascade slots** — for baseline cascade-reel UX conventions ONLY (not theme / character / math). Observe how the cascade animates, then design ours to be distinct.

Explicitly NOT references: any specific incumbent slot title's theme / characters / math / art / audio. We're building on industry-convention mechanics only.

## Commission + asset pipeline notes

Per ADR 0002 + library's asset pipeline standard:

**Character art (Chelly + Mykala + additional friends)**:
- **Priority**: highest asset priority in the project. These carry memorial / ongoing-life layer.
- **Sourcing**: in-house OR commissioned with clear license, with real-dog-reference material (Robert's photos / observation) as source
- **Hard exclusion**: NO ML-generated dog art. NO stock-dog-asset substitution.

**Beach scenery**:
- In-house or commissioned; public-domain reference material (classical landscape / photography) for atmospheric calibration

**Symbol art (low-tier)**:
- In-house; beach-material vocabulary (driftwood / beach-glass / polished-shell) is straightforward illustration work

**Music (base + bonus + win-celebration)**:
- Original composition via shravan. Multi-track arrangement.
- Candidate: commissioned composer if in-house work doesn't land with warmth. Quality bar is high — the music sits under hours of gameplay.

**SFX**:
- Synthesized via shravan (library-coherent toolchain). Specific care on dog-vocalization SFX (gentle bark / pant — used sparingly).

No ROM-ripping. No sampling of any existing slot-title's music / SFX. No scraped character art. No assets whose provenance can't be documented.
