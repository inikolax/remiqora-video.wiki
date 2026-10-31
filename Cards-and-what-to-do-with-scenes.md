*Storyboard · [Русский](%D0%9A%D0%B0%D1%80%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%B8-%D0%B4%D0%B5%D0%B9%D1%81%D1%82%D0%B2%D0%B8%D1%8F-%D1%81%D0%BE-%D1%81%D1%86%D0%B5%D0%BD%D0%B0%D0%BC%D0%B8) · [Contents](Home)*

#### How a card is built

![The storyboard: the hero's card, the timeline of chains and the scene cards](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/02-storyboard.png)
*The storyboard: the hero's card, the timeline of chains and the scene cards*

The scene's frame — the last one of the latest shoot; a scene not shot yet shows its first frame tagged «start» if it has one, otherwise hatching. The «reshoot» tag — the scene changed after it was shot: you see the old frame, and it is shot again next time. Its number and length, under it two lines of what happens and who wrote them: «you» or «writer». ▶ in the middle of a shot card plays the chosen take right there, with sound; a click on the video pauses it. ⤢ in the card’s corner or Space opens the scene big in a window: the take with sound or the frame, «Take / First frame», ← → to the scenes beside it, «In detail» — the whole page, Esc closes it. The «faces not fixed» tag — the scene has its faces fixed after the shot, but the take came from «Another take»: you see and play the take itself, «Shoot the video» fixes the faces. A lock — the scene is pinned, a yellow dot — a remark. A click selects the scene, Ctrl adds it to the selected ones, Shift picks a run from the selected one; a double click or Enter opens «Scene in detail», ← → the scene next to it, Esc drops several picked ones.

#### Several scenes

More than one picked (Ctrl, Shift or a click on an episode's margin) — a shared panel on the right: length, camera and model for all, «Improve» and «Another version» for all, pin, delete.

#### Improve

On «Scene in detail» and in the shared panel of several scenes: the Writer makes the scene more concrete and more visual, keeping the meaning.

#### Cuts inside the scene

A checkbox on the scene panel's «Scene» tab (when it has 2–3 actions): each action a shot of its own with a hard cut, wide → medium → close-up, starting from the scene’s framing. H3 makes the cut itself from the shot markup in the prompt; in 5 s you usually get one cut and a push-in for the rest, in 10–15 s scenes more. H3 only, and only without spoken lines. The scene is shot again; the clip check doesn’t count such a cut as a fault.

#### Branch

A button on the «Shooting» tab, next to the title: a copy of the video to try another take, model or edit without losing this one. The shot scenes come as they are — nothing shot again, nearly no disk space; the built video doesn’t. Under the branch’s title: where it came from and what differs — which scenes, settings, its own montage.

#### Graph for ComfyUI

A folded block on the scene panel's «Shooting» tab: the graph a new shot sends to the worker, without shooting. For debugging recipes: which nodes, which input files and from where, the scene’s key, «Copy JSON».

#### Another version

In the same places: a different action and angle that still fit the video.

#### Update the story from this scene

On the scene panel's «Frame» tab, the «Story» block. You changed a scene: say the heroine now walks away, while later in the storyboard they embrace. The Writer reads the whole video, names the scenes that no longer agree with this one (people, place, an object, what came before or after) with a reason for each, and rewrites only them: at most 6, locked scenes and scenes with your own prompt are left alone. The rewritten ones get a «from scene N» tag (the reason in its tooltip) and will be shot again. «Put them back» restores their texts. The heroes’ spoken lines don’t change: check them yourself. About 30 s.

#### Dragging

In the «Script»: drag a scene's line to another place to change the order. The first scene always becomes a new one.

#### Lock

The Writer doesn't touch a pinned scene: not by the buttons, not by «Rewrite unpinned», not by auto-fixing. «Pin» is at the bottom of the scene panel; a pinned scene's card shows a lock. A scene with its own prompt is never rewritten by the Writer at all.

#### Translate to Russian

A button in the «Script» when the storyboard has scenes in English (clips from Remiqora). The Writer translates what happens and the prompt itself into Russian — for reading: the model still gets the original, nothing shot is reshot. The scene panel shows the prompt in Russian, «Show original» shows what the model gets. Editing the prompt removes the translation.

#### Notes in the panel

«Text changed — prompt still old» — you edited «What happens» but the English prompt is the same: press «Update prompt from text» under it. A «check» remark — the «The «check» mark» section. «In the clip: frozen for 2.5 s» — the automatic check of the shot clip (below).

#### Frame on the card

The scene's last frame from the latest shoot. After an edit it may be stale until the scene is reshot.
