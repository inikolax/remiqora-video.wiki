*Idea · [Русский](%D0%93%D0%BB%D0%B0%D0%B2%D0%BD%D0%B0%D1%8F-%E2%80%94-%D0%A7%D1%82%D0%BE-%D1%81%D0%BD%D0%B8%D0%BC%D0%B0%D0%B5%D0%BC) · [Contents](Home)*

#### What are we shooting?

![The idea screen: the writer, the length, the frame and the videos made so far](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/01-idea.png)
*The idea screen: the writer, the length, the frame and the videos made so far*

One box at the top of the home screen. Write an idea or drop files on it. An empty box shows three ways in — **«Song → clip»**, **«Photo → hero»**, **«Video → first frame»**: each opens the file picker for that type; you can also just drag a file — the box says «Drop it». Accepted: a song (mp3, wav, m4a, flac, ogg — it goes into the song library, as in «Clip»), a photo (png, jpg, webp) or a video (mp4, mov, webm — its frame at one second becomes the photo). If a file does not fit, an error line appears under the box saying what is accepted and what stays (e.g. «The photo and the song stay») — «Got it» clears it. The studio works out what to make and says so in the line **«Understood as»**: a song — a clip; a song and a photo — a clip with this hero; a photo — the hero of a story (the text is its idea; without text the Writer invents a story about the person in the photo); only text — a story. **«Not right? Change ▾»** — a menu right under the line: choose another of the kinds that fit what was given: a clip without the photo's hero, a story without the photo, or the photo as the story's first frame.

> **✗ Worse:** A song plus half a page of plot in the box.
>
> **✓ Better:** A song plus one line of mood: «a night city in the rain, sad and beautiful» — the Writer invents the rest along the song's parts.

#### Under the box

One row of choices. The **«Delivery · Look»** button opens the window where they are picked (**Done** and **Cancel** are in the window's footer; described below). **Frame** — 16:9 or 9:16. **Length**: for a song — the whole song, the best minute (about a minute holding the first chorus), an own piece (the song's wave with a ▶ opens under the row: a click moves the piece to the nearest bar, its edges drag on the bars, the chips set the length; never shorter than 4 s) or 30 s; for a story — 15 s … 10 min. Next — the **«How we shoot»** route and the buttons.

#### Make the video

The autopilot to a finished video: one GPU job, it walks the **«How we shoot»** route: Words → Script → Hero → Places → Frames → Shooting → Montage (the [«Make the video»](Make-the-video) section). After the press the same row becomes the progress bar: the steps, percent, the time left, «Stop» and «Open and fix»; beside it you see what the Writer is thinking about right now. The project opens by itself as soon as it exists. If you write the script yourself, the button stays «Make the video»: the route ends at the script and the storyboard opens.

#### Step by step

Creates the project and opens the storyboard, where everything is edited before shooting: with a song — as «Write the clip» (the Writer writes scenes on the bars), with text — as «Write the scenes». The hero, places, frames and shooting are started by you.

#### Idea

In your own words: who, where, what happens and how it ends. The Writer holds on to concrete details — the place, the time of day, the clothes, a gesture at the end. The age and look of the people come from your words («a girl», «a woman in her forties», «a young man», «a grandmother»); when there are none, the Writer chooses.

> **✗ Worse:** A girl takes an evening walk.
>
> **✓ Better:** A girl in a red coat walks along a riverside promenade at night in the rain, stops under a streetlight and smiles at the camera.

In the second version the Writer has a place, light, weather, clothes and an ending — the scenes will hang together.

#### Photo

Optional (png, jpg, webp). After uploading, choose what to do with it.<br>**First frame** — the video will start exactly from this picture: the video model brings it to life, and the Writer first describes what's in the photo (pose, place, light) and continues the action from that moment.<br>**Look only** — the Writer describes the hero in words, the scenes are shot from text, the photo doesn't get into the shot.

> **✗ Worse:** A vertical phone photo for a 16:9 video — the edges get cropped, the head may go out of frame.
>
> **✓ Better:** A picture of the same shape as the video frame; if the shapes differ, press «Use 9:16» in the warning.

#### Model

Who will shoot (picked in the «Shooting» step of the «How we shoot» route, with each model's time per scene shown): H3 (speech in the video's language, faces from a photo), LTX 2.5 (fast, its own sound), LTX 2.3 (can shoot to your track — clips), WAN 2.2 5B or WAN 2.2 5B · FastWan (picture only). What each can do — the table in [«Video models»](Video-models-%E2%80%94-H3%2C-LTX%2C-WAN). You can change it later too, in the storyboard, and per scene.

#### Length

From 15 seconds to 10 minutes. The video is split into 5 s scenes: 30 s is 6 scenes. On LTX the scenes are 10 s: 30 s is 3 scenes, 15 s is 10 + 5. Shooting time depends on the model: a 30 s draft takes about 10 minutes on H3, 3.5–4 on LTX, about 12 on WAN.

#### Frame

16:9 — horizontal, 9:16 — vertical for phones, 1:1 — square. The size in pixels differs by model: a 16:9 draft is 960×544 on H3, 1024×576 on LTX (the table in «Video models»).

#### Delivery

How the story is told: Cinema, Music video, Ad, Documentary, Fairy tale, Trailer, Vlog, Concert, Dance, Lyric video (words on screen), Nostalgic chronicle, Short story (Shorts), Product review, How-to, Meditative, Comedy, Horror, Musical. A delivery is not a phrase but a set of rules: what the Writer writes, which cameras it prefers, how many scenes have no face (inserts), how long a clip's scenes are. **Writer decides** (the default) — the Writer picks the delivery by the song or the idea and says why; you can change the pick. Older projects: their «Mood» became a delivery (Fantasy and effects — Cinema + the «Epic fantasy» look).

#### Look

How the picture looks: 25 looks in the groups Live, Animation, Drawn, Retro, Genre and your own «Mine». «Writer decides» picks among the offered ones.

- **Paper cut-out** — offered only when H3 shoots the video (LTX does not hold it).
- **Every frame drawn** (the ✎ mark on the tile): «Watercolour», «Oil painting», «Comic», «Pencil sketch», «Claymation», «Stop-motion». From text alone the video models draw them as a live photo, so every scene starts from a picture drawn in the look: scenes with the hero — with their face, inserts and scenes without people — the place or the detail. The scene's prompt is only the motion and one phrase about the technique; a scene's continuation goes on from its last frame. It takes longer: one more picture per scene, and the time estimate counts them. In «Claymation» and «Stop-motion» the face may drift in motion. The other looks are not offered for now.
- **What a look sets**: the start of the video's style (the same in every prompt), the rules for the hero's appearance, the portrait's framing and the singing scenes' camera.
- **Live looks**: the Writer describes a real person with real features (age, face shape, nose, brows, moles, skin with texture), and the words that draw a doll — «porcelain skin», «huge eyes», «long lashes», «flawless skin» — are removed from the description by themselves; the portrait is waist-up.
- **Delivery and look** combine freely. The look can be changed on a finished project too (the «Delivery · Look ✎» chips in the storyboard's header): the style is rebuilt, the scenes' texts — locked ones too — stay untouched.
- **In the graph** the delivery and the look live in the «Project style» bar above the canvas, and a scene may change its own look (the ◆ chip). A look with every frame drawn holds in the graph only from a first frame drawn in it: a scene with no «start» picture gets a warning and the button «Draw the first frame», which adds a «Picture» node in the look and links it to the scene.
- **No brands**: names and prompts carry only the features of a style, no brands or artists' names.

> **✗ Worse:** Anime for a clip about a real singer — the face drifts away from the photo.
>
> **✓ Better:** Live cinema, Night neon or Golden hour — the face holds by the hero's photo.

#### Own look

The «add in words» field under the looks: faded colours, soft sunset light — the Writer puts it into the video's style. «Save as my look» keeps the chosen look with these words under your name; it shows in the group «Mine» (the «All» tab and its own). Delete — the cross on its chip.

#### Who's in the shot

Lives in «Fine settings» (the link under the buttons).<br>**From the idea** — the Writer decides from the text.<br>**One hero** — one hero in every scene: a person, an animal, a robot or a creature, as the idea says.<br>**Several** — 2–3 heroes, each scene with its own cast. A person with a pet, a robot or a creature is already two heroes.<br>**No people** — landscapes, objects, effects. Instead of a hero the Writer describes a «world», and each scene starts where the previous one ended.

#### Hero in your own words

In «Fine settings», for a story (a clip has no such field). Optional: describe the hero as you like, in any language, e.g. «an old rusty robot with one round blue eye and an antenna, on wheels». The Writer translates the text for the model and keeps this hero as the main one; empty — the hero follows the idea. This is how you shoot a hero that is not a person: an animal, a robot, a creature.

#### Music and sound

In «Fine settings». What the model itself should compose, e.g. «warm ambient, soft piano» (WAN makes no sound). Empty — only the scene's sounds. Every scene has its own music, so the melody changes from scene to scene; one piece of music for the whole video is your own track (the [«Quality, LoRA, music, output»](Quality%2C-LoRA%2C-music%2C-output) section).

#### How we shoot

The row of steps under the choices: Words → Script → Hero → Places → Frames → Shooting → Montage. It is both the plan (what the autopilot will do) and the settings. The tiles stay put; each step shows its time «~2 min». The switch in a tile skips the step or brings it back; «Script» and «Shooting» are choices (who writes, the model). The header shows the estimate, e.g. «≈ 14 min · 6 scenes · 16:9 · MiniMax H3»: the studio computes it itself with the same figures the work uses, on this PC's GPU or on the cloud server.<br>**Click a step** to switch it off: it turns dashed and struck through, marked «skipped»; the line under the row says what that costs and gives «Restore». Anything skipped can be done later on the storyboard.<br>**Words** — the song's words; if the studio has already recognised them, the step shows as done («already taken from the song»).<br>**Script** — a click switches «the writer» ↔ «I write»: the route ends at the script, the studio only cuts the scenes and opens the storyboard; you write the texts (or «Write the rest» lets the Writer finish); the button stays «Make the video».<br>**Hero** — Krea draws the hero's portrait; off, the hero comes from the text, and with a photo it is the face from the photo, no candidates («face from the photo, no candidates»).<br>**Places** — the places are painted first and the frames drawn in them; the step works only together with «Frames».<br>**Frames** — FLUX draws each scene's first frame. If the look draws every frame, the step cannot be switched off: it carries a lock and the note «this look draws every frame».<br>**Shooting** — a click opens the model choice, with each model's time per scene.<br>**Ask me ↔ Decide yourself** — in the route's header. «Ask me» puts flags: on «Hero» a stop (pick the hero), on «Shooting» a trial (one scene); «Decide yourself» goes without stops.<br>On a phone the route is a list with the time on the right, and the buttons stick to the bottom. **LoRA** live in the step that draws: the «LoRA» button in the tile's corner («LoRA · 2» when chosen) opens the chosen ones with their strength and ×, and the library below. In «Shooting» the video LoRA, only of the chosen model (H3 — H3's, LTX 2.3 — its own); in «Hero» Krea 2's (portraits and places), in «Frames» FLUX.2 Klein's. A step that is off has no button, and a click on it never switches the step off. On a model change the other model's LoRA are removed, and a line under the route says which.

#### Write the scenes

Creates the video and starts the Writer: 20–30 s per 30 s of video, a little longer with a photo. The storyboard opens right away and fills in when the Writer is done.

#### Without the Writer

The «Own prompts» switch above the form: an empty storyboard of the length you need, with no language model. You write each scene's prompt yourself, in English; H3 gets it word for word, LTX and WAN without the H3 markup (the [«How to write a prompt»](How-to-write-a-prompt) section).

#### How to start

The «What are we shooting?» box, the row of choices, the «How we shoot» route and the two buttons under it; next to them — small links: «Fine settings» (for a story, what does not change the route: «Who's in the shot», «Music and sound»), «Own prompts» (an empty storyboard) and «Clip: all settings» (a clip from a song step by step with every choice, the «Clip from a song» section). A link opens its form under the box; a second click or «Fold» folds it. Under the box is the second way, **«Or build it on the canvas»**: a graph of nodes (branches and two endings, your own chains of scenes, a clip on the bars, a film with heroes). Above the cards — the frame, the model and a name; a click on a template card (or «Empty canvas») creates the graph and opens the canvas at once; «All templates» opens the window with all of them.

#### Your videos

All projects as a gallery: the cover, the name, the length, «Delivery · Look». On top — **All / Clips / Stories / Drafts / Ready** (stories are storyboards from an idea and own prompts, drafts have no assembled video yet), search by name and «More filters»: kind (storyboards, clips, graphs), models (several allowed — a video matches if at least one of its scenes was shot by a chosen model), frame, state (done, not shot, check scenes, unfinished, in progress now) and order (modified, created, longest, by name). Each option shows how many videos it would leave; the choice is remembered, «Reset» brings everything back. On a phone the filters are behind the «Filters» button. The card shows the kind's icon (film — storyboard, note — clip, layers — graph) and the state: «Writer is writing…», «shooting…», «check 2» — two scenes have remarks, «not shot», «done» with the size; for a graph — «building…», «done» or «not built». «In progress now» is a video with any work going on: the Writer writing, scenes or takes being shot, a graph being built. The strip under the frame shows the models that shot the video, each as long as its share of scenes (purple — H3, terracotta — LTX 2.5, ochre — LTX 2.3, green — WAN, light green — FastWan); a vertical video is shown whole, on its own blurred background. «from Remiqora» is a clip carried over with its shot scenes from the old Remiqora. The trash can in the corner deletes the whole video.
