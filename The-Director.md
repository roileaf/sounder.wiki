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

Beside **Play**:
- **Headphones** plays the suggested music and ambience together, only for you, so you can hear it before the table does. Click again to stop; Play stops it too. Turn it off with *Preview suggestions*.
- **Shuffle** steps to the director's next suggestion for the scene (another track and ambience) and wraps back to the best. While you're listening, the preview moves along with it. A new scene starts from the best again, and Autopilot always plays the best. Turn it off with *Another suggestion button*.
- **Never suggest this** (the 🚫 button; open the card's details if it shows as one line) keeps a sound out of the director's picks, on this scene or everywhere.

## Never suggest this

Choose which of the suggested sounds to leave out, and where. The director then skips them in its suggestions, on Autopilot, in fight music and in the soundscapes it builds. It goes by file, so a track stays out whichever playlist it's in. You can still play it yourself.

*Never suggest* in the Sounder window's menu lists everything left out; tick a sound to let it back in. A soundscape the director built earlier plays without a sound you left out since, and the saved soundscape stays as it is. Turn this off with *Never suggest this*; the list is kept.

## How it chooses

Time of day alone is never enough to pick an ambience: "it's night" won't put a ship's deck on an underground tunnel. Voices (chants, prayers, whispers) are only suggested as ambience in temple scenes, and a single character's quoted line never is; you can still play them yourself. When two layers fit equally, your own playlists come before Syrinscape.

**Once you use a suggestion it goes quiet.** After you press Play, or the director starts music itself, the suggestion goes away until the scene changes, a fight starts or ends, or the music stops. To see another sooner, press **Shuffle** in the main window, or skip the track. Turn this off with *Quiet once a suggestion plays*.

The suggestion leaves out what you already used: music played lately comes back only when nothing else fits. While the ambience playing fits the scene it stays, and only new music is suggested; Shuffle still steps to other ambience.

The arrow at the top right of the card shows or hides the details (why it fits, the alternatives). The card stays the way you leave it.

## The tension dial

The slider under the music in the [[Mini Player]] sets how tense the music should be: **By scene, Calm, Uneasy, Tense, Menacing, Dread**. Let go of it and the music blends into a track that fits both the place and the tension, and what follows stays at that level.

- The dial's mood replaces the scene's, so a "Dark Forest" can be calm. The place, weather, genre, key, tempo and *Never suggest* still count.
- It goes by each track's mood tags and by how intense it was [[heard to sound|Track Analyzer]]. Syrinscape can't be measured, so its music goes by its tags only.
- While nothing plays, the dial starts nothing; it only changes what the director suggests.
- Tracks it picks aren't remembered as favourites for the scene.

**In a fight** it sets how hard the music hits: **By fight, Light, Steady, Fierce, Brutal, Epic**. While it's turned, the [[fight's own changes|Combat Music]] wait.

All the way left, the music goes back to your combat playlist or the soundscape that's on, or else to the director's pick. The dial returns there by itself when you activate another scene, and when a fight starts or ends. It needs the director on. Turn it off with *Tension dial*.

## Modes

| Mode | What happens |
|---|---|
| **Off** | No suggestions. |
| **Suggest** | The suggestion is shown; you decide. |
| **Autopilot** | When a scene is activated, its biome soundscape (built if needed) or its suggestion plays by itself (unless the scene has a linked soundscape or a Foundry playlist of its own). |

## It keeps to your game's genre

A starship track doesn't belong in a fantasy game, and a dragon theme doesn't belong on a space station. The director leaves out music and ambience whose names point to another genre than your game's: sci-fi words (starship, laser, cyberpunk, deep space…), modern words (police, car, subway, helicopter…) or fantasy words (dragon, wizard, elven, medieval…). Tracks whose names don't say stay in, and sound effects always do. Words that Pathfinder has too (office, elevator, gunshot, siren) don't count.

The genre is guessed from the game system: PF2e, D&D and most fantasy systems are fantasy; Starfinder, Cyberpunk, Alien and Lancer are sci-fi; Call of Cthulhu, Delta Green and Vampire are modern. A system Sounder doesn't know lets every genre in. Pick the genre by hand, or turn this off, with *Keep to the game's genre*. Syrinscape sounds use Syrinscape's own fantasy and sci-fi sections; Ivan Duch's tracks use his own sci-fi tags, and Tabletop RPG Music's tracks the composer's settings.

## It keeps the music going

When music the director picked (on Autopilot, or with *Play this music*) nears its end, the director fades into the next best fit for the scene instead of the next track in that playlist. It skips the track that's ending, the same file in other playlists, and the last few tracks it chose, so a long pack doesn't drift away from the scene or repeat itself. In a fight it does the same with fight music: when a fight track it picked ends, the next one fits how the fight stands, so a long fight never falls silent (unless you set up a combat playlist or soundscape, which carries the fight itself). Pressing *Next* on music the director picked plays its next pick too. Music you start yourself, looping tracks and Syrinscape music still follow their own playlist. Turn this off with *The director keeps the music going*.

## Soundscapes the director builds

When the scene names a place (forest, swamp, cave, city…), the director can build a whole soundscape for it: fitting music, up to two ambience layers, spot effects for the place, and sounds for the **creatures** on the scene. Press **Build** in the director panel or the mini player. It is saved once per biome ("Forest · Night", "Swamp · Rain") and reused whenever you're in such a place again; edit it like any soundscape and the director keeps your version. On Autopilot it builds and plays by itself.

**Creature sounds.** Sounder reads each visible creature's name and its type or traits, in any game system (PF2e and SF2e traits, D&D 5e types such as "fiend (demon)", plain fields elsewhere). Traits count more than names, and a narrow trait more than a broad one. It then finds effects voiced by them in your playlists and in Syrinscape (when they fit equally, your own files come first): a wolf howls, a boggard croaks, a Shadow hisses like a specter. A Syrinscape one-shot named only "Growl 2" counts when its soundset names the creature. Attacks, deaths and spells are left out, and so are hidden tokens, so a sound never gives an ambush away. Place or reveal a creature mid-session and its sounds join the playing soundscape within a moment.

The **Creature sounds** window (paw button, or the module settings) shows each creature on the scene, the words Sounder read from it, and the sounds it would get, with a preview. Below is the table that links your system's words to how sounds are named (Syrinscape uses D&D names): `boggard → frog, croak`, `fiend → demon, devil`. Change any row, add your own, or click a creature's unlinked word to start one.

**In the mini player.** A *Creatures here* row lists sounds for the creatures on the scene. Select a creature's token and it narrows to that creature's sounds (hidden tokens too, since you picked them). Each sound has a headphones button to **listen first** (only you hear it) and a button to **play it for everyone**; sounds with several variants pick one at random each time.

**One loudness.** Creature sounds play about equally loud, whichever pack they come from: the ones you play by hand and the ones the director adds to a soundscape, where the effect's own volume still counts on top. Syrinscape's audio can't be measured, so its sounds keep their level; see [[Syrinscape]]. Turn this off with *Even out creature sounds*.

**Music that fits the moment.** Outside combat the director avoids loud, busy tracks for quiet scenes (night, calm, sad, mystery), going by how each track was heard to sound.

## It learns

What you play on a scene is remembered, so next time it comes first. Fight music only counts toward that scene's fights, and calm music only toward its calm moments, so a combat track isn't suggested once the fight is over. In a fight it only breaks ties, so a favourite doesn't win at every stage. Turn this off with *Learn from what I play*.

## It listens

Music also gets mood tags from how it **sounds**, not only from its name, and the director prefers a next track in the same or a neighbouring **key** as what's playing, and with a similar **tempo**, so changes sound smooth. Turn the tempo part off with *Match the tempo*. See [[Track Analyzer]].
