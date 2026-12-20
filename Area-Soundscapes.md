# Area Soundscapes

Make a part of a map sound different: the tavern inside the town, the waterfall at the edge of the forest.

## Set one up

1. Draw a **region** on the scene (Regions layer).
2. Add the behavior **Sounder: soundscape** to it.
3. Pick a soundscape.

While the party stands in the region, its soundscape plays; when everyone has left, the sound from before comes back.

## How it behaves

- Regions can **overlap or nest** (a tavern inside a town): the one entered last wins.
- Only **player tokens** count, unless you untick *Only player tokens*.
- Areas **wait during combat**: combat audio wins until the fight is over.

> **First time after installing or updating:** Foundry learns about new region behaviors when the world starts. If *Sounder: soundscape* isn't in the list, return to setup and launch the world again (a browser reload isn't enough).

Turn the whole feature off with *Area soundscapes* in the [[Settings]].
