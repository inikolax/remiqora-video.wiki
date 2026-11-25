*Getting started · [Русский](%D0%A8%D0%B0%D0%BF%D0%BA%D0%B0-%D0%B8-%D1%81%D1%82%D1%80%D0%BE%D0%BA%D0%B0-%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D1%8F) · [Contents](Home)*

#### Steps

Idea, Storyboard, Video, Montage. Storyboard opens once a video is chosen; Video and Montage once the storyboard is written. On the graph and in the Lab, the screen's name stands in place of the steps.

#### Writer

The model that writes the storyboard and describes photos is chosen on the «Settings» page → «Writer»; there is no picker in the header. Its name and state are shown in the footer («Writer» and the model name), and a click opens the same settings. The list has every GGUF from the writer's folders (LM Studio's downloads folder and `models\llm`) — a model downloaded in LM Studio shows up by itself. «sees photos» means the model can describe a hero from a picture. The choice is shared by every browser: the server keeps it, not the page.

#### What the GPU is doing

The bar under the header: who is working (the video model — a purple dot, the Writer — a green one), which scene and step, the percentage and how much is left. A click opens the details: the job, the queue, «Stop» and memory. When the GPU is free, «Unload model» is there too — it frees video memory for other programs; the next shoot loads the model again.

#### RAM and VRAM

Memory in use. The «RAM» bar turns yellow from 80 % and red from 92 %. The «VRAM» bar is split by owner, each in its own color: «Video model», the Writer, Remiqora Video itself, other programs.

#### Models, Lab, Help

Weights and folders, one scene by hand, and the help window: screens, the queue, a quick start. If the window is narrower than 1500 pixels, only the icons show (gear, flask, question mark), the name in a tooltip; that way the header fits on one line. On a phone the header scrolls up with the page. Every screen has its own help window — the «Help» button next to the title; this page is the full reference, the «Full help» button in that window.

#### Side panel

On the «Storyboard» and «Video» screens and on the graph, the panel with the fields can be moved, as in the Remiqora DAW: drag the six-dot handle at the top of the panel — the places «Left», «Right» and «Window here» appear; a click on the handle opens the same menu. A docked panel gets wider or narrower when you drag its edge (or click the edge and press <kbd>←</kbd> <kbd>→</kbd>; a double click restores the default width). A window moves by its handle and resizes by its lower right corner; the cross puts it back on the right. Place and size are remembered for each screen in this browser. On a narrow screen the panel sits below the content, as before.
