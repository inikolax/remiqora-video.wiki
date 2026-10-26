*Prompts · [Русский](%D0%97%D0%B2%D1%83%D0%BA%D0%B8-%D0%B8-%D0%BC%D1%83%D0%B7%D1%8B%D0%BA%D0%B0) · [Contents](Home)*

H3 and LTX make the sound in the same pass as the picture, so the sound matches the action (WAN shoots without sound): a step with its thud, an explosion with its flash. Sound is set in two places: in a timeline line — for an event; in the `Audio:` line — for the whole scene. Full examples are in «Presets».

#### Event sound

Write it in the same timeline line as the event itself — that way it sounds at the right second.

```
[2s-3s] The glass slips from her hand and shatters on the stone floor with a sharp crash.
```

#### Scene background

The `Audio:` line: place, weather, small sounds, 1–3 phrases. `Audio: steady rain on the roof, distant thunder, a dog barking far away.`

#### Loud events

An explosion, thunder, a blow — name the strength and character of the sound: `deafening boom`, `low rumble`, `sharp crack`, `metallic clang`, `crackling fire`.

> **✗ Worse:** There is an explosion.
>
> **✓ Better:** A fireball hits the castle wall and explodes with a deafening boom; stones and sparks fly.

#### Background score

Only the viewer hears it. Describe the instruments, the tempo and how the volume changes, not the mood.

> **✗ Worse:** Audio: sad music.
>
> **✓ Better:** Audio: a slow solo cello with soft piano chords, growing quieter toward the end.

#### Music in the shot

The characters hear it: a street musician, a radio, an orchestra. Write it as a timeline event, with its source: `[0s-5s] A street musician plays a fast flamenco melody on an acoustic guitar.` The sound line then says `no background score`, so the model doesn't add a score on top.

#### No music

`Audio: no music, only …` and list the sounds. Needed if you'll lay your own track over the video later.

#### Quiet scene

Describe the silence with sounds: `quiet room tone, only her soft breathing and a clock ticking`.

#### Music across scenes

Every scene composes its own music, so the melody changes from scene to scene. One piece of music for the whole video is your own track in the storyboard (the «Quality, LoRA, music, output» section), with «No music in scenes» for the scenes.
