# Soundscapes

A soundscape is a whole place in sound: a misty swamp, a busy tavern, a manor in a thunderstorm.

![The Soundscapes tab](images/soundscapes-tab.png)

## What's in one

- **Ambience layers**: looping sounds that play together, each at its own level (wind, rain, a crackling fire). Loud ones are turned down and silence at a file's ends is skipped, so loops have no gap, once Sounder has listened to the file. Files longer than about 10 minutes loop whole.
- **Spot effects**: short sounds at random times, each from a random side (a bird call, a wolf howl, distant thunder).
- **Music**: a track or a whole playlist. It fades out whatever music was playing.
- **Syrinscape**: a mood and looping elements, saved from the live mix.

## Making one

The quickest way: build a mix on the [[deck|The Deck]] (take the director's suggestion, add layers from the library), then press the **bookmark** button on the ambience slot. You can link it to the current scene in the same step. With *Suggest spot effects for new soundscapes* on, Sounder adds a few short effects from your library that fit (frogs for a swamp, drips for a cave).

Or press **New soundscape** and build it in the editor.

## The editor

![The soundscape editor](images/soundscape-editor.png)

Name, icon, music and fade at the top; then the ambience layers, each with a level, a preview button and a file picker. *Add tracks from playlist* brings in a whole playlist as layers.

![Spot effects](images/soundscape-editor-spot-effects.png)

Each spot effect lists one or more files (one per line; wildcards like `sounds/birds/*.ogg` work; Syrinscape one-shots go in as `syrinscape:e:1234`). Set how often it fires (*every 30 to 90 seconds*), its volume, and how far left and right it may sound.

### Adding sounds from the Sounder window

Keep the Sounder window open next to the editor:

- **Drag** any sound from the Library or Soundboard tab onto the editor. Drop it on a **spot effect** to add it as another file of that effect, on a **layer** to replace its file, on **Add spot effect** or **Add layer** to make a new one, or on **Music** to set the soundscape's track. Sounds from Foundry's own playlist sidebar drop the same way.
- Or click the **+** on a sound while an editor is open: effects become a new spot effect, ambience a new layer, music the soundscape's track. With several editors open, it adds to the one you used last.

Syrinscape one-shots can be spot effects; layers and music need a file.

## The card buttons

On each soundscape card, from left to right:

| Button | What it does |
|---|---|
| ▶ | Play (or stop) it |
| Link | Link it to the scene you're viewing: it plays when that scene is activated |
| Combat | Use it when combat starts |
| Pencil | Edit |
| Book | Copy its [[journal link|Journal Links]] |
| Copy | Duplicate |
| Bin | Delete |

*Fits this scene* marks the ones that match the active scene. You can also **drag a card into a journal page** to drop a play button there.

## Scenes and combat

Link a soundscape to a scene and it plays when the scene is activated (*Soundscapes follow the scene*). Mark one for combat and it takes over when combat starts, then hands back what was playing when the fight ends.
