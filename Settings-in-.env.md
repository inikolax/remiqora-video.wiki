*Tools · [Русский](%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%B2-.env) · [Contents](Home)*

The `.env` file in the program folder (the sample is `.env.example`). All values have defaults for this machine. Paths and folders are easier to set on the «Settings» page: there they are saved to `data\settings.json` over `.env`, without a restart.

#### H3\_MODEL\_ROOTS

Folders with the weights of all worker models — H3, LTX, WAN, Krea (separated by ;): `diffusion_models`, `text_encoders`, `vae`, `loras`, `checkpoints`, `latent_upscale_models` are looked up in them. Default: `models` in the app's folder; the installer writes the folder chosen at install into `.env`. The name dates from when there was only one model.

#### COMFY\_DIR, COMFY\_PYTHON

Where the ComfyUI core and its Python are. By default, our own: `engine\ComfyUI` and `engine\.venv` (installed by `install.bat`: the core at a pinned commit, torch with CUDA 13, Demucs and Whisper for song lyrics); until they exist, from Comfy Desktop. There is no ComfyUI server and no port: all models are shot by our own process using the core as a library.

#### COMFY\_INPUT, COMFY\_OUTPUT

Working folders for frames and shot scenes.

#### WORKER\_LOG

The video model worker’s log, default `data\h3worker.log`.

#### H3\_UNET, H3\_CLIP, H3\_VAE, H3\_AUDIO\_VAE

File names of the H3 model, encoder and VAE.

#### H3\_TURBO\_LORA

The official H3 model's turbo LoRA: 8 steps without CFG. A model with the speed-up built in (TURBO in its name) shoots without it.

#### H3\_REF\_UNET, H3\_REF\_LORA, H3\_REF\_DIR

The Ref2VA model, its turbo LoRA and their folder.

#### LTX25\_…, LTX23\_…, WAN\_…, KREA\_…

Weight names of the other models: `LTX25_UNET`, `LTX25_CLIP`, `LTX25_VAE`, `LTX25_AUDIO_VAE`, `LTX25_UPSCALER`; `LTX23_CKPT`, `LTX23_CLIP`, `LTX23_LORA`, `LTX23_UPSCALER`; `WAN_UNET`, `WAN_CLIP`, `WAN_VAE`, `WAN_FAST_LORA`; `KREA_UNET`, `KREA_CLIP`, `KREA_VAE`. Looked up in the `H3_MODEL_ROOTS` folders; defaults are in `.env.example`.

#### LORA\_DIRS

Folders with LoRA for H3 (separated by ;), default `loras\h3` inside the models folder.

#### LTX23\_LORA\_DIRS, LTX25\_LORA\_DIRS, WAN\_LORA\_DIRS, KREA\_LORA\_DIRS

Each model’s own LoRA folders (separated by ;). Defaults: LTX 2.3 `models\loras\ltx23`, LTX 2.5 `models\loras\ltx25`, WAN and FastWan `models\loras\wan5b`, Krea `models\loras\krea2`.

#### LLAMA\_SERVER\_BIN, LLM\_DIRS, LLM\_MODEL, LLM\_PORT, LLM\_CTX

The Writer: llama-server, GGUF folders, the default model (gemma-4-E4B), the llama-server port (8191), context length (16384). llama-server is looked up in this order: the given path, `tools\llama`, the engine of an installed LM Studio. If Windows blocks it («Smart App Control»), you need a signed build; the easiest is to install LM Studio.

#### FFMPEG, FFPROBE, RTX\_VSR, RIFE\_BIN, RIFE\_MODEL

Joining and sound, RTX Video (1080p, 4K, HDR10), RIFE (48 fps) and its model, a folder next to the exe, default `rife-v4.6`.

#### LYRICS\_PYTHON, LYRICS\_MODEL

Song lyrics (Demucs + Whisper): the Python with them and the Whisper model (`large-v3`). Python is looked up in this order: the given one (default `tools\lyrics\.venv`), `engine\.venv` if it has Demucs, the old Remiqora’s environment.

#### HOST, PORT

The program’s address and port: `127.0.0.1` and 8810.
