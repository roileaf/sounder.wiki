# Macro API

Everything Sounder does can be driven from a macro.

```js
const sounder = game.modules.get("sounder").api;
```

## Windows

```js
sounder.toggle();      // open or close the Sounder window
sounder.open();        // open it
sounder.mini();        // open or close the mini player
sounder.analyzer();    // open or close the track analyzer
sounder.findBrokenSounds(); // look for missing sound files
```

## Soundscapes

```js
sounder.activate("Dark Forest");           // play a soundscape, by name or id
sounder.stop();                            // stop the soundscape
sounder.stopEverything();                  // fade out everything, Syrinscape included
sounder.edit("Dark Forest");               // open it in the editor
sounder.fireSpotEffect("Dark Forest", "Wolf howl"); // fire one of its spot effects now
sounder.list();                            // all soundscapes
sounder.active();                          // what's playing now
```

## Music, library and director

```js
sounder.playMusic(uuid);     // play a playlist track as the music
sounder.addLayer(uuid);      // add (or remove) an ambience layer
sounder.library();           // the indexed library: name, kind, tags, key, length…
sounder.suggest();           // what the director suggests for the scene
sounder.playSuggestion();    // play it
sounder.tension(4);          // turn the tension dial: 0 (by scene) to 5 (dread)
```

## Track analysis

```js
sounder.analyzeAudio();                  // listen to tracks not analyzed yet
sounder.analyzeAudio({ force: true });   // listen to every track again
sounder.analysisStatus();                // { running, done, total }
```

## Syrinscape

```js
sounder.syrinscape.live();          // what Syrinscape is playing
sounder.syrinscape.stopAll();       // stop all Syrinscape sounds
sounder.syrinscape.toggleMood(uuid);
sounder.syrinscape.reload();        // fetch the Syrinscape library again
```

```js
const sounder = game.modules.get("sounder").api;
await sounder.buildSceneSoundscape();          // build (or reuse) the director's soundscape for this place and play it
await sounder.buildSceneSoundscape({ play: false }); // just build or update it
sounder.creatureSounds();                      // open the creature sounds window
```
