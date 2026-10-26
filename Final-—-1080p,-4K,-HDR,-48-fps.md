*Scenarios · [Русский](%D0%A4%D0%B8%D0%BD%D0%B0%D0%BB-%E2%80%94-1080p%2C-4K%2C-HDR%2C-48-%D0%BA-%C2%B7-%D1%81) · [Contents](Home)*

From a checked draft to a finished video: larger and sharper, upscaled to 1080p or 4K, optionally with HDR10, 48 frames per second and your own track.

![The film: the shot scenes, the output and the player](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/03-film.png)
*The film: the shot scenes, the output and the player*

An H3 final takes about 4.5 min per 5 s scene, LTX about a minute; upscaling takes 10–15 s per 30 s of video. You need a shot draft; for the output, RTX Video and RIFE in «Tools».

### 1. Polish the draft

Open the video from the list on the home screen and fix scenes while shooting is cheap. Shot scenes sit in the cache: an edit reshoots only that scene and the continuations after it.

### 2. Choose the output

On the storyboard, in the panel on the right, «Output»: «As shot» — no upscaling, «1080p» or «4K» — NVIDIA RTX Video after joining. «HDR10» (RTX TrueHDR) is available only with 1080p or 4K. «48 frames per second» — RIFE draws a frame between every two, without blending at the cuts between new scenes.

*The output doesn't reshoot scenes: the button becomes «Rebuild: …».*

### 3. Add your own track

«Own track for the whole video» — an mp3, wav, m4a, flac or ogg laid as one track after joining. Sliders: «Track volume», «Scene sound», «Start track at», «Fade out at the end»; after an edit, «Remix the music» takes seconds.

Two checkboxes reshoot scenes: «Scenes without music, sounds only» (changes the prompts) and, on LTX 2.3, «Shoot to the track — a clip, heroes sing».

### 4. Shoot the final

On the «Video» screen click «Shoot final» — the time estimate is next to it, the size is in the button's tooltip. Or on the storyboard, «Quality» → «Final» and «Shoot video». The seeds are the same, so the scenes are the same, only sharper: H3 at 1344×768, LTX and WAN at 1280×704.

*The size is part of the cache key, so the final shoots all scenes again. The draft stays in the cache: «Shoot draft» brings it back without shooting.*

### 5. Watch the stages

On the right, a list: «Model and encoder», «Scenes 1–N» with a count, «Joining and sound», «Music: …» if there is a track, and the output. «Stop after the current scene» finishes and saves it; «Stop now» loses the current scene.

### 6. Take the file

«Download MP4» gives the video named after its title with the output suffix: `…_4k_hdr_48fps.mp4`. «Open folder» opens the project folder: the draft and the final sit side by side, `video_draft` and `video_final`, the upscaled ones with the same suffix.

*If upscaling fails, the video without it is still ready — the reason is in the yellow line.*

> 💡 These don't reshoot scenes: the track and its levels («Remix the music» on the «Video» screen), the output («Rebuild: …»), the montage («Build from the montage»). These reshoot: quality, model, frame, the video's LoRA, style and hero — the whole video; a scene edit — that scene and its continuations.

> 💡 Watch HDR10 on an HDR screen: on a regular one it looks washed out.

Next: [Quality, LoRA, music, output](Quality%2C-LoRA%2C-music%2C-output) · [The «Video» screen](The-Video-screen) · [Montage](Montage-and-export-to-DaVinci-Resolve)
