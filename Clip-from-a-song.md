*Idea · [Русский](%D0%9A%D0%BB%D0%B8%D0%BF-%D0%B8%D0%B7-%D0%BF%D0%B5%D1%81%D0%BD%D0%B8-%28%D0%98%D0%B4%D0%B5%D1%8F%29) · [Contents](Home)*

The second switch on the main screen is «Clip». Scenes are cut not by 5 s but by the song's bars, and the Writer writes along its parts.

![A music video's storyboard: the song's parts, the scenes cut to its bars](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/04-music-video.png)
*A music video's storyboard: the song's parts, the scenes cut to its bars*

#### Song

An uploaded song is analyzed right away (about a second): tempo, bars, parts — quiet (intro, verse, break) and loud (drop, chorus). On the waveform the loud parts are highlighted, the chorus with a pink line on top, the sung lines with marks below. A click on the waveform starts the clip from the nearest bar. A song is stored once, however many clips you make from it.

#### Lyrics

Recognized from the song itself: the voice is separated (Demucs), the words are transcribed with each word's timing (Whisper large-v3) — a GPU job, about 40 s; it runs by itself before the Writer, or in advance with the «Recognize lyrics» button. You can fix the recognized words in the field and press «Save my text»: it is laid onto the timing of the recognized words, even with different line breaks. The chorus is found by repeated lines.

#### Scenes by bars

Each part of the song is a cut. Within a part, scenes run for whole bars: about 3 s in a loud part, twice that in a quiet one; no shorter than 1.5 s and no longer than 8 s (and no longer than the model shoots: 5 s for WAN). A scene is shot a little longer — up to the model's frame-grid step — and in the montage is cut exactly to its bar.

#### Scene types

**Singing** — the hero sings, face close-up; only where the voice is heard, and the line is the words sung in those seconds (delivery «sings»). **Performance** — movement to the music. **Insert** — a detail without a face: hands, light, smoke, fabric.

#### Clip idea

Optional. The Writer first writes a treatment — the format, the palette, a motif that grows toward the chorus, and what happens in each part — then the scenes. Key words of a line are taken literally.

#### Clip length

Buttons under the waveform: «30 s», «45 s», «1 min», «1.5 min», «Whole song». Next to them — the stretch of the song and roughly how many scenes it will make (about one per 4 s). If it doesn't fit before the end of the song, the start moves back.

#### Who's in the shot

As on the Idea screen: one hero, several or no people.

#### Singer's photo

Optional: from the photo the Writer describes the hero's look, the same in every scene. Without a photo, once the script is ready, Krea 2 draws the singer from the Writer's description, and the singing scenes start from that face — LTX without a picture doesn't keep a face from scene to scene. With «No people» there is no such field.

#### Frame

16:9, 9:16 or 1:1 — as on the Idea screen.

#### Write the clip

Creates the clip and starts the Writer; the estimate next to the button is 10 s plus 4 s per scene, plus 40 s if the lyrics aren't recognized yet. The storyboard opens right away.

#### Model

LTX 2.3 hears its piece of the track and syncs the lips to the voice — that's why it shoots clips by default. If you choose another (H3 — faces from a photo, LTX 2.5 — faster, WAN — no sound), the singing scenes are still shot by LTX 2.3 (the scene's «Model»); the form says so below. The video's sound is the song itself; the scenes' own sound is off.
