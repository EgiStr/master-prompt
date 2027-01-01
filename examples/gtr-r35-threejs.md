> Output of `/master-prompt built me nissan gtr r35 realistic 3d in three js`. Two parts were edited by hand afterwards: the compression command in step 8, tested on the three.js sample Ferrari, and the note on available models.

# Master prompt: realistic Nissan GT-R R35 in three.js

## 1. What you want

You want a web page that shows a Nissan GT-R R35 in 3D that looks like a real car. You can rotate around it with the mouse, and the paint, glass and chrome look like a photo.

"Built" could mean two things:
- **A 3D viewer you can orbit around.** I'm assuming this one.
- **A car you can drive.** That's a much bigger job, so I left it out.

The biggest decision is how the car gets made. A coding agent cannot shape a car this realistic out of code (boxes and cylinders). Professionals start from a ready-made, licensed 3D model file of the car. All the realism work then goes into lighting, materials, shadows and color.

## 2. Who runs it

- **Who:** a coding agent (for example Claude Code).
- **What it makes:** a plain HTML page plus a JavaScript module that loads three.js through an import map.
- **Where it runs:** a desktop browser.
- **Your folder** is empty, so the prompt starts from nothing.

## 3. Dictionary

| You said | Expert term | Plain meaning | What it changes | Source |
|---|---|---|---|---|
| "built me" | **Asset-based pipeline (glTF/GLB model)** | Download a finished 3D car file and load it. Don't build the car shape in code. | This decides whether it looks real or like a toy. | [three.js car example](https://github.com/mrdoob/three.js/blob/dev/examples/webgl_materials_car.html) |
| "realistic" | **PBR (physically based rendering)** | Materials that behave like real metal, paint and glass under light. | Paint stops looking like plastic. | [MeshPhysicalMaterial docs](https://threejs.org/docs/pages/MeshPhysicalMaterial.html.md) |
| (not mentioned) | **HDRI environment map / IBL** | A 360° photo that lights the car and shows up in its reflections. | Without it, chrome looks black and paint looks flat. The docs say "always specify an environment map". | [MeshPhysicalMaterial docs](https://threejs.org/docs/pages/MeshPhysicalMaterial.html.md) |
| (not mentioned) | **Clearcoat** | The thin glossy lacquer layer on top of car paint. | Gives sharp reflections on top of the softer metallic base. | [MeshPhysicalMaterial docs](https://threejs.org/docs/pages/MeshPhysicalMaterial.html.md) |
| (not mentioned) | **Transmission** (for glass) | Real see-through glass that still reflects. | Fake transparency (`opacity`) makes glass lose its reflections. | [MeshPhysicalMaterial docs](https://threejs.org/docs/pages/MeshPhysicalMaterial.html.md) |
| (not mentioned) | **Tone mapping (ACES Filmic / AgX)** | Squeezes bright light down to what a screen can show. | ACES can shift hues, so a red car can look pink. AgX is softer and less saturated. | [three.js forum](https://discourse.threejs.org/t/is-agx-tonemapping-implemented-correctly/60609) |
| (not mentioned) | **Color management (sRGB output, texture colorSpace)** | Each image is tagged as either "color" or "data". | Wrong tags give washed-out or too-dark colors. | [r152 color notes](https://discourse.threejs.org/t/updates-to-color-management-in-three-js-r152/50791) |
| (not mentioned) | **Contact shadow** | A soft dark patch under the car where it touches the floor. | Without it the car seems to float. | [three.js contact shadow example](https://github.com/mrdoob/three.js/blob/dev/examples/webgl_shadow_contact.html), [Codrops Showroom](https://tympanus.net/codrops/discover/showroom/) |
| "Nissan GT-R R35" | **Real-world scale (1 unit = 1 m) + spec sheet** | The model is checked against Nissan's published sizes. | Lighting, shadows and the camera behave correctly, and you can measure it. | [Nissan Heritage R35](https://www.nissan-global.com/EN/HERITAGE_COLLECTION/418_nissan_gt-r.html) |
| (not mentioned) | **Mesh/texture compression (gltf-transform, meshopt/Draco, KTX2)** | Shrinks the file so the page loads fast. | Its default settings merge and simplify parts, which would break the material setup. | [gltf-transform CLI source](https://raw.githubusercontent.com/donmccurdy/glTF-Transform/main/packages/cli/src/cli.ts) |

## 4. Master prompt

```
GOAL
A single web page that shows a stock Nissan GT-R R35 at real-world scale on a neutral studio floor, with
orbit camera controls. It must hold up in a side-by-side check against a named Nissan press photo taken
from the same angle. It is a viewer only; nothing is driven or animated.

CONTEXT
- Executor: coding agent. Output: index.html + main.js (ES modules) + /assets. Load three.js via an import
  map pinned to one exact version of "three" from npm (record the version in README.md). No framework, no
  bundler unless needed for a local dev server.
- Target: desktop Chrome/Edge/Firefox, WebGL2.
- Starting folder is empty.
- Assumption: the user wants a 3D viewer, not a game.
- Assumption: model year matches whatever licensed asset is found. Record which year it is.

REFERENCES (gather before coding)
1. Official specs, Nissan Heritage R35 (2007):
   https://www.nissan-global.com/EN/HERITAGE_COLLECTION/418_nissan_gt-r.html
   L 4,655 x W 1,895 x H 1,370 mm, wheelbase 2,780 mm, track F 1,590 / R 1,600 mm,
   tyres F 255/40ZRF20, R 285/35ZRF20.
   If the asset is a 2017+ car, find Nissan's own spec sheet for that year. Length is ~4,690-4,710 mm
   for later years (third-party figure, verify).
2. A licensed STOCK R35 glTF/GLB model (Sketchfab, CGTrader, or similar). Requirements:
   - a stock body, not a widebody kit (e.g. "Rocket Bunny"), because kits break the width check
   - separate named meshes for: body paint, glass, tyres, rims, brake calipers, lights, trim
   - a license that allows the user's intended use. Write the URL, author, license and model year into
     CREDITS.md.
   - Note: asset licenses grant no rights to the Nissan trademark.
   If no suitable model is available, STOP and report the options (with prices). Do not substitute a
   procedural model.
3. One studio HDRI, 1k-2k .hdr, from Poly Haven (CC0). Record the file name.
4. One Nissan press photo of an R35 at a 3/4 front angle, to use as the comparison target. Record its URL.
5. Read these before coding:
   https://github.com/mrdoob/three.js/blob/dev/examples/webgl_materials_car.html
   https://github.com/mrdoob/three.js/blob/dev/examples/webgl_shadow_contact.html
   https://threejs.org/docs/pages/MeshPhysicalMaterial.html.md

APPROACH
Asset-based look development, the way the official three.js car example works:
- Load a GLB.
- Light it with an HDRI through PMREM as scene.environment (image-based lighting).
- Assign PBR materials by mesh name.
- Ground it with a baked or rendered contact shadow.
- Apply tone mapping.
- Measure it against the spec sheet and a reference photo.
Realism in the browser comes from lighting and materials on good geometry. It does not come from building
geometry in code.

SPECS (S = sourced, T = starting value to tune)
- Units: 1 unit = 1 m. Car centered at the origin, tyres touching y = 0.
- Renderer: WebGLRenderer({antialias:true}); pixelRatio = min(devicePixelRatio, 2) (T);
  outputColorSpace = SRGBColorSpace (S: default since r152); toneMappingExposure 0.85 (S: car example).
- Camera: PerspectiveCamera fov 40, near 0.1, far 100, position (4.25, 1.4, -4.5) (S: car example).
- OrbitControls: target (0, 0.5, 0), maxPolarAngle = 90 deg so the camera can't go below the floor,
  maxDistance 9 (S: car example). Add minDistance 2.5 (T).
- Body paint: MeshPhysicalMaterial metalness 1.0, roughness 0.5, clearcoat 1.0,
  clearcoatRoughness 0.03 (S: car example). Color: choose a real GT-R paint and note its name.
- Glass: MeshPhysicalMaterial metalness 0.25, roughness 0, transmission 1.0, opacity 1
  (S: car example + docs say opacity must be 1 when transmission > 0).
- Tyres: MeshStandardMaterial color #111, metalness 0, roughness 0.9 (T).
- Rims and trim: MeshStandardMaterial metalness 1.0, roughness 0.5 (S: car example "details"). Tune per
  finish (T).
- Textures: color maps (base color, emissive) use SRGBColorSpace. Normal, roughness, metalness and AO maps
  use NoColorSpace (S: r152 notes). Check what GLTFLoader already assigned before overriding it.
- Contact shadow: orthographic top-down depth pass into a 512x512 render target, blur 3.5 then 1.4,
  darkness 1, opacity 1 (S: webgl_shadow_contact). Shadow plane about 6 x 3 m (T). Camera height about
  1.5 m (T).
- Budgets (T): GLB plus textures <= 15 MB after compression; <= 150 draw calls (renderer.info.render.calls);
  >= 60 fps at 1920x1080 on a mid-range desktop GPU.

STEPS
1. Scaffold index.html, main.js and the import map. Set up renderer, camera, OrbitControls and an empty
   scene with a neutral background.
   -> verify: page loads, console shows 0 errors, three.js version is printed once.
2. Get the asset and run `npx @gltf-transform/cli inspect car.glb > inspect_before.txt`.
   -> verify: separate named meshes exist for paint, glass, 4 tyres, 4 rims and calipers. If they don't,
   STOP and pick another asset.
3. Load the GLB. Compute Box3. Scale it to meters and put the tyres on y = 0.
   -> verify: print L/W/H. They must match the spec for the asset's model year within ±1% (T).
   -> verify: front-to-rear wheel-center distance = 2,780 mm ±1%.
   -> verify: track F 1,590 / R 1,600 mm ±1.5% (T).
   -> verify: tyre outer diameter matches the tyre size. Front 255/40R20 = 2*255*0.40 + 20*25.4
      = 712 mm. Rear 285/35R20 = 2*285*0.35 + 508 = 707.5 mm. Tolerance ±2% (T).
   A mismatch means wrong scale, a widebody kit, or a bad asset. Report it; don't hide it by scaling
   one axis.
4. Lighting: load the HDRI with HDRLoader (used by the current official car example). Run it through PMREMGenerator and set scene.environment. Background stays a solid neutral
   color, or use the blurred HDRI.
   -> verify: rims and glass show visible reflections from 3 angles. Save screenshots.
5. Materials: assign the SPECS materials by mesh name. Keep any original textures the asset has
   (normal/AO maps). Log every mesh name and the material it got.
   -> verify: no mesh left with a default or missing material.
   -> verify: no texture with the wrong colorSpace (log both lists).
6. Contact shadow, following webgl_shadow_contact.
   -> verify: a top view and a 10-degree-high side view show a dark band under all 4 tyres with no gap
   of light between tyre and floor.
7. Tone mapping A/B: render ACESFilmicToneMapping and AgXToneMapping from the same 3 saved camera angles.
   -> report: which one keeps the paint hue closer to the reference photo (note any "red turns pink"
   shift). Leave the final choice to the user. Default to the one that is closer.
8. Compression. The defaults would merge named meshes, materials and wheels, so turn those off:
   npx @gltf-transform/cli optimize car.glb car.opt.glb --compress draco --texture-size 2048
     --flatten false --join false --instance false --palette false --simplify false   (one line)
   Load it with GLTFLoader + DRACOLoader.
   -> verify: load the GLB from before and after, log every object name with scene.traverse into
   names_before.txt and names_after.txt, and diff them. They must be identical. Exact duplicate meshes or materials may be merged; list any that were.
   -> verify: the step 3 measurements still pass.
   -> verify: report file size before and after.
9. Reference check: set the camera FOV and position to match the reference press photo. Save a
   side-by-side PNG (render | photo).
   -> report: a list of visible differences (panel reflections, ride height, wheel gap, paint tone).
   Fix the ones that come from materials or lighting. List the ones that come from the asset.
10. Performance: log renderer.info.render.calls and frame time over 10 s of orbiting.
   -> verify: within the SPECS budgets, or report the actual numbers.

DONE WHEN
- Step 3 measurements are printed and within tolerance, including after compression.
- names_before.txt and names_after.txt are identical.
- The side-by-side PNG with the named press photo exists, with a written difference list.
- ACES and AgX screenshots exist, with a recommendation.
- Draw calls and fps are reported against the budget.
- The console shows 0 errors.
- CREDITS.md lists the model, HDRI and photo sources and licenses.

AVOID
- Building the car out of BoxGeometry or other primitives, or any "procedural" car.
- No environment map. That gives black chrome and flat paint.
- Paint without clearcoat (looks like plastic).
- Glass made with opacity instead of transmission.
- A floating car with no contact shadow, or a light gap under the tyres.
- Wrong scale (e.g. a 100-unit car). It breaks the shadow camera, fog and controls.
- Washed-out or dark colors from wrong texture colorSpace or a double sRGB conversion.
- A widebody or tuned body kit when the goal is a stock R35.
- Running gltf-transform optimize with its default settings.
- Fixing proportions by scaling only one axis.
- Camera going below the floor.

OUT OF SCOPE (add later only if the sign appears)
- Interior detail: add when the camera is allowed inside, or the cabin is visible through the glass in
  the reference check.
- Driving, physics, wheel spin: add when the goal becomes interaction rather than viewing.
- Color picker or configurator UI: add when the user asks to compare paints.
- Metallic flake normals, orange-peel, a pearl layer: add when the step 9 comparison shows the paint
  reads flat up close.
- Screen-space reflections or a mirror floor, headlight bloom, progressive or accumulated rendering:
  add when the step 9 comparison shows they are the main remaining gap and the step 10 budget has room.
```

## 5. Handover

**Assumptions most likely to be wrong:**
1. **Viewer, not game.** If you want to drive it, change GOAL and move "Driving, physics, wheel spin" out of OUT OF SCOPE. That is close to a new prompt.
2. **A good free stock model exists.** Many good R35 models are paid (CGTrader lists several). If you'll pay, add a budget in REFERENCES. If you're fine with a modified car, allow widebody kits and drop the width check.
3. **Model year.** The checked numbers are for the 2007 car. If you want the 2017+ face, the agent should switch the length to that year's official figure.

**What I couldn't verify:**
- Sketchfab lists several downloadable R35 models marked CC Attribution. The license label is the uploader's claim. Check that the model is their own work before you publish anything with it.
- The later-year lengths (4,690–4,710 mm) come from search snippets ([CarExpert](https://carexpert.com.au/nissan/gt-r/2022/dimensions), [CarsGuide](https://www.carsguide.com.au/nissan/gt-r/car-dimensions/2021)), not pages I opened.
- **Unconfirmed:**
  - whether GLTFLoader sets texture color spaces by itself
- **Unverified:**
  - every value marked T (tolerances, budgets, tyre roughness)
  - the ACES "pink red" effect. It comes from forum reports ([Porsche viewer thread](https://discourse.threejs.org/t/porsche-911-interactive-3d-viewer-three-js/87384)), not official docs.
- **Trademark:** a model's license doesn't give you rights to the Nissan name or logo ([Sketchfab licenses, §4](https://sketchfab.com/licenses)). That's fine for personal use, but check before using it commercially.

Want me to run this prompt now?

Sources:
- [Nissan Heritage – GT-R R35](https://www.nissan-global.com/EN/HERITAGE_COLLECTION/418_nissan_gt-r.html)
- [three.js webgl_materials_car example](https://github.com/mrdoob/three.js/blob/dev/examples/webgl_materials_car.html)
- [three.js webgl_shadow_contact example](https://github.com/mrdoob/three.js/blob/dev/examples/webgl_shadow_contact.html)
- [MeshPhysicalMaterial docs](https://threejs.org/docs/pages/MeshPhysicalMaterial.html.md)
- [Color management updates r152](https://discourse.threejs.org/t/updates-to-color-management-in-three-js-r152/50791)
- [AgX tone mapping thread](https://discourse.threejs.org/t/is-agx-tonemapping-implemented-correctly/60609)
- [gltf-transform CLI source](https://raw.githubusercontent.com/donmccurdy/glTF-Transform/main/packages/cli/src/cli.ts) / [join.ts](https://raw.githubusercontent.com/donmccurdy/glTF-Transform/main/packages/functions/src/join.ts)
- [Codrops Showroom](https://tympanus.net/codrops/discover/showroom/)
- [Sketchfab licenses](https://sketchfab.com/licenses)
