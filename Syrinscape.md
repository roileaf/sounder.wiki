# Syrinscape

Sounder talks to **Syrinscape Online** directly. No other module is needed.

## Set it up

1. Get your auth token from [syrinscape.com/account/auth-token](https://syrinscape.com/account/auth-token/).
2. Paste it into Sounder's *Syrinscape auth token* setting. It's stored only in that browser and never shared with players.

## What you get

- Your Syrinscape **moods and elements appear in the library** next to your playlists: music as music, loops as ambience, one-shots as effects, and moods under their own filter. *Syrinscape genres* picks which parts of the Syrinscape library show up.
- The **director can pick them** too (turn that off with *Let the director pick Syrinscape sounds*). When a Syrinscape sound and one of your own playlists fit equally, yours comes first, and voice elements (chants, a character's quoted lines) aren't suggested as background layers outside temple scenes.
- A **Syrinscape strip** on the [[deck|The Deck]] shows what's playing, with a volume slider and stop buttons. Its mixer has every Syrinscape volume slider.
- **Previews** play one of an element's samples in your browser only; nothing reaches the table.
- Soundscapes can hold a Syrinscape mood and elements, and spot effects can fire Syrinscape one-shots.
- Syrinscape music always goes in the **music** slot, never among the ambience layers.
- Its effects keep their own loudness, because Sounder can't measure them. If they sound louder or softer than your own creature sounds, adjust the one-shots slider in the Syrinscape panel; it affects all Syrinscape one-shots.

## Hearing it in Foundry

Keep *Play Syrinscape inside Foundry* on to hear it in Foundry. It loads Syrinscape's official web player from syrinscape.com, and everyone joins the GM's Syrinscape session. If your table uses the Syrinscape app instead, turn it off. When another Syrinscape module is active, Sounder leaves playback to it.

## Mood volume and its sounds

Syrinscape has no volume for a mood, only for each of its sounds. Sounder's **mood slider** turns every sound of the mood up or down from its own level, so a quiet bird stays quieter than the rain at any position.

The **count and arrow** beside the mood's name fold out the sounds it plays, in the mini player and the mixer (closed at first, remembered per browser). The list keeps every sound the mood has played since it started, its one-shots too; the ones playing now are lit, checked every 5 seconds while the list is open. Each sound has its own slider, and the mood slider scales from where you set it. **At 0 a sound stops**; raising it plays it again. Each sound also has its own **pause and play** button (shown with *Pause buttons on layers*): pause stops it and keeps its level, play brings it back at that level.

Each browser remembers the sounds of its last 10 moods, so a sound you stopped is still listed after a reload and can be brought back. Starting the mood again plays all its sounds. Turn the list off with *Show a Syrinscape mood's sounds*.

## Sample rings

A ring before each of the mood's sounds runs round from one sample to the next, like the outline in Syrinscape's own player. It needs Syrinscape playing inside Foundry, by Sounder's player or by another module's (such as Syrinscape Control); the Syrinscape app doesn't tell Foundry when samples play. Turn the rings off with *Sample rings on a mood's sounds*.

## Pausing

Syrinscape can only stop and play, so pausing a mood or a loop stops it but keeps it listed. Playing it again starts it over; a mood gets its slider level back once its sounds are running.

## Mood music

Syrinscape moods often bring their own music. When a soundscape that has its own music starts a mood, Sounder stops the mood's music elements so only one music plays (*Soundscape music over Syrinscape mood music*).

## The catalog

The library is fetched once a week; Syrinscape asks integrations not to fetch it more often. The refresh button on the strip reloads it.

Syrinscape audio can't be [[analyzed|Track Analyzer]]: Syrinscape doesn't let other websites read it.
