*Idea · [Русский](%D0%9A%D0%BB%D0%B8%D0%BF-%D0%B8%D0%B7-%D0%BF%D0%B5%D1%81%D0%BD%D0%B8-%28%D0%98%D0%B4%D0%B5%D1%8F%29) · [Contents](Home)*

The «Clip: all settings» link under the «What are we shooting?» box (or «Step by step» with a song — with the default choices): a clip step by step, your choice at each (in one click — the «Make the video» section). Scenes are cut not by 5 s but by the song's bars, and the Writer writes along its parts.

![A music video's storyboard: the song's parts, the scenes cut to its bars](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/04-music-video.png)
*A music video's storyboard: the song's parts, the scenes cut to its bars*

#### Song

An uploaded song is analyzed right away (about a second): tempo, bars, parts — quiet (intro, verse, break) and loud (drop, chorus). On the waveform the loud parts are highlighted, the chorus with a pink line on top, the sung lines with marks below. A click on the waveform starts the clip from the nearest bar. «Listen» next to the name plays the stretch the clip takes — a white mark runs along the waveform; while it plays, a click inside the frame seeks there, and outside it moves the clip start to that bar; «Stop» stops it. A song is stored once, however many clips you make from it.

#### Lyrics

Recognized from the song itself: the voice is separated (Demucs), the words are transcribed with each word's timing (Whisper large-v3) — a GPU job, about 40 s; it runs by itself before the Writer, or in advance with the «Recognize lyrics» button. You can fix the recognized words in the field and press «Save my text»: it is laid onto the timing of the recognized words, even with different line breaks. The chorus is found by repeated lines.

#### Scenes by bars

Each part of the song is a cut. Within a part, scenes run for whole bars: about 3 s in a loud part, twice that in a quiet one; no shorter than 1.5 s and no longer than 8 s (and no longer than the model shoots: 5 s for WAN). A scene is shot a little longer — up to the model's frame-grid step — and in the montage is cut exactly to its bar. In clips made since 30.10.2026 a scene from a first frame is also shot 8 frames before its bar (to the track — from that same place of the song), and those frames are cut: the first frames of such a scene are an almost still picture, and every cut showed «a photo, then it moves».

#### Scene types

**Singing** — the hero sings, face close-up; only where the voice is heard, and the line is the words sung in those seconds (delivery «sings»). **Performance** — movement to the music. **Insert** — a detail without a face: hands, light, smoke, fabric. In singing and performance the hands stay empty and below the shoulders: no waving, no arms above the head, nothing in the hands, no spinning — the video models smear the hands and what they hold. The movement is a sway, a turn of the head, the shoulders, the hair in the wind, a step toward the camera; a scene with such hands goes back to the writer to fix.

#### Clip idea

Optional. The Writer first writes a treatment — the format, the palette, a motif that grows toward the chorus, and what happens in each part — then the scenes. Key words of a line are taken literally.

#### Clip length

Buttons under the waveform: «30 s», «45 s», «1 min», «1.5 min», «Whole song». Next to them — the stretch of the song and roughly how many scenes it will make (about one per 4 s). If it doesn't fit before the end of the song, the start moves back.

#### Who's in the shot

As on the Idea screen: one hero, several or no people.

#### A singer that is not a person

If the singer is an animal, a robot or a creature, the clip is shot differently: the singing scene's first frame is its own first beat, the text has no «singing voice» and no «lips closed», and there is no lips check. People from the lyrics are not added to the frame, and the Writer picks pronouns by the kind (an animal is «he»). Plans written in 0.3.0 work this way; older plans stay as they were.

#### What the writer writes

**The hero's look**: «Writer» invents it, «I'll describe it» is your text (and the hero's gender) that the Writer only translates for the model, «From a photo» — the Writer describes the look from the singer's photo, and the singing scenes start from that face. **The clip's story**: «Writer» invents a story over the song's parts, «My idea as it is» takes your idea with nothing invented (then the idea is needed). **Scene texts**: «All» — the Writer writes the whole clip at once; «Only the empty ones» and «None: a skeleton» — the Writer isn't started, the clip's skeleton opens. Everything written can be edited in each scene later.

#### The clip's skeleton

On the storyboard, «Show» → «Skeleton» (a clip with no written scenes opens in it by itself): every scene along the song — its time, part, the words sung in it, its type and who wrote it («you», «writer», «empty»). Your own text makes a scene yours and pins it: the Writer won't rewrite it, only turns your words into the prompt. A type picked here stays yours too. «Write the rest» — the Writer writes the empty scenes leaning on yours, the first time also the story, the hero and the style.

#### Frame

16:9, 9:16 or 1:1 — as on the Idea screen.

#### Write the clip

Creates the clip and starts the Writer (or, with «Only the empty ones» and «None», opens the skeleton right away); the estimate goes by the Writer's speed on this computer, plus 40 s if the lyrics aren't recognized yet. The storyboard opens right away.

#### Model

LTX 2.3 hears its piece of the track and syncs the lips to the voice — that's why it shoots clips by default. If you choose another (H3 — faces from a photo, LTX 2.5 — faster, WAN — no sound), the singing scenes are still shot by LTX 2.3 (the scene's «Model»); the form says so below. The video's sound is the song itself; the scenes' own sound is off.
