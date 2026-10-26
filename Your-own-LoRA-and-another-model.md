*Scenarios · [Русский](%D0%A1%D0%B2%D0%BE%D1%8F-LoRA-%D0%B8-%D0%B4%D1%80%D1%83%D0%B3%D0%B0%D1%8F-%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C) · [Contents](Home)*

At the end the video is shot with your LoRA, you know what happens when you change the model, and you see one scene on all models side by side.

![The Models page: the weights by role, downloads and folders](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/08-models.png)
*The Models page: the weights by role, downloads and folders*

10 minutes plus reshooting; any model. You need a LoRA file (.safetensors) made for exactly the model you shoot with.

### 1. Put the file into the model's folder

Each model has its own folders; one model's LoRA doesn't fit another. By default: H3 — `E:\ai\models\loras\minimaxH3`, LTX 2.3 — `E:\ai\models\ltx\loras` and `ltx\ic-loras`, LTX 2.5 — `E:\ai\models\loras\ltx25`, WAN and FastWan — `E:\ai\models\loras\wan5b`, Krea — `E:\ai\models\loras\krea2`. The file shows up in the lists by itself; no restart needed.

*In .env these are LORA\_DIRS, LTX23\_LORA\_DIRS, LTX25\_LORA\_DIRS, WAN\_LORA\_DIRS, KREA\_LORA\_DIRS.*

### 2. Check it on the «Models» page

The «LoRA» section lists the H3 folders, each with an «Open» button. The «LTX 2.5», «LTX 2.3», «WAN 2.2 5B» sections have «LoRA folders for …» (one per line, «Add folder…») and a «LoRA for …» list: the file kind, size, rank, «trigger: …». A yellow label means the file seems to be for another model or isn't tested on this one; full weights instead of a LoRA are blocked.

### 3. Choose a LoRA for the video

Open the video from the list on the home screen. In the shooting panel, under «LoRA», «+ from library»: only LoRAs of the video's model are there. The slider is the strength from 0 to 1.5; 0.6–1 is usually enough, higher and the LoRA's style overrides the prompt. × removes it. Changing the LoRA or its strength reshoots the whole video.

### 4. Enter the trigger

If the LoRA has a trigger word (shown in the «Models» list), without it in the prompt the LoRA may barely work. Enter it in the «Prompt for the model, as is» field. A writer's scene builds its prompt from fields: click «Write the prompt myself» in the inspector, and the built prompt moves into that field.

### 5. Give one scene its own LoRA

In the scene inspector, «Scene LoRA»: «Same as the video», «Own» (your own set and strength from the LoRAs of this scene's model, «Add LoRA…») or «No LoRA». This scene and the continuations after it are reshot; the rest come from the cache.

### 6. Change the video's model

«Model» in the shooting panel. The whole video is reshot; what the previous model shot stays in the cache — switch back and the video builds without reshooting. Under the list is what the new model can't do: WAN doesn't speak and shoots without sound, only H3 keeps faces from a photo (Ref2VA). The previous model's LoRAs stay in the list but have no effect — a yellow line «Some LoRAs are for another model».

*Scene length: H3 up to 15 s, LTX up to 10 s, WAN only 5 s. A scene longer than the limit comes out shorter; the inspector warns about it.*

### 7. Compare in the Lab

Copy the scene's prompt into the Lab, add the LoRA and click «Shoot on all models — compare»: the same prompt and seed on each model that has weights. The LoRA goes only to its own model; the others shoot without it.

> 💡 Find the strength in the Lab, not in the video: there one scene is reshot, while in the video a strength change reshoots them all. Keep the seed the same and change only the slider.

Next: [Quality, LoRA, music, output](Quality%2C-LoRA%2C-music%2C-output), [Video models](Video-models-%E2%80%94-H3%2C-LTX%2C-WAN), [Models and settings](Models-and-settings)
