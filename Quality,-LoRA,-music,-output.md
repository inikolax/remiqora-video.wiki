*Shooting and video · [Русский](%D0%9A%D0%B0%D1%87%D0%B5%D1%81%D1%82%D0%B2%D0%BE%2C-LoRA%2C-%D0%BC%D1%83%D0%B7%D1%8B%D0%BA%D0%B0%2C-%D0%B2%D1%8B%D1%85%D0%BE%D0%B4) · [Contents](Home)*

#### Model

Who shoots the video: H3, LTX 2.5, LTX 2.3, WAN 2.2 5B or WAN 2.2 5B · FastWan. Under the list: what the model won’t do with this storyboard (lines, faces from a photo, sound). Switching models reshoots the scenes; what another model shot stays in the cache. Details in the «Video models» section.

#### Shoot to the track

LTX 2.3 only, when your own track is loaded. Each scene gets the piece of the track from where it sits in the video and is shot to it: motion to the music, lips to the song’s vocals. The video’s sound is the track itself. Editing the track or its start reshoots the scenes. The pieces are counted from the storyboard: if you reorder, trim or speed up scenes in the montage, the picture and the song will drift apart.

#### Quality

**Draft** is smaller and faster, **Final** is bigger and noticeably more detailed. Size and time differ per model (the table in [«Video models»](Video-models-%E2%80%94-H3%2C-LTX%2C-WAN)): on H3 the draft is 960×544, about 1.5 min per 5 s scene, the final 1344×768, about 4.5 min; on LTX the final at 1280×704 takes about a minute. The final is shot with the same seeds, so the scenes are the same, only sharper. Handy: first a draft, fix things, then the final.

#### LoRA

Fine-tunes of the video model; each model has its own folder inside the models folder: H3 `loras\h3`, LTX 2.3 `loras\ltx23`, LTX 2.5 `loras\ltx25`, WAN and FastWan share `loras\wan5b`, Krea 2 `loras\krea2` (the folders are changed in «Models and settings»). Put a .safetensors into the folder and the LoRA shows up in the list by itself. «+ from library» shows the video model’s LoRA, the slider is the strength, × removes it. 0.6–1 is usually enough; higher, and the LoRA’s style overrides the prompt. Changing a LoRA or its strength reshoots the whole video. If you switch the video model, the other model’s LoRA stay in the list but don’t act (a yellow line), and scenes with their own model (a clip) take only their own.

#### Music

Your own track for the whole video: mp3, wav, m4a, flac or ogg goes on as one track after the join.<br>**Track volume**: 0–150 %. **Scene sound**: how much of the scenes’ sound to keep under the music (at 30 % steps and wind are audible). **Start track at**: from which second. **Fade out at the end**: a smooth exit.<br>Changing the track or the levels doesn’t reshoot scenes: the button becomes «Mix the music», which takes seconds. The exception is «Shoot to the track»: there, editing the track or its start reshoots the scenes.

#### No music in scenes

The model stops composing music in every scene and makes only sounds, so they don’t clash with your track. It changes the prompts, so the scenes will be reshot.

#### Output

**As shot**: no upscaling. **1080p** and **4K**: NVIDIA RTX Video upscaling after the join, ~10–15 s per 30 s of video.<br>**HDR10**: RTX TrueHDR, for watching on an HDR screen; on a regular one it looks washed out.<br>**48 frames per second**: RIFE draws in-between frames, motion gets smoother; frames aren’t blended at the cuts to new scenes.<br>Changing the output doesn’t reshoot scenes: the button becomes «Rebuild».

#### Main button

Changes with the situation: «Shoot video», «Build video» (everything is shot), «Mix the music», «Rebuild», «Open video». Under it: how many scenes come from the cache and how many have to be shot.
