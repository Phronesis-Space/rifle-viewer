# rifle-viewer

Self-contained 3D viewer for the sci-fi rifle v5. `index.html` is a single 3.1 MB file: every model is embedded and three.js is inlined, so it also works offline (open it from disk).

Models (switcher at the top):

- Low-poly fused: 4,709 triangles, 2,353 vertices, 1 mesh
- High-poly assembled: 107 parts, 42,316 triangles, 29,353 vertices
- High-poly fully exploded: the same parts in the exploded layout
- High-poly animated explode: 181 frames at 24 fps, played with the three.js AnimationMixer, with play/pause and a scrub slider

Modes: Shaded, Wireframe (black on white), X-ray, Buried faces, plus a slicing plane. Orientation is muzzle right, grip down, optic up.

Notes: high-poly vertices are stored at 12 bits per axis inside each part's bounding box (max error about 0.05 mm). Colours are a charcoal rendition of the black body with the emissive blue and cyan accents; textures are not shown. The Stage_Floor ground plane is left out.
