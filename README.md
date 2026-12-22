# Cláudio Pascoal · Game engineering

I build AI systems and use independent game prototypes to explore how agents can help with planning, implementation, art production and QA. All three projects are works in progress.

[Garden Spirits](#garden-spirits) · [NÁCAR](#nacar) · [The Unfinished Shift](#the-unfinished-shift) · [LinkedIn](https://www.linkedin.com/in/claudiopascoal/)

<a id="garden-spirits"></a>
## Garden Spirits · Petal Sort

**Unity 6 · C# · Mobile puzzle prototype**

<p>
  <img src="images/garden-menu.png" width="31%" alt="Garden Spirits title screen with flower spirits in a forest clearing">
  <img src="images/garden-puzzle.png" width="31%" alt="Illustrated portrait puzzle board with petals sorted into transparent capsules">
  <img src="images/garden-reward.png" width="31%" alt="Restored garden with flowers earned by completing levels">
</p>

Players move petals between glass capsules. Four matching petals bloom into a flower that becomes part of a persistent garden. I built a portrait interface with two visual styles that share the same puzzle state.

**What happens when two moves finish at once?** A player can start a second move while the first is still animating. I reserve the capsules involved in each transfer, keep undo history in move order and wait for the remaining animations to finish before showing victory.

I separated the puzzle rules from Unity presentation. One validation run passed **43 Edit Mode tests**. A separate playback check exercised simultaneous completions, conflicting selections and undo in both visual modes.

<a id="nacar"></a>
## NÁCAR · The Origin of Life

**Unreal Engine 5 · C++ · Procedural worlds**

<p>
  <img src="images/nacar-swim.gif" width="48%" alt="A cell gathers spores and dashes through a gap in the Droplet">
  <img src="images/nacar-combat.gif" width="48%" alt="The player dodges shots and circles the Jellyfish Queen on the Reef">
</p>

*The Droplet and the Reef. I recorded both sequences in Unreal using scripted movement and ability inputs in a test build.*

<details>
<summary>View stills from the two habitats</summary>

<p>
  <img src="images/nacar-droplet.png" width="48%" alt="A single cell following a trail through the first aquatic habitat">
  <img src="images/nacar-reef.png" width="48%" alt="The player approaching the Jellyfish Queen in the reef">
</p>

</details>

A cell evolves across five habitats. Each generation gets a new map, which creates a testing problem. A destination can look connected while the passage leading to it is too narrow for the player.

I wrote an automated test that generates **20 maps across five habitats** and explores each one from the spawn point. The search accounts for the creature’s radius and the distance between samples. It checks every fragment, spring, viewpoint, community and boss location, and reports the stage and seed if a destination is unreachable.

## The Unfinished Shift

**Unreal Engine 5 · C++ · Blueprints · Blender**

This psychological horror prototype revisits an underwater station over four loops. I coordinated story events with lighting, sound and checkpoints.

<p align="center">
  <img src="images/shift-station.gif" width="544" alt="The access light turns green and a pressure door opens onto a blue-lit corridor">
</p>

*Station blockout in Unreal. I scripted the prologue briefing event and player movement in a test build to capture the access light, pressure door and corridor in one take.*

<details>
<summary>View the station lighting pass and the Blender creature study</summary>

<p>
  <img src="images/shift-station.png" width="48%" alt="An early lighting pass inside the underwater station">
  <img src="images/shift-manta.png" width="48%" alt="Three-quarter view of the manta creature tracking a target">
</p>

</details>

**How do you review a blink?** I split the creature work into modelling, rigging and animation tasks. I used fixed poses to compare gaze direction, diagonal movement, eyelid contact and full closure. The later eye study uses 13 shape keys per eyelid. Checking contact and closure on separate frames made it easier to spot gaps.

<p align="center">
  <img src="images/manta-blink.gif" width="540" alt="The manta tracks left and right, then blinks and opens its eye">
</p>

*Manta eye rig in Blender. Two excerpts from the original animation show how the pupil tracks a target and how the eyelids meet.*

<details>
<summary>Inspect the individual poses</summary>

![Blender pose sheet showing the eye looking in different directions and closing](images/shift-eye-study.png)

</details>

## How I worked with agents

I used teams of AI agents to break down features, coordinate asset and code changes, and plan tests. I defined what each task had to demonstrate. For a generated level, that meant a reproducible path check. For a creature rig, it meant the same poses rendered from the same camera. I reviewed those results before integrating changes.

This portfolio contains selected recordings, screenshots, renders and engineering notes. The project files, source code and builds remain private.
