# rifle-viewer

Self-contained 3D viewer for the sci-fi rifle v5. `index.html` is a single 3.1 MB file: every model is embedded and three.js is inlined, so it also works offline (open it from disk).

Models (switcher at the top):

- Low-poly fused: 4,709 triangles, 2,353 vertices, 1 mesh
- High-poly assembled: 107 parts, 42,316 triangles, 29,353 vertices
- High-poly fully exploded: the same parts in the exploded layout
- High-poly animated explode: 181 frames at 24 fps, played with the three.js AnimationMixer, with play/pause and a scrub slider

Modes: Shaded, Wireframe (black on white), X-ray, Buried faces, plus a slicing plane. Orientation is muzzle right, grip down, optic up.

Notes: high-poly vertices are stored at 12 bits per axis inside each part's bounding box (max error about 0.05 mm). Colours are a charcoal rendition of the black body with the emissive blue and cyan accents; textures are not shown. The Stage_Floor ground plane is left out.

## FPV mode (v6)

`fpv.html` (link at the top of the main viewer) shows the v6 sci-fi rifle without a scope in first person. Fixed camera with an FOV slider, the gun parented to the camera with position and pitch/yaw/roll sliders and number inputs (drag to rotate, shift or right-drag to move, wheel for forward/back, touch supported), a red aim line along the bore, a center crosshair, a live readout, Copy values and Reset. Defaults match the Portal-style still (CAM_FPV_Portal).

The model is the GLB as base64 text in four parts, `glb/rifle_v6_scifi_noscope.glb.b64.part0` to `part3` (it was pushed through a text-only API with a size limit). To get the binary: `cat glb/rifle_v6_scifi_noscope.glb.b64.part* | base64 -d > rifle_v6_scifi_noscope.glb`.
