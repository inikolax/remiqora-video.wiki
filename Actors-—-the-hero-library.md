*Graph · [Русский](%D0%90%D0%BA%D1%82%D1%91%D1%80%D1%8B-%E2%80%94-%D0%B1%D0%B8%D0%B1%D0%BB%D0%B8%D0%BE%D1%82%D0%B5%D0%BA%D0%B0-%D0%B3%D0%B5%D1%80%D0%BE%D0%B5%D0%B2) · [Contents](Home)*

An actor is a hero saved outside any project (the `data\actors` folder), so it stays the same person in every video and every episode. It works in the panel of a «Hero» node.

#### From the library

The button in the «Hero» node's panel opens the list of actors with their faces. The chosen actor gives the node:

- the look and the outfit (the English text goes into the prompts, the Russian one into the card);
- the hero's picture — the sheet's face, by which Ref2VA holds the face in scenes;
- the kind: a person, an animal, a robot or a creature.

The node's own fields are not used meanwhile. «Remove the actor» brings them back. If the actor was deleted from the library, the node works from its own fields and says so.

#### To the library

Saves the node's hero as an actor: the look, the outfit, the kind, the voice description and the photo (a copy). The name is the node's title, or the studio asks for one. Afterwards the actor can be picked in any project with «From the library».

#### The sheet

«Draw the sheet» makes two panels on black:

- **Face** — a close-up (512×512);
- **Full body** — front, side and back views (1024×512), in the actor's outfit.

FLUX.2 Klein draws them from the actor's photo. With no photo, Krea 2 first draws a figure from the look, and it becomes the actor's photo. The drawing goes through the studio's queue like other pictures; the panel shows how many seconds it has run.

#### Photo

The «Photo» button uploads your own photo of the actor. The sheet is drawn from it afterwards: redraw the sheet after changing the photo.

#### Tries

The «Tries» button tries the actor in other looks:

- pick up to four looks: the face is redrawn in each, twice;
- a click on a try makes it the actor's look and redraws the sheet in it (the studio asks first);
- «Clear the tries» removes them all.
