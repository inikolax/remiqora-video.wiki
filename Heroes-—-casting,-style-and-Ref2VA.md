*Storyboard · [Русский](%D0%93%D0%B5%D1%80%D0%BE%D0%B8-%E2%80%94-%D0%BA%D0%B0%D1%81%D1%82%D0%B8%D0%BD%D0%B3%2C-%D1%81%D1%82%D0%B8%D0%BB%D1%8C-%D0%B8-Ref2VA) · [Contents](Home)*

#### Title

On the «Shooting» tab, at the top; click it (there's a pencil next to it) to change it. Under it — a line like on a clapperboard: how many scenes, length, frame, how many people and how long the Writer took to write the script.

#### Rewrite unpinned

In the «Script» view (above the scenes: «Show» → «Script»), above the list of scenes, with the Writer's icon and the number of scenes without a lock. The Writer rewrites every scene without a lock; pinned ones stay and serve it as anchors. With more than three scenes it asks first.

#### Add scene

In the «Grid», at the end of every episode — the «+ Scene» tile: a continuation in this episode (it starts from the last frame of the scene before it), and under it «+ New episode after» — a scene with its own first frame and place. In the «Script» — «Add scene»: a continuation after the selected one. The Writer writes the new scene from its neighbours right away. In a clip the new scene takes the second half of the scene before it (on the nearest bar), and the song's words are shared between them — the other scenes keep their place in the song; a scene shorter than 3 s can't be split so, pick another.

#### Who is it

For every hero on the «Heroes» tab, next to the name: **Person**, **Animal**, **Robot** or **Creature**. The Writer sets the kind from the idea: a story about a fox gets no person. The fields follow the kind: gender and age exist for a person only, the others get «Species and coat», «Robot's look» or «Creature's look» instead, and their own tweaks («fluffier», «lighter coat», «newer», «more worn», «brighter glow»). The portrait, the scene prompt and the frame name the kind, and the description opens with the body shape and the way of moving: a robot on wheels has no legs. «Describe from photo» also describes a hero that is not a person, without an age; only an animal keeps its sex. «Own description» replaces the look and the outfit with your words in any language («Describe from my words» translates them; the portrait has to be drawn again). A hero that is not a person has no face, so the face checks and the match in percent skip it.

#### Casting

The «Heroes» tab: the heroes on the left (when there are several; «Add a hero» is there too, up to three), the approved portrait big in the middle, beside it the gender, age, look and outfit — all edited in place. The words of the look and the outfit go into every scene **word for word** — they are what holds the face from scene to scene. Edited the look after the portrait? The portrait gets a yellow mark and the line «the portrait shows another look» with «Draw from the look»: the writer translates the look, Krea draws four new faces. With no people, the «world» stands instead of the heroes.

> **✗ Worse:** a woman with brown hair
>
> **✓ Better:** a 27-year-old woman with a dark chin-length bob, olive skin, brown eyes and a small mole on her left cheek

The more features, the less the face changes between new scenes. The remark «described too briefly» is about the same thing.

#### Adjust features

Same face, one detail changes. Pick features — age, hair, smile, makeup, light — or write your own change («red shoulder-length hair»), then «Draw 2 tries». FLUX.2 Klein edits the approved portrait itself, so the face holds, an own photo included; without FLUX.2 Krea draws on the portrait's seed. Your own change goes into English by the writer first. The try you approve adds the change to the look (not the light: that is for the tries only). About 30–60 s.

#### Another person

A new face — the hero's scenes will be reshot. «New faces from this look»: four Krea 2 tries from the look, the outfit, the video's style and the place of the hero's first scene (an edited look is translated by the writer first). «Describe anew»: edit the look above, then «Draw from the look». «Own photo»: your picture becomes the portrait; «Describe from photo» rewrites the look from it.

#### Tries

Every try stays in the project. A click on a try compares it with the approved portrait: before, after and what is added to the look; «Approve» makes it the portrait (the one before stays among the tries; a new face asks first), «Remove the try» or the cross drops it. A try where the detector found two people or no face is framed yellow: Krea sometimes draws a second figure behind the hero. On H3 Ref2VA holds the face by the portrait, in a clip the singing scenes start from it, FLUX.2 Klein draws the scenes' frames from it.

#### In the scenes

Under the tries — the shot scenes with the hero and how close the face on each one's last frame is to the portrait (SFace). Below the line — «another face» in a yellow frame: reshoot that scene or draw it a frame. «No face seen» — the hero has their back to us or is far away. A click opens the scene.

#### All fields and EN

Under the look and in the «Voice» row («Set up») — the full form: the hero's voice, the photo, the look in English as it goes to the model, «Update the prompt from the text». In «Several» mode a hero is removed with «Remove» next to their name. After an edit of the look, the hero's scenes are reshot.

#### Hero photo

Every hero can have their own photo. «Describe from photo» — the Writer describes the face, hair, sex and age in ~10 s; the outfit stays yours. The photo itself doesn't change the description until you press the button.

#### Draw frames for all scenes

For every new scene with a hero who has a photo, FLUX.2 Klein draws the first frame: their face from the photo in the scene's place, with the scene's framing and first action (about 5 s a frame, the model loaded once). The scenes start from these frames — the face and the place hold from the first frame instead of being invented by the video model anew. A frame already there is replaced, and those scenes are shot anew. The clip wizard draws the frames itself, right after the singer's portrait. FLUX.2 Klein's first reference is the face cut out of the portrait, the second the whole portrait, the third the place; the hero's outfit goes into the frame's prompt word for word. When the face on the frame doesn't look like the hero, more seeds are tried a step closer (wide → medium → close-up), the best frame stays and the scene takes its framing. A frame that never got alike is marked «the frame is not like the hero» on the card and in «Before shooting».

#### Redraw the unlike ones

A button on the hero's tab and in «Before shooting»: the scenes whose frame doesn't look like the hero are drawn again in one job. A new frame stays only when its face is closer to the hero's photo, otherwise the old one stays. The clip wizard does this step itself, after the frames.

#### Places

A picture of each place of the video: the flat, the street, the roof. A scene's frame is drawn with it as the second reference after the hero's photo, so the place stays the same from scene to scene while each scene has its own camera in it; without a picture FLUX.2 Klein draws the place from the words anew every time. «Gather places»: the writer sorts the new scenes into 2–6 places and describes each as an empty set (in English, for the model; edited under «Edit»). «Draw»: Krea 2 paints the place empty, with nobody in it (about 5 s); «Another one» draws another; «Own photo» puts your picture in place of the drawn one. A scene's place is picked in its panel («Place»). The places themselves change no shot; the frame drawn with them does: after a new picture of a place, draw its scenes' frames again. The clip wizard gathers and draws the places itself, before the frames (the «Places» box in the wizard). The «Draw the scenes' frames in the places' pictures» box turns them off: the frames are drawn from the words again, the places and pictures stay.

#### Hero's voice

A sample of 5–10 s of clean speech: «File», «Record voice» from the microphone, or «From a scene…» — the voice of a shot scene without music and noise (Demucs, about a minute on the GPU). «Sample from» and «Length» set which piece to take. Scenes on LTX 2.3 (not to a track) where only this hero speaks are shot with ID-LoRA in this voice; under the sample you can see how many such scenes there are. Changing the sample reshoots them.

#### Keep the face from the photo

Ref2VA: new scenes are shot by a separate model that uses the hero's photo as the face reference. Only for H3 scenes: LTX and WAN scenes don't keep a face from a photo. Visible if the video has a photo. The model also picks up the surroundings from the picture.

> **✗ Worse:** The heroine in profile against a lavender field — the face is hard to see, and the field will turn up in every scene.
>
> **✓ Better:** A frontal portrait, the face large, even light, a neutral background.

#### In all scenes

An experiment, off by default. Ref2VA shoots continuations too: the last frame is pinned as the first, and the face is checked against the photo every time. The face holds longer, but the head may drift out of the frame. Switching it reshoots the whole video.
