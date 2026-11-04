*[Русский](%D0%9E%D1%82-%D0%B8%D0%B4%D0%B5%D0%B8-%D0%B4%D0%BE-%D1%80%D0%BE%D0%BB%D0%B8%D0%BA%D0%B0) · [Contents](Home)*

You write a couple of sentences — the Writer splits them into scenes (5 s each; 10 s each on LTX), code builds an English prompt for every scene, and the video model shoots the scenes in chains. Here is one idea all the way through, on H3.

### 1. Idea

> A young barista closes a cozy café late at night. Rain is falling outside; she switches off the lights and smiles at her reflection in the glass.

*30 seconds → 6 scenes. Delivery «Cinema», look «Live cinema», one hero.*

### 2. Scene 1 of 6 · new scene · 0:00–0:05

> The barista wipes the counter in the empty café; streetlights glow behind the wet window.

```
She wipes the wooden counter in slow circles.
She glances at the rain-streaked window.
She smiles softly to herself.
```

*The description is for you. The action lines are what will be on screen.*

### 3. The prompt for H3

*built by code, not by the Writer: every line comes from its own place. LTX and WAN get the same words as one paragraph, in their own order*

**Style** — *starts from «Look»; shared by the whole video*

```
Cinematic live-action film, warm tungsten light against cool blue rain, shallow depth of field, subtle film grain.
```

**Heroine** — *the hero card — word for word in every scene*

```
The heroine (the same person in every shot): a 27-year-old woman with a dark bob, olive skin, brown eyes and a small mole on her left cheek. Wearing a mustard apron over a white shirt.
```

**Place** — *on a new scene; a continuation stays in the same place*

```
Scene: a small cozy café at night, warm pendant lights, rain on the large front window.
```

**Camera** — *«Shot» and «Camera» in the inspector*

```
Camera: medium shot, slow push-in.
```

**Timeline** — *«Action lines», by the second*

```
Timeline:
[0s-2s] She wipes the wooden counter in slow circles.
[2s-4s] She glances at the rain-streaked window.
[4s-5s] She smiles softly to herself.
```

**Sound** — *«Music and sound» + the scene's sounds*

```
Audio: soft lo-fi piano. Rain tapping on the glass, a cloth squeaking on wood.
```

**Tail** — *always: keep the face, no text*

```
Keep her face, hair and outfit exactly the same. No text, subtitles, logos or watermarks.
```

### 4. Video

30 s — two chains of three scenes. Scene 1 is shot from text, scenes 2–3 continue it from its last frame, scene 4 opens a new chain, 5–6 continue it. In an H3 draft that is about 1.5 minutes per scene; then the join with sound and, if chosen, 1080p or 4K.
