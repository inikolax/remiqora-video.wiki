*Scenarios · [Русский](%D0%9F%D0%B5%D1%80%D0%B5%D1%81%D0%BD%D1%8F%D1%82%D1%8C-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D0%BE%D0%B5-%D0%B2%D0%B8%D0%B4%D0%B5%D0%BE) · [Contents](Home)*

A shot clip redone through a LoRA that reads the clip itself: remove the background, another angle, photorealism, larger, another hero. And a scene with a face from a photo and a voice from a sample.

5–10 minutes · a 5 s clip is redone in 1–1.5 min (RTX 4080) · LTX 2.5 or 2.3 with IC-LoRA, H3 with the Ref2VA LoRA, LTX 2.3 with ID-LoRA for the voice · you need a graph project with a shot scene

### 1. Put the LoRA into its folder

An IC-LoRA goes into the LoRA folder of its LTX version (LTX 2.3 also has `ltx\ic-loras`), a Ref2VA LoRA into the H3 LoRA folder. The folders are in «Models and settings». The node recognizes by itself that the LoRA reads a clip; how to run it comes from its profile.

*No profile means default settings; your own go into a &lt;name&gt;.v2v.json file next to the LoRA.*

### 2. Add «Video → video» to a scene

Open the graph from the list on the home screen. Select a shot Scene, click «Add» → «Video → video»: the node appears next to it, and the scene's «scene» goes into its «scene» input.

*Turn a storyboard into a graph: «Graph» → «Copy as a graph project». Shot scenes come from the cache.*

### 3. Choose the LoRA

In the node's panel, «LoRA», «Choose…»: the groups «LTX 2.5 · IC-LoRA» (Alpha-Gen — remove the background, Restore, Deblur), «LTX 2.3 · IC-LoRA» (3DREAL — 3D render to photorealism, CrossView — another camera position, upscalers) and «H3 · Ref2VA» (Character-Swap — another hero from the picture in the «picture» input). Under the list: «Engine», «Result», «Length». A prompt if the LoRA asks for one; «LoRA strength», and on LTX also «Clip strength».

### 4. Make the clip

«Make up to here» shoots what the input needs and rebuilds the clip; a long one goes in pieces. When done, «Download MP4». Alpha-Gen has «For editing (MOV)» (ProRes 4444), «For the web (WebM)» and «Mask (MP4)». The «scene» output goes into a Join, a Montage or the next «Video → video».

*A regular player doesn't show transparency and plays the whole clip.*

### 5. Shoot a scene from a voice sample

The «LoRA» node → «Add LoRA…» → the group «From a sample — shot by their model» → ID-LoRA («voice · LTX 2.3»). Its output goes into the Scene's «LoRA» input. The hero's «Photo» goes into «start», a «Track» with 5–10 s of clean speech (a file or «Record voice») into the «voice» input. In the scene panel: «Voice from, s» and «Sample, s» (5 is best). Lines go into the Prompt's «Lines» section.

*Such a scene is shot by the LoRA's model (LTX 2.3), even if the graph shoots on another one.*

### 6. Take the voice from a shot scene

The «Scene sound» node: the «scene» of a shot Scene goes into its input, «Voice only — no music or noise (Demucs)», and the «track» output goes into the «voice» input of the next Scene with ID-LoRA. The hero speaks in one voice throughout the video.

*Separating the voice takes about a minute on the graphics card.*

### 7. Check the voice

«Shoot up to here». The scene panel shows a line: «Voice matches the sample» — from 0.6, «partly matches» — in between, «doesn't match» — below 0.4. Don't like it? «Another take».

*A sample with music and a short line lower the score.*

> 💡 **A clip in a scene.** IC-LoRA and Ref2VA can also go into a Scene — through the «LoRA» node, the «From a sample» group, with the clip in the «scene» input: the length and frame come from the clip, while takes and continuations work as for any scene. Such LoRAs don't go into regular scenes: there they give a flat picture.

> 💡 In the storyboard the voice is set on the hero: «Voice» in their card — a file, a recording or «From a scene…». LTX 2.3 scenes where only that hero speaks are shot with ID-LoRA.

Next: [Graph nodes](Graph-nodes) · [A graph from a template](A-graph-from-a-template) · [LoRA](Your-own-LoRA-and-another-model)
