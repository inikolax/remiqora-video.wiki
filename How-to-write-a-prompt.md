*Prompts · [Русский](%D0%9A%D0%B0%D0%BA-%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D1%8C-%D0%BF%D1%80%D0%BE%D0%BC%D1%82) · [Contents](Home)*

A prompt is the text the model shoots a scene from: what is seen, what happens, what is heard. In the storyboard, code builds it from the scene's fields; you don't need to write it. You write the prompt yourself in the Lab and in «Own prompt» mode — this section is for those. Ready prompts to copy are in «Presets».

> 💡 **The formula in the «Prompts» sections is for H3:** the labels `Scene:`, `Camera:`, `Audio:`, a timeline by the second, the tail. LTX and WAN get your prompt reworked: without the line `Continue seamlessly from <Picture 1>.` and the `<Picture N>` labels, the timeline as one paragraph of sentences in order, without the «No text, subtitles…» tail (it makes LTX draw subtitles); WAN also without spoken lines and the `Audio:` line. Storyboard scenes on LTX and WAN get their own prompt, built from the same fields (the «Video models» section).

#### Language

English: models understand it best. If English isn't your first language, write the scene in your own, run it through a translator and check it against the examples below. Only the words a character says out loud stay in your language (the «Speech and dialogue» section).

#### What is seen and heard

The model doesn't know the plot, the thoughts or the hero's past — only the picture and the sound of these seconds. Instead of a feeling, describe what the face and hands do.

> **✗ Worse:** She feels lonely and remembers her past.
>
> **✓ Better:** She sits alone on a bench, looks down at an old photo and slowly wipes away a tear.

A memory can't be filmed; a downward glance, a photo in her hands and a tear can.

#### Concrete words

Object, color, material, time of day, weather — the more precise, the less the model makes up on its own.

> **✗ Worse:** a woman in a nice dress in a city
>
> **✓ Better:** a woman in a long emerald silk dress on a wet cobblestone street at night, neon reflections in the puddles

#### Scene length

In the Lab, from 1 second up to the model's limit (H3 — 15, LTX — 10, WAN — 5); in the storyboard, 5 or 10 s, depending on the model. 5 seconds hold 1–3 simple actions. A story of five events is several scenes, not one long prompt.

#### Prompt length

Usually 60–150 words. Longer is fine if every word is about the shot; retelling the plot and repeating yourself don't help.

#### Age

Only adult characters appear in Remiqora Video. State the age directly: `an adult woman, about 30`.

#### Seed

The number the shoot's randomness depends on. The same prompt with the same seed gives the same take. To see what an edit does, change a word or two and shoot with the same seed — in the Lab that's «Repeat with seed».

#### Negatives

H3 has no separate "what not to show" field. A short negative at the end helps, but not always; describing what should be there is more reliable.

> **✗ Worse:** Scene: a street, no people, no cars.
>
> **✓ Better:** Scene: an empty quiet street at dawn, closed shutters, wet asphalt.
