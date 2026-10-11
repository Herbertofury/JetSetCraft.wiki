# Gabberina's and the Gang War Campaign

> **Status: requested design / to-do backlog. Not implemented or runtime-verified.** This page records the owner's October 10, 2026 (UTC-06:00) direction. It does not change the shipped capability claims in [Release Status](Release-Status).

Tracking: [GitHub issue #27](https://github.com/Herbertofury/JetSetCraft/issues/27) · [All-gang presentation direction](https://github.com/Herbertofury/JetSetCraft/issues/27#issuecomment-6105520015) · [Gang-control campaign](https://github.com/Herbertofury/JetSetCraft/issues/27#issuecomment-6105630795)

## The fantasy
**Gabberina's** are an exclusive crew of human adult women: extraordinarily stylish elite skaters and dancers, gabber-inspired clothing, an intense gabber soundtrack, and seamless **gabber dancing while skating**. They are boss-level competitors, challenging through mastery, choreography and surprising combinations rather than inflated numbers alone.

They should be fun, fierce, replayable and spectacular. Their entrance, music intro and challenges should aim to give players goosebumps. The same emotional quality target applies to **every mob gang**, with Gabberina's receiving the standout treatment.

## Core campaign loop
1. Discover independent mob gangs and their distinct competitive challenges.
2. Win control/allegiance through clearly scored skating, dance, Flow and style encounters.
3. Gabberina's actively pursue other gangs and contest the player's gains.
4. Choose between recruiting, defending, reclaiming and counterattacking. Show neutral, player-controlled, rival-controlled and contested states.
5. Escalate the rivalry through harder encounters, changing control, dramatic music and increasingly impressive crew performances.
6. Unlock a decisive final showdown through explicit campaign conditions. Defeating Gabberina's produces a **persistent campaign victory**, not an endless automatic reset. Optional rematches/new campaigns must preserve the completed outcome.

Finalize capture rules, gang benefits, unlocks, loss/recovery rules, finale requirements and multiplayer ownership during design. Rival pressure must be visible and fair, with comeback paths and no mandatory offline punishment or repetitive defense chores.

## New requirement: mixed mob abilities
Give Gabberina's a **wild mix of other mobs' abilities** to make their encounters fun, challenging and intense. Preserve their human crew identity while letting each member express a distinctive hybrid ability kit through skating and dance.

### Proposed directions, not finalized mechanics
| Ability inspiration | Possible skating/dance expression | Counterplay requirement |
| --- | --- | --- |
| Slime-like elasticity | Beat-timed bounce launches, springing aerial tricks and rebound lines | Visible landing zones and a dodge/route response |
| Enderman-like displacement | Short, rhythmic repositioning into a new line or crew formation | Clear departure/arrival cues, safe destinations and a response window |
| Spider-like agility | Wall traversals, ceiling-adjacent transfers and sharp vertical route changes | Readable reachable paths; no unavoidable off-screen attacks |
| Breeze-like wind | Gust-powered redirects, aerial passes and coordinated wind lanes | Telegraph direction and allow timing/positioning counters |
| Skeleton-like precision | Accurate ranged pressure while maintaining a skating line | Aiming cues, cover/dodge options and bounded pressure |
| Creeper-like explosive tension | Charged beat-drop bursts or shockwave-style challenge hazards | Audible AND visual countdown, safe escape window; terrain damage off by default |
| Other supported mob gangs | Themed mobility, defense, control or teamwork combinations | Explicit compatibility, cooldown and fairness review |

These examples are proposals to evaluate, not a promise that every mob or provider ability is supported. Use native or safely adapted capabilities only after checking the actual mob/API and the compatibility covenant.

### How combinations stay fun
- Give individual crew members distinct roles and readable silhouettes; coordinate complementary abilities instead of giving everyone every power.
- Mix abilities into deliberate sequences: telegraph → mobility/setup → pressure → recovery/counter window.
- Tie borrowed mob abilities to controlled source gangs. Full player takeover removes the corresponding ability; see the core rule below.
- Keep cooldowns, range, target selection, simultaneous hazards and crowd control bounded. No permanent stun-locks, unavoidable teleport hits or unreadable effect spam.
- Preserve source mobs' UUIDs, ownership, inventories, AI, saves and provider state. Do not copy arbitrary entity internals or replace other mods' mobs to obtain powers.
- Provide safe fallback kits when an optional provider is absent. Reconcile compatibility, licensing and assets per provider.

## Core rule: take their gangs, strip their powers
**Owner-requested gameplay rule:** when the player fully takes over a mob gang from Gabberina's, Gabberina's lose that gang's corresponding mob ability. This is a core campaign mechanic, not merely an optional ability-pool idea.

The strategic loop is scout their current abilities → choose a gang whose power enables a dangerous combo → win full control → visibly strip that power from the rival crew → exploit the changed encounter → defend your gains and push toward final defeat. For example, taking their displacement source could dismantle a teleport-plus-burst combo; exact mob mappings remain design proposals.

- Show each borrowed power's source gang and control state before a challenge, plus a clear ability-lost payoff when takeover completes.
- Partial capture and contested ownership must not be presented as full takeover. Define the precise completion condition and a deterministic, server-authoritative transition.
- Do not silently restore stripped powers during an encounter. Specify safe handling for already-started abilities and simultaneous ownership changes.
- Decide and document whether full Gabberina recapture restores the associated ability, when that happens and how it is telegraphed. Recapture/restoration details remain to be finalized; preserve the persistent final-victory state.
- Keep their core skating/dance mastery challenging after borrowed abilities are stripped, without secretly replacing the removed powers or erasing the player's strategic reward.

## Goosebump-level presentation for all gangs
- Anticipation: recognizable motif, spatial approach cues, tension and contrast.
- Reveal: synchronize the musical drop, entrance silhouette, crew formation and signature movement phrase.
- Identity: unique music, styling, choreography and challenge pacing for every gang, not the same intro reskinned.
- Escalation: carry the energy into playable rounds, rival call-and-response, clutch moments and a memorable finale.
- Replay: short/skip options and clean interruption recovery; keep repeat challenges fast.
- Accessibility: visual rhythm cues when muted, separate audio levels, reduced motion/flashing and readable hazards. Impact comes from composition and timing, not excessive volume or involuntary camera movement.

## Art and audio
Create original characters, outfits, choreography and assets. Use original or properly licensed gabber music with documented redistribution rights. Reference links are inspiration, not permission to extract recordings or copy performers.

### Owner references
- https://www.tiktok.com/@krasnadevicca/video/7495339633677585671?q=gabberina&t=1791691580148
- https://www.tiktok.com/@_d3plorable/video/7694236678759697694?is_from_webapp=1&sender_device=pc
- https://open.spotify.com/track/7rOcKvntilTERy7JW9rrPx?si=505271b150414e7a
- #gabber #gabberina

Audiovisual references still require direct review during design; this page does not claim they were independently analyzed.

## Implementation to-do and acceptance gates
- [ ] Reconcile this design with existing gang, territory, posse, movement and provider architecture.
- [ ] Finalize roster, identities, outfits, ability kits, capture rules, progression, rewards and final-defeat conditions.
- [ ] Build a mob-ability compatibility matrix with provenance, API boundaries, fallback behavior and safe combinations.
- [ ] Prototype capture → defense → recapture → escalation → final victory.
- [ ] Implement and test full takeover → corresponding rival ability removed, including meaningful combo disruption and visible source-gang/loadout feedback.
- [ ] Define partial/contested control, simultaneous captures, in-flight ability handling and recapture/restoration rules.
- [ ] Verify stripped powers remain unavailable after save/reload, disconnect/rejoin and server restart; synchronize the authoritative state to all clients.
- [ ] Prototype ability choreography, telegraphs and counterplay before adding full visual spectacle.
- [ ] Storyboard distinct gang entrances and music timing, with Gabberina's as the flagship.
- [ ] Verify real gameplay animation, foot contact, momentum, grind/air transitions, recovery and group synchronization.
- [ ] Test simultaneous challenges, interruption, retry, ties, loss/recovery, disconnect/rejoin, chunk unload and save/reload.
- [ ] Verify final defeat persists and optional replay cannot silently erase campaign completion.
- [ ] Playtest for intensity, fairness, strategic variety, awe and fun; record player feedback rather than guaranteeing an emotional reaction.
- [ ] Profile full-crew client/server performance, memory, network traffic and startup/loading time. Continually improve speed without capability loss or regressions.
- [ ] Preserve vanilla and optional-mod movement/combat ownership, equipment persistence, gang state and save compatibility.
- [ ] Validate audio-off, reduced-motion/flash and other accessibility modes.
- [ ] Document original/licensed asset provenance and redistribution rights.
- [ ] Attach native runtime evidence and update wiki/issue completion states only after the exact build passes.

See also: [Gang Wars, Boombox & Mob Atlas](Gang-Wars-Boombox-and-Mob-Atlas) · [Territory & Reputation](Hangouts-Territory-and-Reputation) · [Roadmap](Roadmap) · [Testing](Testing-and-Verification).
