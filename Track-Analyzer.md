# Track Analyzer

Sounder doesn't only read track names: it **listens** to them.

![The track analyzer](images/track-analyzer.png)

## What it measures

The GM's browser listens to each playlist file **once**, in the background, while you play. It measures:

| | |
|---|---|
| **Length** | The file's real length. Long loops never end up as spot effects. |
| **Tempo** | Beats per minute, when there is a clear beat ("—" when there isn't). |
| **Energy** | How loud it plays on average. |
| **Scale** | The mode on the keynote: Ionian (plain major), Aeolian (plain minor), or Dorian, Phrygian, Lydian, Mixolydian, Locrian, harmonic minor when one fits clearly better. Hover it for what that mode sounds like. |
| **Key** | The musical key (C major, F♯ minor…). |
| **How busy it is** | How often new notes and hits start. This is what tells fight music apart. |

From these, music earns **mood tags**: combat, boss, heroic, tension, dark, sad and calm. In the analyzer, green tags were heard in the audio and grey ones came from the name.

A mood heard in the audio **never contradicts the name**: a track called "Action" is never tagged sad, and a "Calm" track is never tagged combat.

## Key matching

When the [[director|The Director]] picks the next music track, one in the **same or a neighbouring key** as what's playing wins a close call, so changes between tracks sound smooth. Neighbouring keys follow the Camelot wheel: the relative major or minor, or a fifth up or down. In the analyzer, keys that match the music playing now are highlighted. Key never beats fitting the scene: it only breaks ties.

## Opening it

- The **⋮** menu in the Sounder window's title bar → **Track analyzer**.
- Click the *Listening to tracks…* line in the Sounder window while it's listening.
- Macro: `game.modules.get("sounder").api.analyzer()`

![The window menu](images/window-menu.png)

## In the window

- **Progress**, with **Pause** and **Listen to the rest**.
- **Listen again** measures every track again (for example after replacing files).
- **Music / Ambience / Effects** and a search box.
- **Mood chips** with how many tracks earned each mood; click one to see those tracks.
- **Sortable columns**: track, length, BPM, energy, scale and key.
- **Headphones** to preview a track for you alone.

## Good to know

- It runs off the main thread, a file every half second or so, so play doesn't stutter. A large library (a thousand tracks or more) takes about 20 minutes, once.
- Results are saved in `Data/sounder-data/audio-analysis.json` and shared by every world and every GM browser. If two GMs are online, their results merge.
- Only the start of a long file is fetched (about 3 MB); its full length is worked out from the file size.
- **Syrinscape can't be analyzed.** Syrinscape doesn't let other websites read its audio, so its music keeps the tags from its name and soundset, and has no key.
- Turn it off with *Listen to tracks* in the [[Settings]].
