*Scenarios · [Русский](%D0%9C%D0%BE%D0%BD%D1%82%D0%B0%D0%B6-%D0%B8-%D0%B2%D1%8B%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0-%D0%B2-DaVinci-Resolve) · [Contents](Home)*

Shot scenes on a timeline: trimming, transitions, your own track and color, then a finished video or a timeline for DaVinci Resolve. Nothing is reshot.

![Montage: the player, the timeline with transitions and sound, the film's color](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/05-montage.png)
*Montage: the player, the timeline with transitions and sound, the film's color*

10 minutes · no video model: scenes come from the cache · you need a shot video; for the export, DaVinci Resolve

### 1. Open the montage

«Montage» is the fourth step in the header on «Storyboard», or the «Montage» button on the «Video» screen. At the top, the project bar with «Build video»; below it, the player above the timeline, and a panel on the side. Space plays, <kbd>←</kbd> <kbd>→</kbd> step a frame.

### 2. Trim and split clips

Drag a clip's left or right edge to trim its start or end; the scenes after it shift by themselves. For precision, «Start» and «End» in the clip panel, the ‹ › arrows step a frame. <kbd>S</kbd> («Split») splits the clip at the playhead, <kbd>Ctrl</kbd> <kbd>D</kbd> («Copy») places a copy right after it. «Speed» is 0.5–2×, picture and sound together. If there are other takes, «Take» shows thumbnails.

*A clip is no shorter than 0.5 s. «Reset» restores the whole scene.*

### 3. Move chains and check the seams

Drag a clip and its continuations travel with it as a whole chain; a blue line shows where. Above every seam is an icon: a link means seamless, a yellow triangle means the picture jumps. Click a jumping seam for «Restore the seam» or «Hide with a dissolve».

### 4. Set transitions

Clicking a seam's icon opens its panel, section «Transition»: «Cut», «Flash» (a white flash for 4 frames, doesn't change the length), «Dissolve» or «Through black»; the last two have «Length» 0.2–2 s. «Play the seam» plays from a second and a half before it.

*A dissolve shortens the video by its length: the scenes overlap.*

### 5. Add sound

A clip has the «Scene sound» slider (0–200 %). On the «Music» track, «Own track»; clicking the track opens its settings and «Ducks under scenes»: the track gets quieter under lines. With a track, «Magnet» (<kbd>M</kbd>, trimming snaps to beats) and «Cuts on beats» appear above the timeline. On the «Sounds» track, «+ Sound»: the file is placed at the playhead.

### 6. Set the color

Clear the selection (<kbd>Esc</kbd>) and the panel shows «Video color»: «Film», «Warm», «Cool», «Teal and orange», «Black and white» or «Load LUT (.cube)». «Match scenes' color» pulls each clip toward the video's average, so scenes from different models stop jumping in color.

*Color and «Ducks under scenes» are visible only in the built video.*

### 7. Build the video

«Build video» in the project bar: joins by the montage, the track, 1080p / 4K / HDR / 48 fps. If some scenes aren't shot yet, the button is «Shoot and build». <kbd>Ctrl</kbd> <kbd>Z</kbd> undoes any edit, even «As in the storyboard».

### 8. Export to DaVinci Resolve

In the panel (nothing selected), «For DaVinci Resolve…». Choose a folder: «&lt;name&gt; · Resolve» appears in it, with an FCPXML timeline and the files it plays. In Resolve: File → Import → Timeline. Exporting again recreates this folder.

> 💡 **What arrives in Resolve.** Scenes with their own sound, trims, speed, dissolves and volume; the track and sounds on their own tracks, with fades. A flash becomes a «Flash» marker. An unshot scene becomes an empty gap of its length, «Scene N — not shot»: shoot it and export again. «Ducks under scenes» and the video color don't carry over — your own LUT is placed next to the timeline.

> 💡 A graph node's montage («Open montage») is the same editor, but it doesn't export to Resolve yet.

Next: [Montage — reference](Montage) · [Final](Final-%E2%80%94-1080p%2C-4K%2C-HDR%2C-48-fps) · [The «Video» screen](The-Video-screen)
