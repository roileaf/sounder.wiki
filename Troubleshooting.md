# Troubleshooting

**Installing fails with "No module manifest found at …/releases/latest/download/module.json".**
That was the old manifest link, which stopped working because Sounder's releases are prereleases. Install with `https://raw.githubusercontent.com/roileaf/sounder/main/latest/module.json`. If you installed Sounder 0.1.13 or earlier, reinstall once with this link so Foundry keeps finding updates.

**The director suggests something odd for my scene.**
Look at the chips under the scene name: that's what it understood. Rename the scene or its folder to say what it is ("Cave – lower level"), or fix the tags of the tracks it picks by hand (the tag button on a library row).

**The director keeps suggesting a track I don't want.**
Press the 🚫 button beside the suggestion and choose this scene or everywhere. See [[The Director]].

**A soundscape or playlist has gone partly silent.**
Open the Sounder window's menu and choose *Find broken sounds*. It looks for every file your playlists and soundscapes use and lists the ones that are gone, with a button that opens each playlist or soundscape using them, so you can pick the file again. It changes nothing by itself. Files on other websites can't always be checked; it tells you how many.

**A track has the wrong mood.**
Open the [[Track Analyzer]] and check what was heard. Tags from the name always win over what was heard, so the quickest fix is the track's tags: your choice replaces the automatic tags everywhere.

**The analyzer says "Can't read" for a file.**
The browser couldn't decode it (an unusual format, or a broken file). It still plays as before; it just gets no tempo, key or length.

**Tempo shows "—".**
No clear beat was found: ambient pads, free-time scores and drones have none. That's expected.

**"Sounder: soundscape" isn't in the region behavior list.**
Return to setup and launch the world again. Foundry only learns about new region behaviors when the world starts.

**Syrinscape doesn't play inside Foundry.**
Check the auth token (it's per browser), and that *Play Syrinscape inside Foundry* is on. If another Syrinscape module is active, Sounder leaves playback to it.

**Players don't hear anything.**
Sounder plays through Foundry's playlists: check the players' *Music* and *Ambient* volume sliders in their Playlists sidebar.

**The playlist sidebar stutters.**
Turn on *Faster playlist sidebar*: Foundry then redraws the sidebar only when you open it.

Still stuck? [Open an issue](https://github.com/roileaf/sounder/issues).
