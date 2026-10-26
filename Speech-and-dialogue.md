*Prompts · [Русский](%D0%A0%D0%B5%D1%87%D1%8C-%D0%B8-%D0%B4%D0%B8%D0%B0%D0%BB%D0%BE%D0%B3%D0%B8) · [Contents](Home)*

H3 and LTX can talk: voice, lip movement and sound are made together with the video. Speech comes out intelligible, Russian included (tested in the Lab on H3, LTX 2.5 and LTX 2.3). WAN doesn't talk: its spoken lines won't be heard. In the storyboard, lines are written under each character in the scene (inspector, «Lines»): code puts them into the timeline in the format below and adds the voices to the sound. «Suggest lines», in the same place, has the Writer propose them at the press of a button. In the Lab and in «Own prompt», you write the line right in the prompt.

#### How to write a line

In the timeline: who speaks, in what voice, in what language, and the words themselves in quotes — in the language they should be spoken in. In the sound line: that a voice is heard.

```
[1s-4s] She speaks in a calm, warm voice, in English: "I knew you'd come back."

Audio: her clear calm voice speaking English, quiet room tone, no music.
```

#### Line length

Normal speech is about 2–3 words per second. A 5-second scene holds a sentence of 6–10 words if you leave a second for a look and a pause; a 10 s scene, twice that. A sentence that's too long may get cut off or rushed — then split it across two scenes.

#### Voice

Describe how the voice sounds: low, hoarse, a whisper, fast, with a smile.

> **✗ Worse:** She says: "Hi."
>
> **✓ Better:** She whispers softly with a smile, in English: "Hi."

#### Two people talking

In turns, each line on its own timeline line. Name the speaker by a feature — `The man in the grey coat says…`, `The woman answers…` — so the lips move on the right person.

#### Voiceover

If a narrator speaks and the hero's lips must not move: `says in an off-screen voiceover: "…" while her lips remain completely closed.` This is what the MiniMax guide recommends; it hasn't been tested in Remiqora Video yet.

#### MiniMax format

In the official guide, a line is written with the speaker's number and the language: `The woman (S1) says: <d>[English] I knew it.</d>` You can try it in the Lab; the quotes format is tested here, this one isn't yet.

#### Voice across scenes

Every scene is shot separately, and in the next one the voice may sound different. The same voice description in every scene helps; how well the voice holds along a chain hasn't been tested yet.
