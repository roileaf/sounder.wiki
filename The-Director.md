# The Director

The director reads the active scene and suggests music and ambience that fit it.

![The director](images/director.png)

## What it reads

- The scene's **name** and **folders** ("Swamp", "Tavern", "Hex 10.20 – tunnel")
- Its **background** image file name
- The scene's own **playlist**
- **Darkness** (night or day) and **weather**
- Whether a **combat** is running

The chips under the scene name (*Combat*, *Day*) are what it understood. Hebrew place names are understood too (מנהרה, מערה, חורבות, יער…).

## What it suggests

One music track and up to two ambience layers that complement each other: a second layer only joins if it adds something the first lacks (rain on top of a forest). Under the suggestion you see **why** it fits ("Fits Combat, Day · you played it here before") and a few alternatives to click instead.

Time of day alone is never enough to pick an ambience: "it's night" won't put a ship's deck on an underground tunnel.

## Modes

| Mode | What happens |
|---|---|
| **Off** | No suggestions. |
| **Suggest** | The suggestion is shown; you decide. |
| **Autopilot** | When a scene is activated, its suggestion plays by itself (unless the scene has a linked soundscape or a Foundry playlist of its own). |

## It learns

What you play on a scene is remembered, so next time it comes first. Turn this off with *Learn from what I play*.

## It listens

Music also gets mood tags from how it **sounds**, not only from its name, and the director prefers a next track in the same or a neighbouring **key** as what's playing, so changes sound smooth. See [[Track Analyzer]].
