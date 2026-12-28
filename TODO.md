# Current work

Updated 2026-11-10. This is the single active task list. [Documentation index](docs/README.md) · [Implementation ledger](docs/IMPLEMENTATION_STATUS.md) · [Merged reports](reports/README.md).

Numbers never change and are never reused: a new task takes the next one, a new step the next letter. Next free number: 17. When a task is added or closed, update the index too.

## Index

| Section | Open tasks |
|---|---|
| [Map delivery](#map-delivery) | **1** room clusters · **2** small ruins · **3** boat and arrival dock · **4** island progression · **5** water, giant feet, heat · **6** rewards and village return · **7** teaching encounters · **8** validate the map |
| [Systems and design work](#systems-and-design-work) | **9** enemies · **10** hidden tiles and walls · **11** stats and damage contract · **12** net, bridges, lighthouse · **13** audio and elevation cues · **14** real-world references · **15** story graph, saves, stations · **16** private hosting |

## Map delivery

Follow the [cluster/connector/secret/shortcut plan](docs/STORY_DESIGN.md#0-current-map-plan-room-clusters-and-branching-connections). Systems being available does not mean their content has been placed.

- [ ] **1.** Arrange dense, irregular room clusters separated by branching playable connectors; add local loops, regional shortcuts and reserved secret-room pockets. Most rooms stay low; each area has at least two varied rooms, with each boss arena a single tall room.
- [x] Place the crystal quest keeper near the top of the lighthouse interior; spread its five mages across landings. Sword is now taken from the dead skeleton after Sand Cave.
- [ ] **2.** Author the small ruins below the lighthouse: open entrance, at least two compact varied rooms, sword-breakable internal barriers, three unique interactable crystals and a short quest-return loop.
- [ ] **3.** Configure departure boat and arrival dock/lighthouse; keep sea left of West Shore and keep the two landmasses physically disconnected. First voyage must run the tentacle survival/shipwreck and leave no usable boat.
- [ ] **4.** Build the island's west → marsh → rocky plateau → volcano progression, north/south/east shore satellites, and maze/surface cross-links. Preserve useful existing rooms/IDs and hand-shaped shore pools.
- [ ] **5.** Place thick water, giant feet, heat previews, cool retreat points and later movement/heat-resistance rewards. Do not require giant climbing, hidden upgrades or an ability obtainable only beyond its own gate.
- [ ] **6.** Author the remaining [accepted rewards and village return route](docs/plans/PROGRESSION_REWARDS.md): Ape dash, marsh double jump, cool-foothill heat resistance and the canopy return. Sword/climb placements are delivered. The initial wavedash gap remains a pre-departure return gate, with a jump-only alternate route.
  - [ ] **6a.** Author the accepted village skill-point quests and broader ability-page presentation. [Climb and stamina-orb policies are settled](docs/plans/PROGRESSION_REWARDS.md); dash crystals are removed.
- [ ] **7.** Author teaching encounters for existing timed spikes/triggers/patrols and optional discoveries. New discoveries are interactable fragments, upgrades, NPCs or encounters; no new passive stars.
- [ ] **8.** Validate seams, four-sided resizing, conditional variants, safe entrances/spawns, progression-state reachability, quest events and shortcut travel times. Keep isolated movement tests separate from full encounter tests.

## Systems and design work

- [ ] **9.** Enemies
  - [ ] **9a.** Composition: implement the [reviewed Enemy-tab composition model](docs/plans/ENEMY_COMPOSITION_REVIEW.md) in small supported slices; preserve current Ape phase/loadout controls and existing catalogue/profile authority. The review is complete; generic runtime/schema/UI changes remain.
  - [ ] **9b.** Still missing from it: conditions/phases, active summoners, configurable attached weapons/effects, conditional death actions, item drops and explosions. Shared health, patrol and brood foundations already exist.
  - [ ] **9c.** Add accurate cornered coverage for further flying/leap/projectile runners as their shared models are implemented. [Grounded Hornback/library charge coverage is delivered](reports/ordinary-cornered-2026-11-10/README.md), alongside the existing Ape adapter.
- [ ] **10.** Complete progressive occluded hidden-tile discovery, pogo/non-pogo hazard distinctions, damage-based tough walls and a distinct hidden-wall discovery sound. Punch reveal and three-hit sword-breakable walls already exist.
- [ ] **11.** Decide final stat names/budget and the multi-hit damage/knockback contract before implementing Dexterity/Constitution/Attack derivation or route-affecting base nerfs.
- [ ] **12.** Finish net capture animation, flexible bridges and lighthouse mirror/flame interaction; place dialogue/quests and agreed branch rewards.
- [ ] **13.** Evaluate positional audio and research elevation cues before implementing them.
- [ ] **14.** Develop region-specific real-world references/city-jungle direction and update visible legacy protagonist labels where appropriate; preserve licensed source names and save-directory compatibility.
- [ ] **15.** General story-event graph authoring, save slots, map stations, per-screen exploration and animation-driven state endings remain later system work; named flags and NPC transactions are already available.
- [ ] **16.** Optional private hosting remains undecided. Public web export/deployment is already configured; do not redo it as an unimplemented feature.

## Explicitly deferred and proposed

- **Ape true form:** keep the charcoal/silverback phase-two artwork deferred in `pixel-art/ape-phase2/`. Runtime uses the original Ape with its red pulse.
- **Older Kraken fight:** head-window combat, climbable tentacles, three phases, ink and Undertow are separate historical proposals. They are not requirements for the first crossing; ink geometry/cap and any future sea-return policy need decisions.
- **Reference-game ideas:** charms, crests, tools, familiars and the long ability catalogue are preserved in [the original backlog record](reports/consolidated/PROJECT_HISTORY.md#todo), not accepted implementation commitments.
- **Optimizations:** measure again before reviving deliberately rejected/deferred pooling, batching, undo-storage or label/grid changes. Historical measurements are in `OPTIMIZATION_RESULTS.md` and the merged history.

## Recent delivery

[Sword skeleton and branch reward](reports/sword-skeleton-2026-11-10/README.md): take Sword from the dead skeleton after Sand Cave; Climb is in Treetop Village. Keeper retains the crystal quest. Dash crystals are removed, including editor/runtime support and obsolete saved-room entities.

[Integer resources and scores](reports/integer-resources-2026-11-10/README.md): continuous accounting every twelve active physics frames; immediate action costs; legacy save truncation; integer stress percentages, heat controls, F3 and catalogue scores. Physics/input remain precise at 60 Hz.

[Checkpoint areas](docs/RESPAWN_POINTS.md) replace tiny map markers: user-drawn activation rectangles, lowest safe grounded anchors, airborne activation and 75 migrated story/layer checkpoints.

Retained [room layers](docs/ROOM_LAYERS.md) now keep interiors loaded with darkened, frozen inactive planes and active-only audio. The two Cove Town houses and lighthouse interior are layers; the lighthouse roof is part of Shore.

The [implementation ledger](docs/IMPLEMENTATION_STATUS.md) records delivered systems and limits: lighthouse quest/inventory/boat encounter, new environmental mechanics and abilities, HUD/stress capacity, full stamina regeneration, room resizing/variant synchronization, patrol/trap authoring, punch, attack controls and Ape triggers.

The original full checklist, completed entries and idea catalogue are preserved in [Project history](reports/consolidated/PROJECT_HISTORY.md#todo). Historical fix prompts and measurements are in the [report index](reports/README.md); reproduce old findings before promoting them to current tasks.
