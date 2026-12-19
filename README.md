# 3D Viewer Starter Kit

One HTML file that shows any GLB model as an interactive 3D viewer.

## Use it
1. Put your model next to `viewer.html` as `model.glb`, or open `viewer.html?model=other.glb`.
   You can also drop a .glb on the page, or press "Open GLB".
2. Run a local server in the folder (models don't load from a double-clicked file):
   `python -m http.server 8000`, then open http://localhost:8000/viewer.html
3. Write the content for each part in the `<script id="content">` block,
   or in a separate file: `viewer.html?data=content.json`.

## Name the parts in Blender
The first word of a part's name chooses its layer:
`skin_`, `muscle_`, `bone_`, `organ_`, `vessel_`, `nerve_`, `brain_`, `lesion_`.
For example: `organ_stomach`, `bone_keel`, `lesion_footpad`. The Layers panel is built from these.

## What it does
- Rotate, zoom, Reset.
- Click a part: it is highlighted and a card opens with its title, text and source.
- `intensity` 0–3 (Annoying, Hurtful, Disabling, Excruciating) colours the part. The card gets a slider to change it.
  The colours are placeholders; change `LEVELS` at the top of the script to the client's palette.
- X-ray makes skin and muscles see-through.
- `pins`: labels that follow a part on screen.
- It plays the first animation in the file, if there is one.
- Phone layout: the card moves to the bottom, and Layers opens with its button.

## Prompts that work well with it
- "In viewer.html, add a part called brain_insula to the content with this text: …"
- "When a lesion is selected, also highlight brain parts listed in its `brain` field."
- "Add a Pain-Track chart to the card: segments of intensity over time from a `track` array."
- "Change LEVELS to these colours: …"
