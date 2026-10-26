*Shooting and video · [Русский](%D0%9C%D0%BE%D0%B4%D0%B5%D0%BB%D0%B8-%D0%B2%D0%B8%D0%B4%D0%B5%D0%BE-%E2%80%94-H3%2C-LTX%2C-WAN) · [Contents](Home)*

The video model is chosen at creation and changed in the storyboard panel («Model») or the graph’s; a scene can have its own («Model» in the scene inspector). All models run on one worker: at the first scene of another model, the previous one unloads and the new one loads, up to half a minute extra.

| Model | Good for | Sound and voice | Scene up to | Draft / final, 16:9 | 5 s scene, draft | LoRA |
|---|---|---|---|---|---|---|
| **MiniMax H3** | faces and acting, faces from a photo (Ref2VA) | own sound, lines in the video's language | 15 s | 960×544 / 1344×768 | ≈ 95 s | `loras\h3` |
| **LTX 2.5** | fast scenes with sound; «arrive at a frame» | own sound, lines | 10 s | 1024×576 / 1280×704 | ≈ 29 s | `loras\ltx25` |
| **LTX 2.3** | clips: shoots to your track, heroes sing; a hero’s voice from a sample (ID-LoRA); «arrive at a frame» | own sound, lines | 10 s | 1024×576 / 1280×704 | ≈ 32 s | `ltx\loras`, `ltx\ic-loras` |
| **WAN 2.2 5B** | picture only; Apache-2.0 license, fine for commercial use too | none | 5 s | 960×544 / 1280×704 | ≈ 120 s | `loras\wan5b` |
| **WAN 2.2 5B · FastWan** | the same as WAN, several times faster: 8 steps instead of 20 | none | 5 s | 960×544 / 1280×704 | ≈ 40 s | same as WAN |

Times are measured on an RTX 4080 with the model already in memory; «Models and settings» shows this machine’s measurements. The LoRA folders are in `E:\ai\models` and are changed there too. In the storyboard, scenes are 5 s each, 10 s on LTX.

#### LTX: two stages

LTX 2.5 and 2.3 shoot at half size, then upscale the latent twice. They don’t keep faces from a photo: the face is held by words and the start frame.

#### WAN without sound

Lines won’t be heard; the video’s only sound is your track. Silence goes into clips without a track, so the join and the montage work as usual.

#### Prompt per model

The storyboard keeps the H3 prompt, while LTX and WAN get their own, built from the same scene fields following their model’s guide. LTX: one paragraph in the present tense — style, place, who is there, the action from start to finish, camera, sound with lines. WAN: who, where, motion, camera, style, no sound; for a continuation and a scene from a photo, only motion and camera. In the inspector you see this under «Prompt for the model, EN»: «LTX 2.5 will get…». LTX and WAN get a scene’s own prompt reworked: without H3 marks, the timeline as one paragraph, without the tail about lettering, and for WAN without lines and sound. Switching models doesn’t spoil the storyboard: switch back to H3 and what H3 shot comes from the cache.

#### Cache

Each model has its own scene keys: what one model shot isn’t mixed up with another. H3’s keys are the same as before the other models appeared.

#### Weights

«Models and settings» → the model’s section: which files are needed, where they are, where to download them. Without weights, a model is marked «no weights» in the list.
