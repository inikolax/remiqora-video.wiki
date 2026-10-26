*Scenarios · [Русский](%D0%A1%D0%B2%D0%BE%D0%B8-%D0%BF%D1%80%D0%BE%D0%BC%D1%82%D1%8B-%E2%80%94-%D1%80%D0%B0%D1%81%D0%BA%D0%B0%D0%B4%D1%80%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B2%D1%80%D1%83%D1%87%D0%BD%D1%83%D1%8E) · [Contents](Home)*

At the end you will have a video where every scene was shot from your own English prompt — without the writer or a language model.

15–30 minutes for the prompts plus shooting; any model. You need to be able to write a prompt in English — or take a preset.

### 1. Open an empty storyboard

On the home screen, in the switch above the form, choose «Own prompts». «Title» is optional. Choose «Length» (next to it you see how many scenes it makes: 5 s each on H3 and WAN, 10 s each on LTX), «Frame» and «Model». Click «Open storyboard» — it opens right away.

### 2. Start the first scene

On the empty scene's card, click «Write prompt»: the scene is selected and the cursor goes to the «Prompt for the model, as is» field in the inspector. While the field is empty, there is a «Preset» above it — it inserts a sample prompt following the H3 formula, with «...» in place of the place, actions and sound.

### 3. Write the prompt

Rewrite the preset for your scene: the style, `Scene:` — the place, `Camera:`, `Timeline:` with actions by seconds (`[0s-2s]`), `Audio:`. The «What happens» field is a note for you; it doesn't go to the model.

*The preset's timeline is for 5 s: in a 10 s scene (LTX), stretch it to `[…-10s]`.*

### 4. Link the scenes

In the inspector, «Start»: «New scene — from the prompt only», or a continuation — «from the last frame of the previous one» or «from the last frame of scene N» (a cutaway: go back to the moment where scene N ended). Start a continuation's prompt with the line `Continue seamlessly from <Picture 1>.` — the continuation preset already has it. On the card such a scene is marked «from frame N».

### 5. Add scenes

«Add scene» above the cards inserts an empty continuation after the selected one; the writer doesn't fill it in. Cards are reordered by the dots on the left; the first scene is always new.

### 6. Shoot the video

In the shooting panel choose «Quality» («Draft» first) and click «Shoot video». H3 gets your prompt word for word. LTX and WAN get it reworked: without the `<Picture 1>` line, the timeline as one paragraph of sentences, without the tail about on-screen text; WAN also without lines and the `Audio:` line.

> 💡 One scene, one place. If a continuation says «she walks into a different room», the model makes a jump mid-scene: a new place is a new scene.

> 💡 A prompt is hard to get right the first time: debug it in the Lab on a single scene, with the same seed, and only then paste it into the storyboard.

Next: [How to write a prompt](How-to-write-a-prompt), [Presets](Presets), [One scene in the Lab](One-scene-in-the-Lab)
