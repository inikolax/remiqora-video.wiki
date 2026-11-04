*Shooting and video · [Русский](%D0%AD%D0%BA%D1%80%D0%B0%D0%BD-%D0%A0%D0%BE%D0%BB%D0%B8%D0%BA) · [Contents](Home)*

#### Player

![The film: the shot scenes, the output and the player](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/03-film.png)
*The film: the shot scenes, the output and the player*

While shooting, the latest finished scene; afterwards, the whole video. Click a scene below to watch it.

#### Scene strip

«from cache»; «87 s», how long it took to shoot; «step 5/8» with a percentage; «waiting for frame», a continuation waits for the previous scene; «postponed», after a stop.

#### Stop after the current scene

The current scene finishes and is saved; the rest wait for the next run.

#### Stop now

Interrupts the shoot; the current scene is lost.

#### If the video worker dies

The local worker can die in the middle of a scene (it happens when it holds almost all the memory). The studio starts it again by itself and shoots that scene once more, and the shoot goes on. The same on a model swap: a worker that still holds over half the RAM after the unload is restarted instead of loading a second model beside it.

#### Download MP4, Open folder

The finished video (the name carries the format, e.g. `_4k_hdr_48fps`) and the project folder.

#### Stages

The list above the buttons: «Model and encoder» (starting, loading or «in memory»), «Scenes 1–N» with the count shot, «Join and sound» (or «Join from the montage»), «Music: …» if there is a track, and the output if it isn’t «as shot».

#### Main button

Depending on the situation: «Shoot video», «Shoot what changed» (some scenes are already shot), «Build from the montage» (the montage changed), «Remix the music», «Rebuild: …» (the output changed) or «All shot». Under the label: the quality and the time estimate.

#### Montage

A button next to «Open folder»: trim scenes, reorder, transitions, sounds, and build again (the «Montage» section).

#### Shoot final, Shoot draft

The same scenes with the same seeds in a different quality; the size differs per model and is in the button’s tooltip (on H3 the final is 1344×768). Next to it, the time estimate.
