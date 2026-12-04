# rifle-viewer

Public 3D viewer for Phronesis space tools, published at https://phronesis-space.github.io/rifle-viewer/.

The main page title is **Phronesis space tools 3D viewer**. The CR-10 rifle v7 is still the default model. Open a model directly with a URL query, for example [https://phronesis-space.github.io/rifle-viewer/?model=rover](https://phronesis-space.github.io/rifle-viewer/?model=rover).

## v7 rifle (default)

`index.html` loads `rifle_v7.glb` — the approved v7 textured model with the no-wear finish. The file is a Y-up glTF binary with embedded PBR textures on the main body (base color, OpenGL normals, roughness, metallic, and emissives). Orientation is muzzle right, grip down, optic up.

Modes: Shaded, Wireframe (black edges on white), X-ray. View presets: side, other side, top, bottom, muzzle, stock, three-quarter. The camera auto-fits each model's bounding box when you switch models.

## Lunar rover v2 (WIP)

Selectable from the model switcher, or at `?model=rover`. `lunar_rover_v2_wip.glb` is the enclosed lunar rover concept v2 (work in progress): a sealed pressurized hull, wraparound glass canopy, and a rear airlock built into the body. Y-up, wheels down, cabin upright, nose along +Z. The canopy and airlock windows use a transparent transmission material.

## v5b models

The earlier self-contained v5b viewer is at `v5.html` (also linked from the model switcher on the main page):

- Low-poly fused
- High-poly assembled
- High-poly fully exploded
- High-poly animated explode (181 frames at 24 fps)

Those models are packed inside `v5.html` and still run offline.

## FPV mode (v6)

`fpv.html` (link at the top of the main viewer) shows the v6 sci-fi rifle without a scope in first person. Fixed camera with an FOV slider, the gun parented to the camera with position and pitch/yaw/roll sliders and number inputs (drag to rotate, shift or right-drag to move, wheel for forward/back, touch supported), a red aim line along the bore, a center crosshair, a live readout, Copy values and Reset.

The model is the GLB as base64 text in four parts, `glb/rifle_v6_scifi_noscope.glb.b64.part0` to `part3`. To get the binary: `cat glb/rifle_v6_scifi_noscope.glb.b64.part* | base64 -d > rifle_v6_scifi_noscope.glb`.
