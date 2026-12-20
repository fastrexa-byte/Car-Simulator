# Indonesian Car Modification Simulator V3.1 – GLB/GLTF Integration Prep

This package prepares the existing V3.0.1 project to load optional external vehicle models.

## What changed
- Added Three.js `GLTFLoader` from the same Three.js 0.170.0 CDN version.
- Added a path map for the five vehicle models.
- The page checks whether a model file exists before loading it.
- If no GLB is present, the current procedural preview remains visible (no blank canvas).
- Loaded models are auto-scaled and centered as a first-pass normalization.
- Named body-paint and glass meshes can receive the current paint/glass color.

## Important: no vehicle model files are included yet
The `assets/cars/*/model.glb` folders are intentionally empty. The user must download the chosen model from its creator page and place it at the exact path below. Do not rename a file to `.glb` unless it really is a GLB file.

| Vehicle | Required path |
|---|---|
| Toyota Avanza | `assets/cars/toyota-avanza/model.glb` |
| Toyota Innova Zenix | `assets/cars/toyota-innova-zenix/model.glb` |
| Honda Brio | `assets/cars/honda-brio/model.glb` |
| Honda Civic | `assets/cars/honda-civic/model.glb` |
| Mitsubishi Xpander | `assets/cars/mitsubishi-xpander/model.glb` |

For `.gltf` files with external texture files, preserve the complete folder structure and update the asset path in `index.html` to the `.gltf` file. A self-contained `.glb` is preferred for GitHub Pages.

## Asset naming contract for modular customization
For true independent component replacement, the source model should have separate meshes/objects. Ask the creator or prepare the model in Blender with names such as:

- `BODY_PAINT` – exterior paintable body panels
- `GLASS` – windows
- `WHEEL_FL`, `WHEEL_FR`, `WHEEL_RL`, `WHEEL_RR` – tires/wheel assemblies
- `RIM_FL`, `RIM_FR`, `RIM_RL`, `RIM_RR` – rims
- `BRAKE_FL`, `BRAKE_FR`, `BRAKE_RL`, `BRAKE_RR` – brake discs/calipers
- `HEADLIGHT_L`, `HEADLIGHT_R`, `TAILLIGHT_L`, `TAILLIGHT_R`
- `GRILLE`, `FRONT_BUMPER`, `REAR_BUMPER`
- `SPOILER`, `FENDER_FL`, `FENDER_FR`, `FENDER_RL`, `FENDER_RR`
- `MIRROR_L`, `MIRROR_R`

The current loader only auto-applies paint/glass materials when node or material names contain `body`/`paint` or `glass`/`window`/`windshield`. The naming list above is the target contract for the next component-swap implementation; it does not mean all part swapping is implemented in this prep release.

## Suggested asset candidates and licensing notes
Check the model page and download dialog at the time of download. Save a screenshot or copy of the license and attribution text with the asset. The model being free to download does not automatically mean it is CC0.

1. Toyota Avanza G – Sketchfab, creator SLEEPWELLZZ. The page identifies CC Attribution (CC BY). Description says Avanza G for Malaysia/Indonesia and notes the model has a keyframe because it was bugged. Inspect animation/mesh quality and confirm it is the correct generation before using.
   https://sketchfab.com/3d-models/toyota-avanza-g-75f9e6c625814999823f7742c6551eff
2. Toyota Kijang Innova Zenix 2023 (highpoly) – Sketchfab, creator 3DShowroom. Search listing identifies CC Attribution (CC BY), high-poly, approx. 871.8k triangles. Check performance and whether parts are separate before use.
   https://sketchfab.com/3d-models/toyota-kijang-innova-zenix-2023-highpoly-c8e1bbc9292b4e198dba839c32f02fa9
3. Honda Civic 2022 – Sketchfab, creator Ricy. Search listing identifies CC Attribution (CC BY), approx. 63.3k triangles; creator notes it is an older model made soon after the car reveal with limited resources. Inspect visual accuracy.
   https://sketchfab.com/3d-models/honda-civic-2022-free-download-d5ca29a5d2f341b691118ffb5560b19b
4. Mitsubishi Xpander 2020 – Sketchfab, creator ymp889. Page identifies CC Attribution (CC BY), approx. 206.2k triangles. This is the 2020 model, not the agreed 2022 facelift; treat only as a temporary candidate, not a final match.
   https://sketchfab.com/3d-models/mitsubishi-xpander-2020-b74c5df4815b45afbf550330ba10ff5b
5. Honda Brio Satya E 2023 – Sketchfab model ID 055091647927406fab64261b6cd3b9ac appears in search, but the page's license was not independently confirmed in this preparation. Do not use until the creator page/download dialog confirms a compatible license and downloadable file.
   https://sketchfab.com/models/055091647927406fab64261b6cd3b9ac

Sketchfab's license guide explains CC0, CC BY, CC BY-NC, CC BY-ND and CC BY-SA. For this project, prefer CC0 or CC BY. Avoid NC if the game may later be monetized; avoid ND because modification is needed. For SA, review the share-alike obligations before integrating.
https://www.sketchfab.com/blogs/community/refine-downloadable-model-searches-with-new-license-filters/

## Attribution record
Before committing a downloaded model to a public GitHub repository, fill `ASSET_CREDITS.md` with creator, model page URL, exact license, download date, and any required attribution text. Keep the original license/readme file if supplied by the creator.

## GitHub Pages deployment
1. Replace root `index.html` with this package's `index.html`.
2. Upload the `assets` folder (including the empty folders/manifest) to repository root.
3. Add each downloaded `model.glb` to its matching path above.
4. Commit and wait for Pages deployment.
5. Test on desktop first if a model is high-poly; then test on mobile.

The app requires internet access for Three.js CDN. GitHub Pages paths are case-sensitive.
