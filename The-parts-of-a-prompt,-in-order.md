*Prompts · [Русский](%D0%A7%D0%B0%D1%81%D1%82%D0%B8-%D0%BF%D1%80%D0%BE%D0%BC%D1%82%D0%B0-%D0%BF%D0%BE-%D0%BF%D0%BE%D1%80%D1%8F%D0%B4%D0%BA%D1%83) · [Contents](Home)*

A prompt is easiest to write in parts, each as its own paragraph, in the same order as in the breakdown at the top of the help. In the Lab, the field shows which parts are already there, and a click on a missing one inserts its template.

#### Starting from a frame

Only if the scene starts from a ready picture: a continuation from the last frame, or a photo. The first line is `Continue seamlessly from <Picture 1>.` Then what starts now. Don't describe the place, the people and the light again: the picture sets them, and a description that differs from it (another place, another framing) leads to another scene. The line `Everything stays as in the picture: the same people, place, light, colours and framing.` is enough instead. A new scene from text doesn't need the «Continue seamlessly» line.

#### Style

What kind of film it is: live action or animation, light, color, lens, film stock. The same paragraph in every scene of the video. Styles H3 knows: `live-action`, `cinematic`, `2D-animated`, `3D CG`, `claymation`, `watercolor`, `vintage film`.

> **✗ Worse:** beautiful, high quality, 8k, masterpiece
>
> **✓ Better:** Realistic live-action cinematic look, warm evening lamp light, shallow depth of field, film grain.

Words of praise tell the model almost nothing; light, lens and film stock do.

#### Hero

Age, hair, face, clothes. Repeat the description word for word in every scene: describe the clothes differently and they will change.

#### Place

`Scene:` — where and when: a room or a street, weather, time of day, the main objects.

```
Scene: a small kitchen at dawn, rain on the window, a kettle on the stove.
```

#### Camera

`Camera:` — shot size and movement: `Camera: close-up, slow push-in.` All the words are in the «Camera and light» section.

#### Timeline

`Timeline:` — what happens second by second, one action per line. The segments follow each other and together make up the scene's length.

```
Timeline:
[0s-2s] She lifts the cup to her lips.
[2s-4s] She looks out of the window.
[4s-5s] She smiles.
```

#### Sound

`Audio:` — H3 makes the sound together with the video. List the sounds of the place and the actions; describe music by instruments and tempo, not by mood.

> **✗ Worse:** Audio: epic emotional music.
>
> **✓ Better:** Audio: slow solo piano with soft strings. Rain on the glass, a spoon clinking in a cup.

No music: `Audio: no music, only the natural sound of rain and footsteps.`

#### Tail

`Keep her face, hair and outfit exactly the same. No text, subtitles, logos or watermarks.` The first sentence helps continuations keep the hero, the second works against lettering in the shot.
