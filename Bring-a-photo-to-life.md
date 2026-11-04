*Scenarios · [Русский](%D0%9E%D0%B6%D0%B8%D0%B2%D0%B8%D1%82%D1%8C-%D1%84%D0%BE%D1%82%D0%BE) · [Contents](Home)*

A video that starts from your picture: the model brings the photo to life, and the writer continues the action from that moment. Works for a portrait, a landscape, an object.

Like a regular video; the writer takes 10 s longer, since it looks at the photo first. Any video model can animate a start frame. You need a writer that «sees pictures».

### 1. Pick a picture

A png, jpg or webp of the same shape as the video's frame. A photo of another shape is cropped at the edges around the center: a vertical phone shot in a 16:9 video loses its top and bottom, and the head may go out of frame.

### 2. Upload the photo on the home screen

The «Writer» way, the «Photo» field: drag the picture in or click. Choose «First frame» («bring the photo to life»): the video starts exactly from this picture. «Look only» is different: the writer describes the hero from the photo in words, and the photo doesn't get into the frame.

*If the shape doesn't match, there is a yellow line «Photo of another shape: edges will be cropped to …» and a button «Use 9:16» (or another frame closer to the photo).*

### 3. Write what happens next

In «Idea», what happens after this moment: «she turns toward the sea, the wind lifts her hair, she smiles». What is in the photo the writer sees by itself: the pose, the place, the light. «Who's in frame» as usual; with «No people» the photo is always the first frame.

### 4. Choose the model and click «Write the scenes»

Any model can animate a picture: H3 with a voice in the video's language, LTX faster, WAN without sound. The writer describes the photo and writes the first scene from it; then continuations and new scenes follow, as in any video.

*A writer without vision won't take the photo: «Model … doesn't see pictures» — choose another one in the header.*

### 5. Check the first scene

In the first scene's inspector, under «First frame»: «The scene will start from this photo» and the line «The writer sees: …». Changed the picture («Another photo»)? Click «Rewrite for the photo», otherwise the text drifts away from the photo and the face changes. «Remove» shoots the scene from the text only.

You can start any other new scene from a photo too: «Start from photo» or «From the hero's photo».

### 6. Keep the face further on

Scenes after the first start from the video's frames, and the face slowly drifts. On H3, check «Keep the face from the photo (Ref2VA)» in the hero card: new scenes match the face against your picture. LTX and WAN don't keep the face from a photo — only through words and the start frame.

*For Ref2VA a frontal portrait on an even background is best: the model pulls the surroundings from the picture too.*

### 7. One scene in the Lab

Lab: «Start frame» — drag a picture in, and set the frame to «as the frame» so it isn't cropped. The first line of the prompt is `Continue seamlessly from <Picture 1>.`, then the movement and the camera. «Describe the person» gives the look in English for the prompt.

### 8. No photo? Draw one

Graph: on the home screen «Graph» → «Choose a template» → «Picture → scene». The «Picture» node — Krea 2 draws from a prompt at the size of the video's frame, about 3.5 s; its «picture» output goes into the «start» input of a Scene. The «Bring a photo to life» template does the same with your own picture in the «Photo» node.

*The first picture after video takes about 10 s: the video model is unloaded. You need the Krea 2 weights.*

> 💡 The photo sets the first frame, the prompt sets what comes next. Don't describe another place or other clothes in the idea: the model will drift from the picture toward the text.

Next: [The «Idea» screen](Home-%E2%80%94-What-are-we-shooting) · [Scene inspector](Scene-panel) · [Your own hero](Your-own-hero-%E2%80%94-photo%2C-look%2C-voice) · [Graph nodes](Graph-nodes)
