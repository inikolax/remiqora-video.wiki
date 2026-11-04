*Idea · [Русский](%D0%A1%D0%B4%D0%B5%D0%BB%D0%B0%D1%82%D1%8C-%D1%80%D0%BE%D0%BB%D0%B8%D0%BA) · [Contents](Home)*

The button under the «What are we shooting?» box: a finished video in one click. The same steps as on the storyboard, only the studio goes through them by itself and decides where the storyboard asks you — or, with «Ask me», stops twice and waits for you. The result is an ordinary project: change anything in it and shoot again afterwards.

#### The stage bar

One for every way: **Words → Script → Hero → Places → Frames → Shooting → Montage** (for a story «Words» is your idea, done at once). It is on the video's card in the gallery, above the storyboard and on the «Video» screen: the stage, how much is done, the time left, «Stop» and «Open and fix» — stop the autopilot and open the stage's place (the hero's tab, the places, the scenes) to fix it by hand; «Continue» goes on later.

#### A story from text

The idea as on the «Idea» screen; then one job: **the script** (as «Write the scenes») → **the hero** (a portrait of every hero; with a photo — three tries from it, the likest approved) → **the places** → **the scenes' frames** → **shooting and assembly** (final, face checks and retakes, 1080p). With no people in the shot the hero and frames stages are skipped.

#### Song → clip

Drop a song, a hero's photo and a line about the idea or mood if you like, pick the delivery and the look (by default «Writer decides» — it picks by the song), the frame and the length and press «Make the video». Then one GPU job: **the song's words** (Demucs + Whisper, unless recognised already) → **the script** (scenes on the bars, the treatment, the hero, every scene) → **the hero** → **the places** → **the scenes' frames** → **shooting and assembly** (final, checks and retakes, the song, 1080p). The singing scenes push in (a close-up) or orbit (medium) instead of a handheld camera; the Writer is asked for a share of scenes without a face by the delivery (half for «Music video») and the singing in at least two places. After the shooting the faces are audited: a scene whose face is less than 0.3 like the portrait (SFace, the median of five frames) is shot again with another seed, up to two rounds; the likest take goes into the video, the others stay the scene's takes. The project opens by itself once the script is there; one bar above the storyboard shows the stage and the time left. You can close the page — the work goes on in the server. In parts — in the graph: the «Song → clip» template (the «Song» and «Clip writer» nodes, the same stages, the scenes on the bars as ordinary nodes).

> **✗ Worse:** A half-page idea listing every scene.
>
> **✓ Better:** «a night city in the rain, sad and beautiful» — the Writer invents the rest along the song's parts.

#### Hero's photo

With a photo the Writer describes the look from it, and FLUX.2 Klein draws three portrait tries of that person in the clip's style; the likest is approved (face likeness by SFace) when one is close enough, otherwise the photo itself stays the portrait. Without a photo the Writer invents the hero and Krea 2 draws tries until one has exactly one face — that one is approved; if every try shows two (Krea at times draws a close-up and the whole figure side by side), the first is cut to its biggest face: a portrait with two faces would put her twice into the frames. All tries stay on the hero's tab, you can approve another.

#### Length

**Whole song** or **Best minute** — about a minute holding the first chorus (found by the repeated lines; without words — before the first loud part). A song up to 75 s is taken whole. **Own piece** — the song's wave, as in «Clip»: a click moves the piece to the nearest bar, its edges drag on the bars (not shorter than 4 s), the chips — 30 s, 45 s, 1 min or 1.5 min; the piece is shared with «Clip».

#### Model

The same as in «Clip», and the choice is shared: LTX 2.3 by default — it shoots to the track and moves the lips to the voice. Quality — final, output — 1080p.

#### Ask me

The switch under the «What are we shooting?» box (on by default). Two stops, each waits a minute — a countdown on the bar; no answer — the autopilot goes on by itself, as with «Decide yourself». The server holds the wait: the page can be closed, and after a restart of the studio «Continue» asks again (the hero's tries are not drawn anew).<br>**Pick the hero** — three portrait tries; with a photo each has its face match with the photo (SFace, in per cent). The one marked «I'll take this one» is what the autopilot would take itself. A click on a try approves it; «Ask for other candidates» draws three new ones.<br>**Trial scene** — after the frames one scene (the first singing one, else the first with the hero) is shot as the whole video will be: the same quality, the same seed — the full shooting takes it from the cache. «Next» — shoot the rest. «Change the look» opens the looks' panel, and the countdown waits while it is open; «Done — shoot the trial again» rebuilds the style, redraws the frames and shoots the trial again — no 40 minutes of shooting spent in the wrong look.

#### Decide yourself

No stops: the autopilot picks the hero and everything else itself, you see the finished video.

#### The writer's thinking

While the Writer writes, its thinking is shown right in the studio: on the home's stage bar, on the storyboard and on the writer node in the graph. It is one calm card: «The writer is thinking…», the steps (Script, Delivery and look, Places, Lines, Photo, Translation, Look), how much is done and «~… left». The model's thoughts are in English. Afterwards «Thought for 12 s» stays; «Hide the thinking» and «Show the thinking» fold and open the text. An answer from the cache shows the saved thinking, and a model that answers without it says «The model answers without thinking».

#### Stop and Continue

«Stop» on the bar breaks the job at any stage; what is done stays in the project. If a stage fails, the bar says which and why and offers «Continue» — the work goes on from that stage (after a restart of the studio too). While shooting, «Stop after the current scene» on the «Video» screen works as well.
