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
| **Silence** | Dead air before the sound starts and after it ends (hover the length). |
| **Peak** | Where a slow-building track reaches full strength (a ⛰ mark by the length; hover it). |
| **Music in ambience** | An ambience file with a tune and a beat in it gets a red *music* tag. |

From these, music earns **mood tags**: combat, boss, heroic, tension, dark, sad, calm and festive. Mystery and travel come only from names, or from your corrections. In the analyzer, green tags were heard in the audio and grey ones came from the name.

A mood heard in the audio **never contradicts the name**: a track called "Action" is never tagged sad, and a "Calm" track is never tagged combat.

## How it changes playback

Four options, each with its own switch in the analyzer's footer (and in the [[Settings]]):

- **Combat music from its peak**: when the [[director|The Director]] starts combat music that builds up slowly, it starts where the track reaches full strength. Only when that point is within the first 90 seconds and the first half of the track.
- **Even volume**: loud music and ambience play softer (by up to 9 dB), so changing tracks jumps less in volume. Nothing ever plays louder than you set it. Your own volume sliders still work on top.
- **Skip silence**: music and ambience start where the sound begins, end where it stops, and loop without the dead air in between. Effects are never trimmed. A track you switch to loop while it plays loops from the end of the file, so you hear its silence at the end once per loop; one that starts looping skips it.
- **No music in ambience**: ambience files with music in them are marked, and the director never picks them as ambience.

## Correcting it

Click a track's **scale**, **key** or **mood tags** to correct them. Tick the moods it really has (all ten, mystery and travel included), pick its key or scale, and **Save**. Your correction always wins, also for the director, and is shared like the rest of the results. **Back to what was heard** removes it. Corrected tags show in amber with a pen mark.

## More like this

Hover a row and click the **copy icon** at its end: the analyzer lists the tracks that sound most like it (tempo, energy, how busy, brightness, mood and key), best match first, with a percentage. The × on the banner goes back to all tracks.

## Key matching

When the [[director|The Director]] picks the next music track, one in the **same or a neighbouring key** as what's playing wins a close call, so changes between tracks sound smooth. Neighbouring keys follow the Camelot wheel: the relative major or minor, or a fifth up or down. In the analyzer, keys that match the music playing now are highlighted. Key never beats fitting the scene: it only breaks ties.

**Tempo** works the same way: a track about as fast as the one playing (or at double or half its speed) wins a close call. Tracks without a clear beat are left out of this. Turn it off with *Match the tempo* in the [[Settings]].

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
- Only the start of a file is fetched (about 3 MB), plus its last few seconds for the silence at its end; its full length is worked out from the file size.
- **Long mixes** (over 10 minutes) are heard in four pieces from across the file, so an hour-long mix isn't judged by its intro. Its beat comes from its busiest pieces.
- **Syrinscape can't be analyzed.** Syrinscape doesn't let other websites read its audio, so its music keeps the tags from its name and soundset, and has no key.
- Turn it off with *Listen to tracks* in the [[Settings]].
