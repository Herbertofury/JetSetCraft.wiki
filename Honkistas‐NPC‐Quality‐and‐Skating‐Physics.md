# Honkistas NPC quality and skating physics

**Owner-selected quality target, October 20, 2026. Design and implementation requirements, not a shipped-feature claim.**

The circus/clown crew is the **Honkistas**. This reference supplements their existing costume, dance and music collection, named members, recruitment/skin plans and surprise-after-surprise encounter. It does not replace Sav, PESTRiCA, Tay, mennah or Plague, or create another faction.

## Selected CPM benchmark

- Supplied file: **PierrotThefreakCircus-Model.cpmmodel**.
- Embedded name: **Pierrot The freak Circus - Model**.
- Embedded credit: **Model by: Hibrook | Game for: Neko Bueno**.
- SHA-256: fdc031dae4f924f82cc748ecde24f7a6c777be6463c20bb0da3d9ce277884c26.
- Container inspection: 130,127 bytes; valid checksum; embedded model/overflow data and a 256 × 256 preview image. No remote resource was fetched during this inspection.

The owner selected this as the desired level of NPC detail and presentation, especially for the Honkistas. The embedded preview shows a strong theatrical face, long white hair and red/black circus styling. That preview is not a verified in-game render or a complete rig inspection. Geometry, materials, animation channels and existing physics still require direct model/runtime review.

Preserve creator credit and the original file. Use it as a quality reference, not permission to claim another creator's work as original. Confirm adaptation and redistribution rights before shipping the supplied model or derived assets. Do not publish private download links or assume a model-file checksum establishes a license.

## Required visual quality

- Distinctive, polished character silhouettes, expressive faces and carefully authored hair/costume detail, readable both close up and in moving crowds.
- Original Honkistas member variation, not identical bodies with recolored clothes. Keep each named member recognizable.
- Finished front, back, side and skating views. Match the selected quality benchmark in actual gameplay, not only in a flattering still image.
- Good shoulders, elbows, knees, hands and costume deformation during skating, tricks, dance, taunts and combat. Avoid stiff mannequin poses and intersections concealed by camera framing.
- The same high bar applies to other non-mob music crews with their own identities; the circus treatment belongs specifically to Honkistas.

## Hair and loose parts must respond to skating

The owner's requirement is **motion-responsive secondary physics**, not a looping sway unrelated to movement. Identify eligible parts on each authored NPC: hair locks and tails, loose ribbons, hat tails/tassels, coat hems, loose cuffs, pendants or bells where present. Rigid ornaments, attached collars and roots should remain anchored rather than wobbling indiscriminately.

Required motion cases:

1. Acceleration and braking produce believable lag, follow-through and settling.
2. Turns, powerslides and spins produce directional trailing and recovery.
3. Jumps, airtime, landings, grinds and transfers produce controlled responses without explosive snapping.
4. Dance and head/torso gestures combine with secondary motion without destroying intentional choreography or facial readability.
5. Idle settles naturally; stopping, pausing or changing states does not leave parts vibrating forever.

Use constrained, damped motion with bounded timesteps and stable attachment roots. Define per-part stiffness, damping, mass response and limits as authored settings, not one global floppy-hair preset. These are implementation directions, not proof that the supplied CPM already contains such a system.

## Integration and safety boundaries

- Blend secondary motion with the primary CPM/character animation instead of overwriting bone ownership unpredictably.
- Keep cosmetic motion separate from authoritative movement, hitboxes, damage, trick scoring and AI. Hair simulation must not decide a hit or change skating traction.
- Prevent hair and clothing from passing through the face, torso, arms, ride equipment or held TaCZ weapons. Handle both hands and all supported ride poses.
- Reset or safely reinitialize on teleport, dimension change, entity replacement, death, reconnect, model reload and large time discontinuities.
- Preserve character identity, saved customization and source-owned mob behavior. A renderer/physics failure must leave a usable fallback rather than an invisible NPC or broken movement.
- Use distance/visibility-based simulation budgets and measured crowd workloads. Blend quality transitions so hair does not pop; do not claim performance without measurements.
- Provide reduced-secondary-motion options and readable effects without erasing the character's silhouette.
- Follow the existing version/loader architecture and first-target priority; do not treat a CPM file as automatic compatibility with every target.

## Implementation and acceptance checklist

- [ ] Inspect the supplied CPM in a trusted local/native CPM workflow; inventory parts, hierarchy, materials, animations and any existing physics.
- [ ] Record reference/adaptation rights and retain credit before distributing assets.
- [ ] Produce original Honkistas member sheets and in-game models at the selected quality level.
- [ ] Separate rigid, animated and physics-driven parts with explicit ownership and collision envelopes.
- [ ] Implement movement-driven hair/loose-part response and interruption/reset handling.
- [ ] Test normal skating, acceleration, hard braking, sharp turns, slides, spins, jumps, landings, grinds, transfers, dance and held-weapon poses.
- [ ] Test low/high frame rates, variable frame time, pauses, teleport, reload, disconnect, multiplayer late join and dense NPC crowds.
- [ ] Capture close and ordinary gameplay views, including opposite-side and rear views, and review clipping, silhouette, settling and choreography.
- [ ] Measure client frame time, allocation and simulation cost; keep untested versions and configurations explicitly open.
- [ ] Obtain visual acceptance separately from structural tests. A valid file, successful import or static preview is not finished quality.

[Existing Honkistas roster and encounter requirements](Music‐Driven-Dances-and-Mob‐Themed-Bosses) · [Animation and model research](Research-Animation-Models-and-Creators) · [World physics](World-Physics) · [Roadmap](Roadmap)
