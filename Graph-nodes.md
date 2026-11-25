*Graph · [Русский](%D0%A3%D0%B7%D0%BB%D1%8B-%D0%B3%D1%80%D0%B0%D1%84%D0%B0) · [Contents](Home)*

Each node does one thing. The header’s color is who does the work, a port’s color is what goes through it; only ports of the same type can be linked («scene» and «video» share one color, blue, but can’t be linked).

![Picture → scene: Krea 2 draws the frame, the scene brings it to life](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/graph-picture-start.png)
*Picture → scene: Krea 2 draws the frame, the scene brings it to life*

![A clip to your own track: scenes, a join, the track and music before the output](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/graph-music-video.png)
*A clip to your own track: scenes, a join, the track and music before the output*

model shoots · Writer (LLM) · join, ffmpeg and RTX · Krea 2 draws · clip rebuild · Krea 2 and LTX 2.3 fix faces · your data

text · look · picture · scene, video · sound · LoRA · song

### Writer

#### Idea

*Outputs*

- `text` — a couple of sentences in your language, into the Writer’s «idea» input

What the video is about, in your language. «What to make from the idea» is below the text:

- **Video prompt** — an English prompt for the scene model; the links to scenes move onto it.
- **Picture prompt** — one still frame for Krea 2 / FLUX.2; the links to pictures move onto it.
- **Script** — a draft of 3–8 scenes into a «Note» beside it.
- **Ask the writer** — a free talk about the idea into a «Note».

No mode picked — the links decide: pictures → a picture prompt, scenes → a video prompt, both → two prompts. Everything runs only by its button.

#### Hero

*Outputs*

- `look` — the hero’s description, into the Writer’s «heroes» input
- `picture` — the hero’s photo, into a Scene’s «faces» input (Ref2VA)

Photo, «Who is it» (person, animal, robot, creature), gender and age for a person only, look and outfit in English. «Describe from photo» fills them in by button. You can describe the hero in your language and press «Translate to English»: the Writer splits the description into look and outfit.

#### Writer

*Inputs*

- `idea` — what the video is about, from an «Idea» node
- `heroes` — who is in the frame, from «Hero» nodes, several if you like

Writes a storyboard from the idea and the heroes («Write»). «Expand into scenes» places prompts and scenes, a join and an output to the right; after «Rewrite», the same nodes get new texts and keep their seeds.

#### Song

*Outputs*

- `song` — bars, parts, words and the piece, into the Clip writer’s «song» input
- `track` — the song itself, into a Montage’s «track» (on the bars) or a Scene’s «voice»: LTX 2.3 shoots to it

A song for a clip: upload the file and its bars and parts are found at once. «Recognise the words» (Demucs + Whisper, ~40 s on the GPU) gives singing scenes; without it the clip writer recognises the words itself before «Write». The piece: the whole song, «the best minute» (about a minute with the first chorus, as the «Song → clip» button takes it) or your own — from which second and how long; the piece snaps to the bars.

#### Clip writer

*Inputs*

- `song` — from a «Song» node
- `idea` — a line of idea or mood, optional
- `heroes` — one «Hero»: a photo or a look, optional

The «Song → clip» button’s writer, in the graph: «Write» cuts the song’s piece into scenes on the bars (loud parts shorter), marks the singing ones and the inserts without a face, writes the treatment and every scene; the singers get a push-in or an orbit; the delivery and the look come from «Project style». «Expand into scenes» puts «Prompt → Scene» chains as long as their bars on the right (a part of the song is a row), frames with the hero (FLUX.2 Klein from the hero’s photo, without one from a Krea 2 portrait), **places** as the button has them: the writer groups the scenes into a few places, each gets its own Krea 2 «Picture» (the empty set), and a scene’s frame is drawn in its place (the face the first reference, the place the second); inserts without a face start from a frame of the place itself; scenes from a picture are shot with a **pre-roll** — 8 frames before their bar, the montage cuts the still start; the model that sings to the track for the singing scenes, a «Join on the bars» with the song, the hero’s face on its «face» input and «Check the faces» on, and an «Output». A script written before 3 November 2026 expands as before — without places, pre-rolls or the face check (press «Rewrite» to get them). Again — it updates only its own nodes: your nodes and links stay untouched, and it asks about its own ones you edited — replace them or keep them. From then on it is an ordinary graph: your own intro, two endings, a short and a long version, a style LoRA, one scene by another model.

#### Series

*Outputs*

- `text` — the bible, into the Screenplay’s «series» input

The series bible the «Screenplay» reads: title, look, world, characters and «Previously». Details: [«Series and episodes»](Series-and-episodes).

#### Screenplay

*Inputs*

- `idea` — what the episode is about, from an «Idea» node
- `heroes` — who is in the shot, from «Hero» nodes
- `series` — the bible, from a «Series» node

The episode’s text: a row per line or action. «Expand into shots» puts a Prompt and a Scene on the right for every row. Details: [«Series and episodes»](Series-and-episodes).

### Scenes

#### Prompt

*Outputs*

- `text` — an English prompt, into the «prompt» input of a Scene, a Picture or «Video → video»

What is in the frame and what the heroes say, for the graph’s model (H3, LTX or WAN), as text or by fields, as in the Lab. The line «Continue seamlessly from &lt;Picture 1&gt;.» is added by itself if the scene starts from a frame. «Lines»: what the heroes say, in the video’s language; they go into the timeline and the sound.

#### Photo

*Outputs*

- `picture` — into a Scene’s «start»: the first frame (cropped to the frame); into «faces»: a face for Ref2VA

Your picture from disk.

#### Picture

*Inputs*

- `text` — what to draw, from a «Prompt» or an «Idea»
- `refs` — FLUX.2 Klein only: a photo, a hero or another picture (up to three); Krea 2 has no such input

*Outputs*

- `picture` — the drawn frame, into a Scene’s «start»

Draws a frame for a Scene’s «start». The model is set in the «Who draws» field.

- **Krea 2**From the prompt alone, at the video’s final frame size (a draft scene takes it scaled down). About 3.5 s (the first picture after video about 10 s). A Krea LoRA with a strength can be added.

- **FLUX.2 Klein**From the prompt, from the pictures on the «refs» input, or from both, about 4 s:

  - without references — a picture from the text;
  - with references — the same face, hair and clothes in a new place and angle;
  - an edit of the picture itself: «replace the background with a beach, the rest the same» — the translator keeps the reference’s frame;
  - with no prompt — a new photo of the person in the first reference.

  In the prompt the references are «the first image», «the second image». Its own LoRA comes from the folder in «Settings» → FLUX.2 Klein.

A prompt that feeds both a Scene and a Picture is translated twice: for the scene in the video model’s form, for the picture as a still for its model (the Prompt’s «For the picture» field).

#### Scene

*Inputs*

- `prompt` — what is in the frame and what is said, from a «Prompt» node
- `start` — the first frame: a «Photo», a «Picture» or the «Frame» of the previous scene
- `end` — the frame the scene arrives at, LTX only
- `faces` — the hero’s photo: Ref2VA keeps the face, H3 only
- `LoRA` — LoRA sets from a «LoRA» node; a LoRA from a sample also changes the model that shoots
- `scene` — the sample clip for IC-LoRA and Ref2VA LoRA: its length and frame are used
- `voice` — the voice sample for ID-LoRA, from a «Track» or a «Scene sound»
- `sound` — a ready sound H3 draws the scene under: the lips follow it and it is the clip’s sound; from a «Track» (recorded or uploaded) or a «Scene sound». A «Prompt» line has its own recording too: the «Own sound» button

*Outputs*

- `frame` — the last frame, into the «start» of the next scene
- `scene` — the shot clip, into a Join, a Montage, a Frame, a Scene sound or «Video → video»

Shot by the graph’s model: H3 3–15 s, LTX up to 10 s, WAN 5 s without sound; 5 s by default. Without a «start» it is shot from the prompt alone, with a «start» from the picture, with an «end» it arrives at the picture.

**From a sample.** A LoRA that reads a sample goes into the «LoRA» input (in the «LoRA» node, the «From a sample» group), and the scene is shot by that LoRA’s model:

- **IC-LoRA and H3’s Ref2VA LoRA**Remake the clip from the «scene» input: Alpha-Gen, 3DREAL, CrossView, upscale.
- **LTX 2.3’s ID-LoRA**Shoots a talking hero: the face from «start», the voice from a piece of a «Track» in the «voice» input (from which second and how long is in the scene panel, 5 s is best). The prompt is in [VISUAL] / [SPEECH] / [SOUNDS] or plain text with lines. WeSpeaker measures how close the voice is to the sample: «sounds like it» from 0.6, «doesn’t» below 0.4, «partly» in between; music in the sample lowers the score.

The shot clip is checked as in the storyboard: «In the clip: …» in the panel and a badge on the node. Takes, continuations and montage work as for any scene.

#### Video → video

*Inputs*

- `scene` — the clip to remake, from a Scene or another «Video → video»
- `prompt` — if the LoRA asks for a prompt, from a «Prompt» node
- `picture` — the character to swap in (Character-Swap), from a «Photo»
- `LoRA` — LoRA with strengths, from a «LoRA» node

*Outputs*

- `scene` — the remade clip, into a Join, a Montage, a Frame or the next «Video → video»

The clip again, through a LoRA that reads the clip itself. The LoRA is chosen in the node:

- **IC-LoRA for LTX 2.5**Alpha-Gen removes the background, Restore, Deblur…
- **IC-LoRA for LTX 2.3**3DREAL turns a 3D render photorealistic, CrossView gives another camera position, upscalers make the clip bigger.
- **Ref2VA for H3**Character-Swap replaces the hero with the character from the picture.

**Transparent background.** Alpha-Gen gives a mask and a clip with a transparent background. In the node panel it downloads for editing (MOV ProRes 4444: DaVinci, Premiere) and for the web (WebM: browsers, OBS). A regular player doesn’t show transparency and plays the whole clip.

How to run a LoRA comes from its profile: whether it needs a prompt and what word the prompt starts with, one or two stages, how many frames at a time, how many times bigger the result is than the clip. Your own profile is a &lt;name&gt;.v2v.json file next to the LoRA. A clip longer than the LoRA takes at once goes in pieces. Such LoRA don’t go into scenes: there they give a flat picture.

#### Faces

*Inputs*

- `scene` — the shot clip, from a Scene or «Video → video»
- `prompt` — who is in the frame: the hero’s look in English, from a «Prompt» or typed in the panel

*Outputs*

- `scene` — the clip with its faces fixed, into a Join, a Montage or further on

Small, far faces in a shot scene made sharp and steady from frame to frame. About 2 min per 5 s scene, both models loading included. No faces in the clip: a copy of the clip and a note.

- **Which faces**By the face’s width in the frame: «far» (the default) are fixed fully up to 7 % of the frame’s width and fade out by 9 %; «very far» 4–6 %, «far and medium» 10–12 %, «all». A large face is left alone: the model draws it worse than it was shot.
- **Who is in the frame**The hero’s look, as the Writer has it. With it the models draw the hero, not someone alike: without a description and with a strong redraw the face became a stranger’s.

The face is tracked frame by frame (YuNet), a 512×512 square around it. Anchor frames every 16 frames are enhanced by Krea 2 (img2img, denoise 0.3), the whole crop goes through LTX 2.3 with little noise (σ 0.72, 2 steps, the anchors as guides) and is blended back under a soft oval with the colour shifted towards the original.

#### Frame

*Inputs*

- `scene` — the clip, from a Scene or «Video → video»

*Outputs*

- `picture` — a frame of the clip, into another Scene’s «start»

A frame from a scene: the last one or at any moment within its length. A continuation doesn’t have to start from the end.

#### Scene sound

*Inputs*

- `scene` — the shot scene whose sound to take

*Outputs*

- `track` — the scene’s voice, into the «voice» of the next Scene (ID-LoRA) or the «track» of Music

The sound of a shot scene, by default only the voice (Demucs separates it from music and noise, ~1 min on the GPU). So the hero speaks in the same voice throughout the video.

#### LoRA

*Outputs*

- `LoRA` — a set with strengths, into the «LoRA» input of a Scene or «Video → video»

A set of LoRA with strengths. The LoRA belong to the graph’s model (H3, LTX or WAN), from its folder. A scene can have several sets, different scenes different ones.

### Video

#### Join

*Inputs*

- `scenes` — clips in order, from Scenes and «Video → video», as many as you like

*Outputs*

- `video` — the joined video, into Music or an Output

Scenes in order (the order is in the panel on the right). A continuation from its own last frame is joined without repeating the frame. Sound is cut in whole frames together with the picture and isn’t shifted, as in the montage; at a cut, 0.03 s of smoothing prevents clicks. «Make a montage» turns it into the same node with a montage editor.

#### Montage

*Inputs*

- `scenes` — clips for the montage, from Scenes and «Video → video», as many as you like
- `track` — optional: a «Song» (on the bars) or a «Track», the sound under the montage
- `face` — optional: the hero’s photo or portrait, for «Check the faces»

*Outputs*

- `video` — the edited video, into Music or an Output

A join with an editor, the same one the storyboard has: trimming, splitting (S), copies, speed, transitions, scene takes, sounds from files, undo. «Open montage» in the node panel; the montage is stored in the node, each branch has its own. «Video → video» clips come each as a separate clip, without takes. The track comes from a «Music» node after it. **«On the song’s bars»** (the «Join on the bars» after «Expand into scenes»): the clip’s scenes are cut on their own bars, yours in whole beats, a Song on the «track» input: it goes under the video from the bar of the clip’s first scene (later after your intro), the scenes’ sound off, a flash on the way into a loud part, as the «Song → clip» button does. In the montage editor the song shows on the «Music» lane — from the bar and the second of the video it will come in at; it is changed in the «Song» node. **«Check the faces»**: before the join the scenes with the hero in a close-up or medium shot are checked against the face on the «face» input, as the button does: below 0.3 — another take with a new seed, up to 2 rounds, the likest take goes into the montage, the others stay the scene’s takes (seen in its panel).

#### Track

*Outputs*

- `track` — an audio file, into Music’s «track» or a Scene’s «voice» (a voice sample, 5–10 s of clean speech is best)

Your audio file: mp3, wav, m4a, flac or ogg, or «Record voice» from the microphone.

#### Music

*Inputs*

- `video` — from a Join or a Montage
- `track` — from a «Track» or a «Scene sound»

*Outputs*

- `video` — the video with music, into an Output

The track over the video: track and scene sound volume, from which second of the track, fade-in and fade-out.

#### Output

*Inputs*

- `video` — from a Join, a Montage or Music

The finished file: as shot, 1080p or 4K via RTX, HDR10, 48 frames per second. There can be several outputs, each its own version.

### On the canvas

#### Note

Text on the canvas; it does nothing.

#### Group

A titled frame behind nodes. Drag it by its header and the nodes inside move with it.
