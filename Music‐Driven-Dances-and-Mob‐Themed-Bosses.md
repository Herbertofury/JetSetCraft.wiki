# Music-Driven Dances and Mob-Themed Bosses

**Priority: major, top-level acceptance requirement.** This is owner-requested design and implementation backlog, recorded October 11, 2026 (UTC-06:00). No new choreography, generator, boss, or gameplay implementation is claimed by this documentation update.

**Shared tracking:** [High-priority issue #30](https://github.com/Herbertofury/JetSetCraft/issues/30).

## Required experience

1. **Every mob gets amazing, music-driven dances with fun, meaningful variety.** The music must generate or drive the choreography, with memorable entrances, dances and challenge moments that aim to give players goosebumps. A single repeating generic loop or the same routine recolored across mobs does not meet the brief.
2. **Cumbias, Phonkistas, Gabberina's and Hardtekkas each receive outstanding signature dances.** Their musical and movement identities must be recognizable and exceptional, alongside the all-mob quality bar. Carry the spectacle through actual gameplay and repeat encounters, not only an introductory cinematic.
3. **Major-faction ownership changes the mob gang's boss presentation.** When a major group owns a mob gang, give that gang an ownership-aware, mob-themed human boss whose identity and music-driven performance combine the controlling faction with that mob.
4. **Hakken Horse is the explicit example:** when Gabberina's own the horse gang, its themed leader can be Hakken Horse, a human gang leader dressed like a horse. This is a human boss character, not a replacement of the horse entities. The owner supplied reference **GAB-HORSE-001** below for this concept.
5. **Keep the reference collection extendable.** The owner is beginning a collection of desired dance videos; preserve new links and organize them by faction, mob and style without imposing an arbitrary collection cap.

The emotional target is exceptional fun, variety and goosebump-level impact. Validate it through actual playtests and animation review rather than claiming a guaranteed physical reaction.

**Owner clarification:** Gabberina's music and dance identity is a mix of **jumpstyle, gabber and hardtekk**. Treat this blend as explicit creative direction. Exact proportions, song sequencing and movement combinations remain design decisions; do not reduce the crew to a gabber-only style.

## Solo-to-crew choreography for players and enemies

**Major explicit owner requirement:** build an amazing shared choreography system for **both players and enemies**. A participant can emote/dance alone or begin crew choreography that teammates join. Opposing gangs can go **head-to-head** with their members performing together. This must work both **while skating** and **during normal on-foot dancing**, retaining the music-generated/driven choreography ambition and fun variety. This is requested design, not a shipped feature claim.

The owner's fourth Cumbias dance reference, **CUM-DANCE-004**, is included below. Its movement and group formations have not been visually reviewed; the system requirement comes from the owner's text, not assumed video contents.

### Proposed interaction and acceptance design

The following details are proposals to design and validate, rather than extra owner-approved mechanics or claims of implementation:

- Support a clear solo → invite/join → synchronized crew → rival call-and-response/head-to-head → finish/return-to-solo flow. Define who can lead, who may join, membership/permission rules, spectators and how a player starts or leaves without ambiguity.
- Align joins, leaves and phrase changes to suitable beat/bar/phrase boundaries so late arrivals and departures feel musical. Give crew members varied complementary roles, mirrored/answering phrases and formation choices rather than identical clone motion.
- Preserve input agency. Joining player-controlled choreography should be deliberate, with clear exit/cancel and safe transitions back to ordinary movement/combat. Avoid forced player lock, involuntary camera control or enemy actions commandeering the player's character.
- Preserve continuity when the leader leaves, a member disconnects, someone changes movement mode, or an event is interrupted. Define handoff/continuation, recovery and graceful solo fallback when no eligible teammates remain.
- Make moving skate formations respect speed, momentum, terrain, obstacles, personal space and collision avoidance. Test curves, stops, grinds, airborne/landing transitions and constrained areas; adapt spacing or formation safely instead of clipping, teleporting members or freezing the scene.
- Define on-foot ↔ skating transitions and mixed-mode eligibility explicitly. Shared music and event state should remain coherent through compatible transitions; unsupported combinations need visible, graceful behavior.
- Let player and enemy crews express distinct identities during head-to-head routines, with fair readable timing, roles and interaction. Decide whether a particular routine is social, scored, competitive or tied to a campaign event; do not invent automatic wins, rewards or combat rules.
- Use server-authoritative participation/event state and synchronized music/phrase timing for significant choreography choices. Test multiple clients, late join, packet delay, disconnect/rejoin, competing join/leave requests, simultaneous crew routines, save/reload and clean cancellation.
- Respect muted play, reduced motion/flashing, readable cues and existing accessibility controls. Keep solo use enjoyable without requiring a full team.
- Preserve the no-content/no-population-cap and no-regression direction. Optimize formation solving, animation, timing, networking and startup/loading through profiling; do not solve cost by arbitrarily shrinking content or supported participation. Existing chunk-safe temporary-event lifecycle and safety rules remain intact.

### Shared-system to-do

- [ ] Specify player and enemy solo emotes, teammate joining, crew membership/leadership and rival head-to-head participation for skating and on-foot dance.
- [ ] Prototype music-driven solo-to-group choreography with complementary member roles and dynamic formations in both movement modes.
- [ ] Validate beat/phrase-aligned join/leave, leader handoff, input agency, interruption recovery, mode transitions and graceful solo fallback.
- [ ] Test moving formation collision/terrain safety, synchronized multiplayer timelines and repeated/interrupted/late-join flows under realistic network conditions.
- [ ] Native playtest for fun, responsiveness, crew identity and spectacle; profile full participation without arbitrary content/population caps or startup/gameplay regressions.

## Major requirement: reactive fight, trick-chain and combo music

**Explicit owner quality goal (October 12, 2026 UTC):** achieve Killer Instinct-level music integration in fights and while the player chains tricks, including the excitement of the owner's “ULTRAAAAA COMBO” example and music that responds to hits. Music should participate in the gameplay: combat, skate trick chains and combo escalation produce audible musical development and a memorable announcer-style payoff.

This is an inspiration and quality target. It does not claim an identical Killer Instinct implementation, analyze that game's internal audio system, approve particular numerical combo tiers, or claim JetSetCraft already does this. Create JetSetCraft's own sonic language, music and announcer identity; do not copy Killer Instinct recordings, samples, voice performances or protected assets.

### Proposed interaction and audio design

The following is a proposed implementation/acceptance design to prototype, not an additional approved combat or scoring system:

- **Immediate, meaningful response:** map confirmed fight hits, meaningful trick-chain events, landings, transitions and milestone achievements to coherent accents, fills or motif responses. Distinguish attempted, confirmed, missed and invalidated actions. Never delay input, hit registration, physics, tricks, landing or score settlement to quantize music.
- **Musical structure:** use an event-responsive layer for immediate feedback alongside beat/bar/phrase-aware layer, section or intensity transitions. Preserve musical coherence across rapid input and tempo/section changes without restarting the track at every hit. Final stem, sequencing, synthesis or hybrid technology remains open.
- **Combo arc:** design a clear build → escalation → peak → earned payoff → resolution. Explore increasing layers, rhythmic density, call-and-response or harmonic/timbral variation as a chain develops. Define tier conditions, variety/quality contribution, landing confirmation, breaks, failure, banking/cash-out and recovery only after reconciling existing Flow, trick and combat scoring. Do not invent new guaranteed rewards or alter established scoring merely to trigger sound.
- **Announcer moments:** give major milestones a short, original, readable hype call and musical punctuation. Define names, wording, actor/voice, localization, trigger rules, interruption priority and replay variation. Avoid constant shouting, overlapping calls or announcing unconfirmed success. A later cancelled/invalidated combo must recover gracefully.
- **Faction identity:** give Gabberina's, Cumbias, Phonkistas, Hardtekkas and the mob gangs distinctive instrumentation/motifs, phrase behavior and payoff character. Retain Gabberina's jumpstyle/gabber/hardtekk mix. Shared events use one clear music owner/mix policy, not every rival starting its own full track.
- **Choreography connection:** musical escalation and original combo responses should feed the same significant phrase/timing state used by solo-to-crew, enemy formations, on-foot/skating head-to-head routines, entrances and ownership-aware bosses. Adapt dance roles safely without taking control away from players or breaking terrain/contact correctness.
- **Clean mix and arbitration:** design precedence among gameplay warnings, impacts, music layers, announcer, dialogue and ambience. Use suitable ducking, headroom and voice management so fast chains, simultaneous players and rival surprises remain intelligible. Coalesce redundant audio events without dropping gameplay events or imposing arbitrary gameplay/content/participation caps.
- **Authority and multiplayer:** use server-authoritative combo/scoring/event outcomes with shared timeline/sequence IDs where needed. Define local immediate feedback and correction separately from confirmed shared musical payoffs. Test duplicate/out-of-order delivery, latency/jitter, late join, reconnect, spectators and concurrent crews so rewards, milestones and announcer calls are not duplicated or falsely confirmed.
- **Transitions and recovery:** specify fight-to-skating, chain-to-dance, track/faction handoff, scene change, pause, death, cancellation, chunk unload, missing metadata/assets and resource reload. Preserve earned results and current control/defeat state, release obsolete audio and return to a coherent baseline.
- **Accessibility:** independent music, gameplay effects and announcer volume/mute controls; visual equivalents for significant cues, captioned calls where useful, reduced motion/flashing and configurable presentation intensity. Turning sound or announcer off must not reduce information needed to play or change scoring.
- **Performance and startup:** profile mixing, decoding/streaming, event handling, synchronization, animation coupling, memory, I/O, startup and loading. Precompute/cache appropriate metadata and avoid per-tick raw-audio analysis or unbounded event queues. Maintain all approved capabilities and content coverage; performance work must not silently reduce feature variety or supported participation. Preserve established event lifecycle safety.

### Reactive-music implementation and acceptance to-do

- [ ] Audit current combat, hit-confirm, Flow, tricks, landing, combo, event and audio systems; identify authoritative event contracts and avoid duplicate scoring paths.
- [ ] Define the reactive-music state machine, immediate-feedback path, musical scheduling and failure/recovery semantics; document tier/payoff decisions as proposals until approved.
- [ ] Prototype one native fight sequence and one skate trick-chain sequence from baseline through escalation, successful payoff, break and recovery. Demonstrate that gameplay meaningfully changes the music.
- [ ] Create original or properly licensed stems/phrases/accents and a distinctive commissioned/licensed announcer treatment, with provenance and localization/caption planning. Supplied Spotify references do not grant remix or stem rights.
- [ ] Integrate faction profiles, solo/crew choreography, head-to-head routines, boss phases and rival surprise handoffs without overlapping incompatible music or secretly altering stripped powers.
- [ ] Verify immediate controls/hit/physics response under musical scheduling; compare feel and measured latency with a baseline and document a justified acceptance budget rather than inventing one.
- [ ] Test fast and varied chains, repeated same-action spam, misses, invalidated/late-confirmed hits, failed landings, simultaneous players, combo-tier changes and cancellation/retry.
- [ ] Verify server-authoritative significant state and correct local feedback under lag, jitter, duplicate/out-of-order delivery, late joins, reconnects, spectators, save/reload and server restart.
- [ ] Test music/announcer/effects controls, muted visual equivalents, captions, reduced motion/flashing, clear warnings and clean audio recovery through all interruptions.
- [ ] Profile exact-build client/server cost, audio/memory/networking and startup/loading against a comparable baseline; preserve gameplay, compatibility, content and participation without arbitrary caps or regressions.
- [ ] Native playtest musicality, responsiveness, faction identity, escalation/payoff clarity, replay variety and emotional impact. Attach exact-build captures, tests, performance results and rights evidence before claiming completion.

Shared tracking remains [issue #30](https://github.com/Herbertofury/JetSetCraft/issues/30); faction integration belongs in its existing gang issue. This update is design/backlog only.

## Requirement versus proposed implementation

Music-driven/generated choreography is required. The generation method is not selected: authored movement phrases sequenced from track metadata, procedural generation, offline generation, runtime generation, or a hybrid still need evaluation. Do not silently reinterpret this requirement as only playing music over fixed generic animations, and do not claim an AI/model or audio-analysis pipeline already exists.

The following are **proposed acceptance/design criteria**, to refine with reference review and native prototypes:

- Use beat, bar, phrase, section, accent and intensity information to choose and time movement, transitions, formations, entrances and finales. Support tempo/section changes where the chosen track requires them.
- Give each supported mob a recognizable movement vocabulary that fits its anatomy, proportions and locomotion, with multiple phrases, transitions and combinations. Vary energy, sequence and formation coherently; avoid random flailing, obvious identical loops and tempo-only reskins.
- Give each major faction distinct phrasing and signature motifs. Cumbias direction remains Mexican cumbia, Phonkistas remains phonk, and Gabberina's combines the owner-specified jumpstyle, gabber and hardtekk dance/skate identity. Hardtekkas adds a separate hardtekk-centered identity. Final footwork and substyles require direct reference review.
- Test planted feet or appropriate species contact, weight transfer, balance, joint limits, root motion, terrain contact and blending into skating, turns, grinds, airborne moves, stopping and recovery. Nonhuman rigs need appropriate species-specific solutions rather than forced humanoid retargeting.
- Make entrances build anticipation, deliver a synchronized reveal and flow into a playable escalating challenge and finale. Keep clear counterplay, readable hazards, player agency and short/skip options for repeat encounters.
- Use a server-authoritative musical timeline and stable seed/event state where appropriate so clients agree on significant choreography choices, score timing, formation changes and boss identity. Test late join, reconnect, lag, pause/seek/cancel and track handoff rather than assuming local audio clocks stay synchronized.
- Define behavior for missing or invalid beat metadata, unsupported rigs, absent optional mods and interrupted music. Safe fallbacks must be explicit; they must not silently mark the premium choreography requirement complete.

Proposed data keys include stable faction ID, source gang/mob ID, style profile, rig adapter, music/beat profile, phrase set, variation rules, boss profile and ownership-state version. These are design suggestions, not committed APIs.

## Ownership-aware mob boss design

The scope applies across mob gangs controlled by Cumbias, Phonkistas, Gabberina's or Hardtekkas, with Hakken Horse as the first owner-specified example. Each supported faction × mob pairing needs a deliberate boss/music/dance concept; a changed name or costume color alone is insufficient.

- Preserve the source mob gang and its stable identity. The human boss is a themed leadership/presentation layer; do not delete, replace or subclass provider-owned mobs to create it.
- Combine the controller's music and signature style with the source mob's readable theme, costume silhouette, movement motifs and existing permitted abilities.
- Preserve established faction identity, including Gabberina's adult human female crew direction. The Hakken Horse example specifies a human in horse-themed dress; the reference does not authorize copying a performer or inventing an approved final roster.
- Define boss selection, first reveal, challenge role, rewards, despawn/cleanup and restoration when ownership changes. Full ownership, partial influence and contested control must be distinguished explicitly.
- Define neutral/player-owned behavior and faction-to-faction recapture behavior. Whether every pairing has one or several boss variants, and their names and exact abilities, remain design decisions. The every-mob ambition must not be quietly cut down to the horse example.
- Resolve boss and choreography changes deterministically at safe event boundaries. Specify simultaneous ownership changes and in-flight challenge handling; never let a visual change rewrite earned results or source-mob state.

## Existing campaign rules remain binding

This requirement expands the shared [Gang Wars master specification](https://github.com/Herbertofury/JetSetCraft/wiki/Gang-Wars-Boombox-and-Mob-Atlas) and the four faction designs; it does not replace them.

- Player and rival factions compete for normal mob-gang influence/control.
- Full takeover removes that source gang's corresponding borrowed power from the affected rival. A boss costume or generated dance must never restore stripped powers secretly. Define recapture/restoration and in-flight transitions explicitly.
- After a normal mob event resolves, an eligible rival retaining some source-gang control may make a dramatic surprise entrance and start a separate challenge. Preserve the original result/rewards first; arbitrate multiple eligible rivals without overlapping event/audio starts or duplicate/recursive chains.
- Keep independent persistent defeat states and a clear campaign conclusion. Boss variants and optional rematches must not revive a defeated hostile faction or erase completed progress.
- Preserve original mobs, UUIDs, inventories, ownership, provider state, AI recovery, saves, optional-mod fallbacks, movement/combat ownership, accessibility and existing capabilities.

## Extendable owner reference register

**Review status:** all six original video URLs were attempted read-only on October 12, 2026 UTC. The retrieval tool reported each inaccessible. No clip was watched or analyzed. All six video entries remain **pending visual/audio review**; no timestamps, footwork, tempo, costume detail or music identity is inferred from the URLs.

| Reference ID | Faction / mob / style key | Original owner URL | Owner-supplied purpose | Review and observations |
| --- | --- | --- | --- | --- |
| CUM-DANCE-001 | Cumbias / general / cumbia dance reference | https://www.tiktok.com/@elialaluviano/video/7682240992384126229 | Desired Cumbias dance inspiration | Pending; no visual observations |
| CUM-DANCE-002 | Cumbias / general / cumbia dance reference | https://www.tiktok.com/@lachina1451/video/7679595256660233492?is_from_webapp=1&sender_device=pc | Desired Cumbias dance inspiration | Pending; no visual observations |
| CUM-DANCE-003 | Cumbias / general / cumbia dance reference | https://www.tiktok.com/@lachina1451/video/7678164832519982357?is_from_webapp=1&sender_device=pc | Desired Cumbias dance inspiration | Pending; no visual observations |
| CUM-DANCE-004 | Cumbias / general / choreography reference | https://www.tiktok.com/@luxurychoreograph/video/7695485710962380046 | Additional desired Cumbias dance inspiration supplied with solo-to-crew system request | Pending; no visual observations |
| GAB-HORSE-001 | Gabberina's / horse / Hakken Horse concept | https://www.tiktok.com/@twi68536/video/7695409049591876878?is_from_webapp=1&sender_device=pc | Human gang leader dressed as a horse; music-generated mob-themed boss example | Pending; description comes from owner, not independent viewing |
| GAB-DANCE-001 | Gabberina's / general / gabber dance reference | https://www.tiktok.com/@hardcoresanni/video/7686213149325921568 | Additional owner-supplied gabber dance inspiration for Gabberina's | Pending; no visual/audio observations |

For new entries, record stable reference ID; faction; mob or general scope; owner-requested style/purpose; original URL; review status/date; reviewer; observed timestamps and factual motion/music notes only after viewing; possible original adaptation; provenance/rights status; related design/issue. Preserve unavailable links so the owner can provide an accessible reference later. Deduplicate exact repeats without dropping distinct clips or owner annotations.

Prior music/video references remain on [Cumbias](https://github.com/Herbertofury/JetSetCraft/wiki/Cumbias%E2%80%90and%E2%80%90Multi%E2%80%90Rival%E2%80%90Gang%E2%80%90War), [Phonkistas](https://github.com/Herbertofury/JetSetCraft/wiki/Phonkistas) and [Gabberina's](https://github.com/Herbertofury/JetSetCraft/wiki/Gabberinas%E2%80%90and%E2%80%90Gang%E2%80%90War%E2%80%90Campaign). They are not discarded or treated as newly reviewed.

### Gabberina intended song references

**GAB-MUSIC-002 · Gabberina's / general / intended song:** [I Need Your Lovin' (Like The Sunshine), Danny Ores](https://open.spotify.com/track/2tvhfItMoRiHmo9QuCnKem?si=c24fd0e2909843d7). The owner explicitly added this as a song reference to be used for Gabberina's. Spotify's public page was checked on October 12, 2026 UTC and identifies Danny Ores, 2025, duration 2:43. Audio, beat/bar/phrase structure and choreography timing have not been analyzed. Preserve the earlier G.A.B.B.E.R. reference and other supplied music/video references.

**GAB-MUSIC-003 · Gabberina's / general / intended song:** [Hardtekk Tutorial, Ski Aggu, DJ TÖRKE and Mr. Polska](https://open.spotify.com/track/26jLDg6jw9KEOQlyh4IybJ?si=16465eeb535b4a65). Owner-selected Gabberina reference, added alongside the earlier tracks. Spotify's public page was checked on October 12, 2026 UTC: 2026, duration 2:44. No listening, beat analysis or detailed choreography inference is claimed.

Planned use must be resolved through an authorized audio source and the permissions needed for the actual implementation. This selection is not evidence of a license, permission to extract Spotify audio, or completed in-game playback.

### Hardtekkas starting song references

[Hardtekkas](Hardtekkas) is the fourth owner-approved major rival; **Tekkistas** is its optional reputation-unlocked name, tied to existing Friendly/Crew Naming Rights without changing stable faction identity. Full naming semantics and faction backlog: [issue #31](https://github.com/Herbertofury/JetSetCraft/issues/31). Gabberina's retains its jumpstyle/gabber/hardtekk blend and Hardtekk Tutorial reference.

- **HARD-MUSIC-001:** [Drucktherapie](https://open.spotify.com/track/5t2MaaBqEwu7P1RSAUv89Q?si=14a3ff4f0f704745), HRDSND and resonant.live; 2026; 2:45.
- **HARD-MUSIC-002:** [Wake Up](https://open.spotify.com/track/64z5X73349aabORkEdkLau?si=25fe4b1966ab4b48), Dr.Sheppat; 2025; 3:38.
- **HARD-MUSIC-003:** [Break It Down](https://open.spotify.com/track/5Db0K6UhL9e3ywaSCMgTBc?si=abd168dd262240bc), Greb Levah; 2026; 2:47. Additional owner-selected reference; preserve the first two.

Spotify public metadata verified October 12, 2026 UTC. All three remain pending audio/beat/phrase analysis; no BPM, instrumentation, choreography timing or listening claim is inferred from metadata. Preserve original links and resolve authorized sourcing and actual use rights before implementation.

## Rights, accessibility and performance

References provide inspiration, not permission to copy a creator's likeness, costume design, choreography asset, recording or other protected material. Create original characters and assets; document any necessary music/asset permissions for the actual use. Do not extract, redistribute, train on or ship reference recordings merely because links were supplied.

Maintain visual rhythm cues with audio muted, separate music/effect levels, reduced motion/flashing, readable telegraphs and player control. Emotional impact should come from timing, composition, animation and musicality.

Preserve the existing no-cap / no-regression / startup-performance direction. Do not reduce mob coverage, dance variety, supported features or compatibility to make optimization easier. Separately preserve established bounded active-event actors, chunk-safe lifecycle and anti-farm safeguards. Profile and improve client/server frame/tick time, memory, networking, audio, loading and startup; record comparable baseline versus exact-build results. Numeric budgets and a coverage plan remain design tasks, not fabricated benchmarks.

## Actionable implementation and acceptance backlog

- [ ] Review supplied clips directly when accessible; populate factual observations and identify the owner's desired phrases without claiming unviewed details.
- [ ] Define all-mob coverage and an extendable faction × mob × rig × style matrix, including optional-provider and missing-adapter behavior.
- [ ] Select and document the music-to-choreography approach, timing metadata, authoring/generation pipeline and provenance boundaries.
- [ ] Prototype multiple coherent dance phrases and combinations per mob; prove music changes meaningfully affect choreography and transitions.
- [ ] Build distinct exceptional Cumbias, Phonkistas, Gabberina and Hardtekkas signature dance/skate sets with entrance, playable escalation and finale; Gabberina combines jumpstyle, gabber and hardtekk. Review both newly selected Gabberina songs alongside the earlier references.
- [ ] Prototype Gabberina-controlled horse gang → original Hakken Horse human boss; verify source horses remain intact.
- [ ] Extend ownership-aware human boss profiles across the supported mob/faction matrix, with explicit neutral, player, rival, contested and recapture behavior.
- [ ] Test full takeover strips powers, stale ownership cannot select an obsolete boss, post-event surprises preserve normal rewards, multi-rival arbitration is clean and independent defeat persists.
- [ ] Review native animation from multiple angles and terrains for rig/contact quality, skating blends, varied combinations and visual clarity.
- [ ] Verify deterministic significant multiplayer choreography and boss state through save/reload, server restart, lag, late join, disconnect/rejoin, chunk unload, cancellation and simultaneous control changes.
- [ ] Verify optional mods present/absent, source-mob preservation, existing gameplay regression coverage, accessibility and audio cleanup.
- [ ] Profile client/server performance, memory, networking and startup/loading without feature loss or arbitrary coverage caps; fix regressions before acceptance.
- [ ] Gather playtest feedback on musicality, recognizable faction/mob identity, variety, fun, fairness and goosebump-level impact; iterate rather than treating checkbox completion as proof of quality.
- [ ] Attach exact-build native runtime captures, test results, performance comparison and asset/music provenance before checking implementation complete or updating release claims.

Related planning: [Hardtekkas issue #31](https://github.com/Herbertofury/JetSetCraft/issues/31), [Gabberina issue #27](https://github.com/Herbertofury/JetSetCraft/issues/27), [Cumbias issue #28](https://github.com/Herbertofury/JetSetCraft/issues/28), [Phonkistas issue #29](https://github.com/Herbertofury/JetSetCraft/issues/29), [Roadmap](https://github.com/Herbertofury/JetSetCraft/wiki/Roadmap).
