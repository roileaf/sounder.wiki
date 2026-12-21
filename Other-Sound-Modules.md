# Other Sound Modules

Sounder works with the sound modules people already use. You don't need any of them. Each one has its own switch in the [[Settings]], all on by default, and a change takes effect after a reload.

## Playlist compendiums

Many content modules ship their music as playlist compendiums. Michael Ghelfi Studios' packs and Baileywiki do, and so do most music packs. Sounder reads those compendiums and lists their tracks next to your own playlists. Nothing is imported just to list them.

- Ambience layers and spot effects play straight from the pack.
- A music track has to stream from a world playlist. The first time one plays, Sounder imports its playlist into a **Sounder · imported sounds** folder, then keeps using that copy.
- A file you already have in a world playlist is listed only once.

Setting: *Playlists in compendiums*.

### Modules you haven't enabled

A music or sound module you installed but didn't enable in this world still joins the library. Foundry hides a disabled module's compendiums, so Sounder lists the audio files in its folder instead:

- Files are music, unless their folder says ambience ("ambiences") or effects ("sounds", "sfx").
- Names come from the file names, made readable: `bw_nihon_combat_music_loop_01` shows as **Nihon Combat Music 01**.
- Animated map files (`.webm`) in these modules are skipped.
- There are no playlist names, so tracks are grouped by module and folder. Enable the module to get its own playlists.

The first reload after installing or enabling a module scans its folder once. Setting: *Music modules that are off*.

## Tabletop RPG Music

With the free **Tabletop RPG Music - Filter & Importer** module and any Tabletop RPG Music pack (the free module, Patreon, or Marketplace packs), every track of the pack gets the composer's own tags: its scene (tavern, dungeon, forest, ruins, boss…), its type (combat, suspense) and its mood (peaceful, dark, heroic, festive…). This works for tracks in their compendium playlists and for tracks you imported into your own playlists. The director then finds the right track by what it's made for, not just by its name.

The composer's setting tags (fantasy, science fiction, cyberpunk, modern) tell the director which games a track fits, for *Keep to the game's genre*; a track made for several fits each of them. Timbre tags (orchestral, electronic) aren't used. The tags work even with the pack and the importer installed but not enabled; enable the pack to use its compendium playlists.

Setting: *Tabletop RPG Music tags*.

## Ivan Duch

Ivan Duch's music packs (such as the Exclusive Pack) ship the composer's own tags for every track. Sounder reads them, so his music is found by what it's made for:

- **Moods** (peaceful, tense, mysterious, heroic…), **places** (village, castle, cemetery…), **what's happening** (combat, stealth, celebration, ritual…) and **themes** (gothic, feywild, hells…) become Sounder tags the director matches.
- A track listed for many places or activities at once fits anywhere, so those aren't made tags (or it would turn up in every scene); they're still search words.
- **Factions** (vampires, orcs, fae…) and **music styles** (orchestral, piano, tribal…) become search words in the library.
- His **sci-fi** tracks (sci-fi theme or outer space) count as sci-fi for *Keep to the game's genre*.

Works for tracks in his compendium playlists and for ones you imported, whether the pack is enabled or not. Setting: *Ivan Duch's tags*.

## MGS Toolbox (Michael Ghelfi Studios)

With MGS Toolbox installed and connected to your Michael Ghelfi Studios account:

- **MGS effects** you own join the library as effects. They can be soundboard pads, spot effects in a soundscape and creature sounds. MGS Toolbox streams each one to the whole table.
- **MGS tracks** that you downloaded, or that play from the MGS soundboard, get the catalogue's keywords and moods as tags, so the director picks them better.

MGS effects have no listening first on your own computer. The headphones button tells you so instead.

Setting: *Michael Ghelfi Studios (MGS Toolbox)*.

## Sound folders

Some modules keep their sounds in folders rather than playlists. Sounder lists the files from these modules when they're installed:

| Module | Folder |
|---|---|
| Soundbrett | its *Sound directory* setting, with Soundbrett's own names and tags |
| PF2e Creature Sounds | `modules/pf2e-creature-sounds/sounds` (about 2,800 creature takes) |
| SoundFx Library | `modules/soundfxlibrary` |
| Moulinette | `moulinette/sounds` |

Add your own folders under *Extra sound folders*, separated by commas or semicolons. Subfolders are included.

- Short files become effects, and files in a *Loops* folder become ambience.
- Numbered takes are named for their creature and what it does: "Rat Attack", "Owlbear Death", "Kobold Hurt". That lets them match the [[creatures on your scene|The Director]].
- A music file gets an entry in a **Sounder · music from other sources** playlist the first time it plays as music.
- Each browser remembers its last scan, and Sounder scans again when a folder or module version changes.
- Sounder doesn't listen to these folders' effects, which keeps the [[Track Analyzer]] quick. It does listen to their loops and music.

Settings: *Sound modules' folders*, *Extra sound folders*.

## dScryb

With the dScryb module, the dScryb music, ambience and sound effects your account owns join Sounder's library. They're tagged from dScryb's own names and tags, so:

- the director can suggest and play them for a scene;
- soundscapes can use them as music, layers and spot effects, and so can the soundboard;
- dScryb effects count as creature sounds ("Wolf Howl" for a wolf on the scene).

They stream from dScryb's server to every player, the same way dScryb plays them. Sounder doesn't listen to them in the [[Track Analyzer]], since there are thousands. dScryb's own names, tags and lengths describe them instead.

- A dScryb music track plays as music the first time it's picked: Sounder gives it an entry in a **Sounder · music from other sources** playlist.
- When Sounder starts music, it stops the music dScryb is playing, so you never hear two tracks at once. dScryb's ambience and Essentials keep playing.
- Both modules can switch the music when combat starts. If both are on, Sounder reminds you at load to turn one off: dScryb's *Combat music* setting, or Sounder's *Combat audio*.
- A spot effect can also name a dScryb effect, one per line among its sources, and dScryb plays it for everyone:

  ```
  dscryb:Sword Clash
  dscryb:dragon
  ```

  Names ignore capitals, and part of a name plays an effect whose name contains it.

Setting: *dScryb*.

## Moulinette Soundboards

Moulinette's pads play through world playlists, so Sounder already sees them. Nothing to set up.

## Monk's Sound Enhancements

Monk's Sound Enhancements lets you give an actor its own sound. When you select that actor's token, its sound leads the **Creatures here** row of the [[Mini Player]].
