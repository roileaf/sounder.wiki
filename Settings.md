# Settings

Every feature has its own switch under **Game Settings → Sounder**. *World* settings apply to everyone; *client* settings only to the browser you set them in.

On the settings page they are sorted into folding groups: Director, Music and volume, Combat, Scenes and soundscapes, Windows and buttons, Where sounds come from, and Syrinscape. Searching opens the groups with a match.

![Sounder settings](images/settings.png)

## Director and music

| Setting | Scope | What it does |
|---|---|---|
| Director | world | *Suggest* shows the music and ambience that fit the active scene. *Autopilot* also plays them when a scene is activated or combat starts. |
| Learn from what I play | world | Remember what you play on each scene and suggest it first next time. |
| Keep to the game's genre | world | *Automatic* guesses fantasy, modern or sci-fi from the game system; or pick one, or *Off*. The director leaves out music and ambience whose names point to another genre. See [[The Director]]. |
| The director keeps the music going | world | When music the director picked ends, play the next best fit for the scene (not one heard lately) instead of the next track in its playlist; in a fight, the next fight track. Music you start yourself follows its playlist. |
| True crossfade | world | Start the next track while the current one fades out, so playlists blend without a gap. |
| Default fade (seconds) | world | Fade used when music or ambience without its own fade starts, stops or changes. Soundboard playlists never fade. 0 turns it off. |
| DJ transitions | world | The old track is muffled as it leaves while the new one opens up; when a fight starts or turns, it cuts into a fading echo. See [[The Deck]]. |
| Tension dial | world | The slider in the mini player that sets how tense the music is. See [[The Director]]. |
| Match the tempo | world | Among tracks that fit about equally, the director prefers one about as fast as the music playing. |
| Show why music plays | world | The Sounder window and the mini player say what started the music. See [[The Deck]]. |
| Show what's playing | world | Briefly show the track name to everyone when a new music track starts. |
| Show what's playing (this device) | client | Turn off to hide the track name card on this device only. |
| Listen to tracks | world | The GM's browser listens to each playlist file once to learn its tempo, key, length and mood. See [[Track Analyzer]]. |
| Even out track volume | world | Plays loud music, ambience and soundscape layers softer, by how loud they were heard. Nothing ever plays louder than you set it. |
| Skip silence at start and end | world | Music, ambience and soundscape layers start where the sound begins, end where it stops, and loop without dead air. |
| Keep music out of ambience | world | Ambience files with music in them are marked, and the director never picks them as ambience. |
| Start combat music at its peak | world | The director starts a slow-building combat track where it reaches full strength. Also switchable in the [[Track Analyzer]]. |

## Soundscapes and scenes

| Setting | Scope | What it does |
|---|---|---|
| Spot effects | world | Play each soundscape's random spot effects. |
| Place spot effects left and right | world | Play each spot effect from a random side, so the scene sounds wider. |
| Suggest spot effects for new soundscapes | world | When you save the live mix as a soundscape, add a few short effects from your library that fit it. |
| Soundscapes follow the scene | world | When a scene is activated, play the soundscape linked to it. |
| Silence scenes without a soundscape | world | When a scene with no linked soundscape is activated (and the director doesn't pick something), stop the current ambience. |
| Area soundscapes | world | Regions with the *Sounder: soundscape* behavior play while the party is inside. See [[Area Soundscapes]]. |
| Journal links | world | Turn `@Sounder[…]` in journal pages into play buttons. See [[Journal Links]]. |

## Combat

| Setting | Scope | What it does |
|---|---|---|
| Combat audio | world | When combat starts, switch to the combat soundscape (or, with the director on, the best combat music), and bring the previous audio back when it ends. |
| Combat music follows the fight | world | Lighter or heavier music by the encounter's threat, boss music for a much stronger foe, heroic music when the foes are nearly beaten. See [[Combat Music]]. |

## Syrinscape

| Setting | Scope | What it does |
|---|---|---|
| Syrinscape | world | Browse and play your Syrinscape Online moods and elements from Sounder. |
| Syrinscape auth token | client | From syrinscape.com/account/auth-token. Stored only in this browser, never sent to players. |
| Play Syrinscape inside Foundry | world | Load Syrinscape's official web player so everyone hears Syrinscape in Foundry. Turn off if your table uses the Syrinscape app. |
| Let the director pick Syrinscape sounds | world | The director may suggest Syrinscape music and ambience alongside your playlists. |
| Soundscape music over Syrinscape mood music | world | When a soundscape with music starts a mood, stop the mood's own music. |
| Syrinscape genres | world | Which parts of the Syrinscape library show up in Sounder. |

## Other sound modules

| Setting | Scope | What it does |
|---|---|---|
| Broken sound finder | world | Adds *Find broken sounds* to the Sounder window's menu. See [[Troubleshooting]]. |
| Playlists in compendiums | world | List the tracks in playlist compendiums of content modules without importing them. A music track's playlist is imported once, the first time it plays. See [[Other Sound Modules]]. |
| Tabletop RPG Music tags | world | Tabletop RPG Music tracks get the composer's own scene, type and mood tags, read from the Filter & Importer module's data. |
| Ivan Duch's tags | world | Tracks from Ivan Duch's music packs get the composer's own mood, place, activity and theme tags; his factions and music styles become search words. See [[Other Sound Modules]]. |
| Michael Ghelfi Studios (MGS Toolbox) | world | Your MGS effects join the library, played for everyone by MGS Toolbox; MGS tracks get the catalogue's keywords and moods as tags. |
| dScryb | world | With the dScryb module, the dScryb music, ambience and effects your account owns join the library. Sounder's music stops dScryb's. A spot effect can also name a dScryb effect: `dscryb:Sword Clash`. |
| Music modules that are off | world | Installed music and sound modules you haven't enabled still join the library, listed from their folders. |
| Sound modules' folders | world | List the files of Soundbrett, PF2e Creature Sounds, SoundFx Library and Moulinette downloads, when installed. |
| Extra sound folders | world | More folders of sound files to list, separated by commas or semicolons. |

## Interface

| Setting | Scope | What it does |
|---|---|---|
| Sounder button in Playlists | world | Add a button that opens Sounder to the top of the Playlists sidebar. |
| Mini player | client | A small floating player for running sessions. See [[Mini Player]]. |
| Faster playlist sidebar | client | Foundry redraws the whole playlist sidebar on every play, stop and fade, which stutters with many playlists. When on, the redraw waits until the Playlists tab is opened. |

## Director

| Setting | Default | What it does |
|---|---|---|
| **Director builds soundscapes** | on | The director can build a soundscape per biome and reuse it; Autopilot plays it by itself. |
| **Creature sounds** | on | Built soundscapes get spot effects for the visible creatures on the scene. Edit the word links under *Creature sounds* (button above the settings). |
| **Even out creature sounds** | on | Creature sounds play about equally loud, whichever pack they come from. Syrinscape's keep their own level. |
| **Quiet once a suggestion plays** | on | After a suggestion is used, no new one shows until the scene changes, a fight starts or ends, or the music stops. |
| **Never suggest this** | on | A button beside the director's Play keeps sounds out of its picks, on one scene or everywhere. Turned off, the list is kept but not used. See [[The Director]]. |
| **Music fits the moment** | on | Outside combat, quiet scenes avoid loud, busy music. |
| **Creature sounds in the mini player** (per user) | on | The mini player lists creature sounds to listen to and play by hand. |
| **Only creatures in the fight** (per user) | on | During a fight, that list shows only the creatures in initiative, not everyone on the scene. |
| **Playlist ambience in the mini player** (per user) | on | Ambience from a scene's own playlist (or any looping or ambience-tagged track) shows in the mini player's Ambience block, with its volume. |
| **Pause buttons on layers** (per user) | on | Each ambience layer in the mini player and the mixer gets a pause button. Paused Syrinscape sounds start over when played again. |
| **Show a Syrinscape mood's sounds** (per user) | on | Under a playing mood, list its sounds, each with its own volume; the ones playing now are lit. |
| **Library in columns** (per user) | on | A wide Sounder window shows the library in two or more columns. |
| **Loop button** (per user) | on | A loop button beside skip in the music card and the mini player: the playing track starts over instead of moving on (Foundry's repeat). |
| **Another suggestion button** (per user) | on | A shuffle button beside the director's Play steps to its next suggestion for the scene. |
| **Preview suggestions** (per user) | on | A headphones button beside the director's Play: hear its music and ambience together, only on your computer, before playing them. |
| **Sample rings on a mood's sounds** (per user) | on | A ring beside each of a mood's sounds runs round from one sample to the next. Needs Syrinscape playing inside Foundry. |
