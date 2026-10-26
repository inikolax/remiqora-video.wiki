*Storyboard · [Русский](%D0%93%D0%B5%D1%80%D0%BE%D0%B9%2C-%D1%81%D1%82%D0%B8%D0%BB%D1%8C-%D0%B8-Ref2VA) · [Contents](Home)*

#### Title

The Writer comes up with it; click it (there's a pencil next to it) to change it. Under the title — a line like on a clapperboard: how many scenes, length, frame, mood, how many people and how long the Writer took to write the script.

#### Cards / Graph

To the right of the title: «Cards» is this screen; «Graph» is the same storyboard on a canvas, where links are edited with the mouse. Montage is the «4 Montage» step in the header.

#### Rewrite unpinned

Above the cards, in the «Scenes» heading, with the Writer's icon and the number of scenes without a lock. The Writer rewrites every scene without a lock; pinned ones stay and serve it as anchors. With more than three scenes it asks first.

#### Add scene

In the same place, above the cards: a continuation after the selected scene; the Writer writes it right away.

#### Hero card

The hero's look and outfit (or the «world» when there are no people). These words go into every scene **word for word** — they are what keeps the face from scene to scene. «EN» shows the text that goes to the model.

> **✗ Worse:** a woman with brown hair
>
> **✓ Better:** a 27-year-old woman with a dark chin-length bob, olive skin, brown eyes and a small mole on her left cheek

The more features, the less the face changes between new scenes. The remark «described too briefly» is about the same thing.

#### Edit

Edit the heroes in your own words: sex, age, look, outfit. «Update prompt from text» translates them into English. In «Several» mode you can add a hero (up to three) or remove one. After an edit, all scenes are reshot.

#### Hero photo

Every hero can have their own photo. «Describe from photo» — the Writer describes the face, hair, sex and age in ~10 s; the outfit stays yours. The photo itself doesn't change the description until you press the button.

#### Draw from description

For a hero without a photo: Krea 2 draws them from their look, outfit, the video's style and the place of their first scene (about 10 s, a GPU job); the drawing becomes the hero's photo. On H3, Ref2VA keeps the face by it; in a clip, the singing scenes start from it. «Draw again» gives another drawing.

#### Hero's voice

A sample of 5–10 s of clean speech: «File», «Record voice» from the microphone, or «From a scene…» — the voice of a shot scene without music and noise (Demucs, about a minute on the GPU). «Sample from» and «Length» set which piece to take. Scenes on LTX 2.3 (not to a track) where only this hero speaks are shot with ID-LoRA in this voice; under the sample you can see how many such scenes there are. Changing the sample reshoots them.

#### Keep the face from the photo

Ref2VA: new scenes are shot by a separate model that uses the hero's photo as the face reference. Only for H3 scenes: LTX and WAN scenes don't keep a face from a photo. Visible if the video has a photo. The model also picks up the surroundings from the picture.

> **✗ Worse:** The heroine in profile against a lavender field — the face is hard to see, and the field will turn up in every scene.
>
> **✓ Better:** A frontal portrait, the face large, even light, a neutral background.

#### In all scenes

An experiment, off by default. Ref2VA shoots continuations too: the last frame is pinned as the first, and the face is checked against the photo every time. The face holds longer, but the head may drift out of the frame. Switching it reshoots the whole video.
