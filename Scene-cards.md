*Storyboard · [Русский](%D0%9A%D0%B0%D1%80%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D1%81%D1%86%D0%B5%D0%BD) · [Contents](Home)*

#### How a card is built

![The storyboard: the hero's card, the timeline of chains and the scene cards](https://raw.githubusercontent.com/inikolax/remiqora-video/master/docs/screenshots/en/02-storyboard.png)
*The storyboard: the hero's card, the timeline of chains and the scene cards*

On top — the last frame with the scene's number and time (for a vertical video — as a square, with the face in frame), below it one line of tags, then what happens, the lines and, for a scene with its own prompt, the prompt itself in two lines — a click on the «Own prompt» heading expands it in full.

#### Improve

The Writer makes the scene more concrete and more visual, keeping the meaning.

#### Another version

A different action and angle that still fit the video.

#### Dragging

Drag a card by the dots on the left to change the order. The first scene always becomes a new scene.

#### Lock

The Writer doesn't touch a pinned scene: not by the buttons, not by «Rewrite unpinned», not by auto-fixing. Instead of «Improve» and «Another version», its card has «Unpin». A scene with its own prompt is never rewritten by the Writer at all and has no such buttons.

#### Tags

The first three: new or continuation («from frame 3» — from the last frame of scene 3), the shot type in a clip (singing, performance, insert), the scene's own model in its color, «from photo», take, LoRA. The rest are under «+2», named in the tooltip.

#### Translate to Russian

A button above the cards when the storyboard has scenes in English (clips from Remiqora). The Writer translates what happens and the prompt itself into Russian — for reading: the model still gets the original, nothing shot is reshot. The card shows the prompt in Russian, «Show original» shows what the model gets. Editing the prompt removes the translation.

#### Write prompt

A button on the card of a scene with its own prompt while the prompt is empty (an «Own prompts» storyboard): selects the scene and puts the cursor into the prompt field in the inspector.

#### Lines on the card

«Text changed — prompt still old» — you edited «What happens» but the English prompt is the same: press «Update prompt from text» in the inspector. A «check» remark — the «The «check» mark» section. «In the clip: frozen for 2.5 s» — the automatic check of the shot clip (below).

#### Frame on the card

The scene's last frame from the latest shoot. After an edit it may be stale until the scene is reshot.
