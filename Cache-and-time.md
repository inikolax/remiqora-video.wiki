*Shooting and video · [Русский](%D0%9A%D1%8D%D1%88-%D0%B8-%D0%B2%D1%80%D0%B5%D0%BC%D1%8F) · [Contents](Home)*

Each shot scene is kept in `projects/<video>/scenes` under a key made of everything that defines it: the prompt (the one the model will get), seed, size, length, model, LoRA, the start and last frame, the photo for Ref2VA, the voice sample, the piece of the track with «Shoot to the track». If nothing changed, the scene comes from the cache instantly.

#### Reshot

An edited scene and the continuations after it (their start frame is now different). The whole video, when you change the model, quality, frame, LoRA, Ref2VA, style or the hero’s look.

#### Not reshot

Music and output (1080p, 4K, HDR10, 48 fps): only mixing and processing, seconds. Except with «Shoot to the track»: there, editing the track reshoots the scenes.

#### Time estimate

From the latest shoots on this machine, counting the cache, model loading, the join, music and output.
