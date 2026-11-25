*Tools · [Русский](%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%E2%80%94-%D0%BE%D0%B1%D1%89%D0%B8%D0%B5) · [Contents](Home)*

The «Settings» page in the header (the gear). What is shared by the whole app; one model's parameters are on its model card. Everything is saved at once.

#### Fast attention

Turns on Comfy Kitchen int8 attention in the local engine. What to know:

- It acts on every local model: H3, LTX, WAN, Krea, FLUX.2.
- Speed (measured 2026-11-08): H3 ~23 % faster (74→57 s per scene), WAN 5B ~12 %; LTX 2.5, LTX 2.3, Krea 2 and FLUX.2 — no difference.
- With the same seed the details differ from the normal mode.
- The engine restarts at the next shoot.
- Not applied in the cloud or on your own server.

#### Own ComfyUI arguments

Extra arguments for starting the engine. Set by the COMFY\_ARGS variable in .env, only shown on the page.

#### Tools

Paths to the ComfyUI core, its Python, llama-server, ffmpeg, ffprobe, RIFE, RTX Video and the Ref2VA folder; each shows whether it was found. «Choose…» opens a Windows dialog, «As in .env» restores the value from .env or the default. A new core or Python is picked up from the next shoot.

#### Folders

The folders with the H3 weights, each model's LoRA and the writer's models. The same lists are on the model cards: they are the same settings.

#### Default model

The writer's model for all jobs. The list is the GGUF files from the writer's folders; download a new one under «Settings» → «Writer».

#### Context

How many tokens the writer keeps in memory. More means longer ideas and more memory.

#### Text language

The language you write ideas and read scenes in. The writer writes the texts in it, the translator translates from it.

#### Interface language

Russian or English for buttons and hints. The same as RU | EN next to «Help»; kept in this browser.
