*Idea · [Русский](%D0%AD%D0%BA%D1%80%D0%B0%D0%BD-%D0%98%D0%B4%D0%B5%D1%8F) · [Contents](Home)*

#### Idea

![The idea screen: the writer, the length, the frame and the videos made so far](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/01-idea.png)
*The idea screen: the writer, the length, the frame and the videos made so far*

In your own words: who, where, what happens and how it ends. The Writer holds on to concrete details — the place, the time of day, the clothes, a gesture at the end.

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

Who will shoot: H3 (speech in the video's language, faces from a photo), LTX 2.5 (fast, its own sound), LTX 2.3 (can shoot to your track — clips), WAN 2.2 5B or WAN 2.2 5B · FastWan (picture only). What each can do — the table in [«Video models»](Video-models-%E2%80%94-H3%2C-LTX%2C-WAN). You can change it later too, in the storyboard, and per scene.

#### Length

From 15 seconds to 10 minutes. The video is split into 5 s scenes: 30 s is 6 scenes. On LTX the scenes are 10 s: 30 s is 3 scenes, 15 s is 10 + 5. Shooting time depends on the model: a 30 s draft takes about 10 minutes on H3, 3.5–4 on LTX, about 12 on WAN.

#### Frame

16:9 — horizontal, 9:16 — vertical for phones, 1:1 — square. The size in pixels differs by model: a 16:9 draft is 960×544 on H3, 1024×576 on LTX (the table in «Video models»).

#### Mood

Cinema, Clip, Ad, Fantasy and effects, Documentary. Sets the style of the whole video: light, color, pace, camera.

#### Who's in the shot

**One hero** — one person in every scene.<br>**Several** — 2–3 people, each scene with its own cast.<br>**No people** — landscapes, objects, effects. Instead of a hero the Writer describes a «world», and each scene starts where the previous one ended.

#### Music and sound

What the model itself should compose, e.g. «warm ambient, soft piano» (WAN makes no sound). Empty — only the scene's sounds. Every scene has its own music, so the melody changes from scene to scene; one piece of music for the whole video is your own track (the [«Quality, LoRA, music, output»](Quality%2C-LoRA%2C-music%2C-output) section).

#### Write the scenes

Creates the video and starts the Writer: 20–30 s per 30 s of video, a little longer with a photo. The storyboard opens right away and fills in when the Writer is done.

#### Without the Writer

The «Own prompts» switch above the form: an empty storyboard of the length you need, with no language model. You write each scene's prompt yourself, in English; H3 gets it word for word, LTX and WAN without the H3 markup (the [«How to write a prompt»](How-to-write-a-prompt) section).

#### How to start

Above the form — four ways: «Writer» (an idea in your words), «Clip» (from a song, the «Clip from a song» section), «Own prompts» (an empty storyboard) and «Graph» (a canvas of nodes; «Choose a template» opens the templates window, with an empty canvas there too).

#### Your videos

All projects; on top — search by name and filters: kind (storyboards, clips, graphs), models (several allowed — a video matches if at least one of its scenes was shot by a chosen model), frame, state (done, not shot, check scenes, unfinished, in progress now) and order (modified, created, longest, by name). Each option shows how many videos it would leave; the choice is remembered, «Reset» brings everything back. On a phone the filters are behind the «Filters» button. The card shows the kind's icon (film — storyboard, note — clip, layers — graph) and the state: «Writer is writing…», «shooting…», «check 2» — two scenes have remarks, «not shot», «done» with the size; for a graph — «building…», «done» or «not built». «In progress now» is a video with any work going on: the Writer writing, scenes or takes being shot, a graph being built. The strip under the frame shows the models that shot the video, each as long as its share of scenes (purple — H3, terracotta — LTX 2.5, ochre — LTX 2.3, green — WAN, light green — FastWan); a vertical video is shown whole, on its own blurred background. «from Remiqora» is a clip carried over with its shot scenes from the old Remiqora (the remiqora-video-old folder). The trash can in the corner deletes the whole video.
