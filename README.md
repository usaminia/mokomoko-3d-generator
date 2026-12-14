# MOKOMOKO 3D Generator

**v0.8.8 — Beta**

**▶ Try it in your browser: https://usaminia.github.io/mokomoko-3d-generator/**

**A simple 3D model maker, built by a 2D graphic artist who couldn't make sense of Blender.**

Blenderが意味不明すぎた2Dグラフィックアーティストが作った、簡単3Dモデル作成プログラム。

Drop in a PNG illustration, and it inflates into a puffy 3D model you can export as GLB.
Everything runs in your browser — no uploads, nothing leaves your machine.

**No AI generation.** The model is computed purely from your illustration by a
deterministic program — no 3D generation AI, no hallucinated details. What you drew
is what you get, which also means the output can be honestly declared as non-AI
content for Steam and asset-store submissions.

## Gallery

**Mokoneko** — the built-in sample, in the tool

<p>
  <img src="https://github.com/user-attachments/assets/7cdc37cc-42c7-4950-9017-a5976d301fb9" width="440" alt="Mokoneko in the tool — wireframe overlay">
</p>

**Usagi** — inputs (front / back) and the models made from them

<p>
  <img src="usagi_front.png" height="190" alt="Usagi — front illustration">
  <img src="usagi_rear.png" height="190" alt="Usagi — back illustration">
</p>
<p>
  <img src="https://github.com/user-attachments/assets/846cc116-f5fc-4e28-b270-eae500abd8c9" width="270" alt="Usagi model 1">
  <img src="https://github.com/user-attachments/assets/8e762fef-773e-4078-817c-6a5fd93826f8" width="270" alt="Usagi model 2">
  <img src="https://github.com/user-attachments/assets/9b611344-d45e-40d6-9159-bedde5878515" width="270" alt="Usagi model 3">
</p>

**Neko Coin** — a 200×200 game icon, and the coin made from it

<p>
  <img src="neko_coin.png" height="150" alt="Neko Coin — 200x200 game icon">
  <img src="https://github.com/user-attachments/assets/d0e3810d-eb74-46a2-a2ef-6636460f37e6" width="300" alt="Neko Coin model 1">
  <img src="https://github.com/user-attachments/assets/d55f1471-ea7b-466b-8b64-5e49cbf4c1aa" width="300" alt="Neko Coin model 2">
</p>

**rigging**
<p>
  <img width="400" height="277" alt="rigging" src="https://github.com/user-attachments/assets/70cb488e-17c7-4add-b2d4-2a18df450fa9" />
</p>

**paint**
<p>
 <img width="400" height="241" alt="paint01" src="https://github.com/user-attachments/assets/3f59e483-b560-44c8-a5d8-42a5b6797f57" />
 <img width="400" height="241" alt="paint02" src="https://github.com/user-attachments/assets/75b78d58-b680-446c-8aec-2f6103e30547" />
</p>

**Sculpting**
<p>
  <img width="400" alt="sculpt" src="https://github.com/user-attachments/assets/08d72a73-54c4-48ee-9ab4-974cf8045d78" />
</p>

## What it does

- **PNG in, GLB out** — silhouette, colors and shading are taken from your illustration
- **3 shapes** — Plush (distance-based puff), Dice (flat extrusion with rounded corners), Sphere (round, ball-like inflation)
- **Polygon count slider (1–100%)** — around 3–10% is the sweet spot for game assets
- **Materials** — matte/gloss plastic, wood, cloth, metal, plus an auto-generated bump map from the image
- **Back side options** — solid color, same as front, a second illustration, or a tiled texture
- **Texture painting** — paint on the two pattern pieces (front / back) or directly on the model; strokes cross the outline onto the other piece, paint on the turn is split across both pieces by depth, pen pressure is supported, and the paint is baked into the exported GLB
- **Carving** — a fourth paint tool carves relief into the normal map independently of the colour texture, so a groove no longer needs a dark line painted under it: Carve in, Emboss and Level directions, a Depth slider, a relief-only overlay in the pattern view, and the stroke's trajectory drawn while you carve, since a cut is otherwise only shading
- **Sculpting** — six brushes (Raise, Dent, Pinch, Smooth, Flatten, Restore) reshape the model directly on the preview. Sculpting is recorded in the same 2D field as the drawing itself, so it survives polygon-count changes — only the sampling changes. Dent stops at the core, so a part can never be carved away; within one stroke the effect saturates instead of piling up; a falloff-gradient footprint on the model shows the brush's reach and strength in every preview (Normal, Overlay, Wireframe, Clay); and **Clear sculpt** resets all sculpting at once. All three shapes can be sculpted — on Dice the two flat faces share a single dent budget, so even the thinnest die can be dented from one side yet never punched through
- **Full vertical orbit** — the view rotates a full 360° vertically too, so the top of the head and the underside are easy to reach and paint; double-click resets the view, and a drag that starts straight (or with Shift held) locks the rotation to that one axis for the whole drag
- **Holes stay open** — enclosed counters (the holes in a kanji, a donut…) are kept as real holes
- **Contour-first mesh (all three shapes)** — the outline is divided into a polygon, and the front and back sheets are triangulated from that polygon. Plush and Sphere inflate the sheets by the silhouette's distance field; Dice is the flat case — the sheets stay flat, placed at the thickness distance, with a wall built from the contour's own points. One **Polygon count** slider sets the granularity for all three — how finely the outline is linearized into that polygon — and the interior is seeded with a regular triangular lattice, so the mesh reads as ordered rows instead of a scatter. The bottom of the slider is a floor: the coarsest granularity at which no part of the drawing disappears. At coarse settings Dice's rounded corner honestly becomes a chamfer — the same linearization the slider applies to the outline
- **Automatic bones** — the silhouette is segmented into parts (head, ears, arms…), bones are generated, and the GLB can be exported with a skin
- **Bone editing on the model** — drag joints on the model itself, click a bone line to add a joint, delete, undo, and check poses with a 3-axis rotation gizmo
- **Clay (untextured) preview mode** for checking the bare form
- **Wireframe / flat-shading preview** for inspecting the mesh
- **Colour-faithful preview with an adjustable light** — the preview lighting sums to about the drawn brightness with no tone mapping, so the model shows the art's colours as drawn; a slim light bar directly under the 3D stage carries horizontal / vertical / front–back angle sliders (the key light reaches any direction, even directly behind or below), a brightness slider, on/off toggles for each light (key, fill, rim, hemisphere, environment) and a marker that shows where the key light sits; preview only, never exported

## How the rigging works

Most auto-riggers analyze a finished 3D mesh. This one never has to: the model is built from a 2D silhouette, so the parts, the bones and the weights are all computed in the same flat field the shape came from — before there is a mesh at all.

- **Finding the parts.** The silhouette's distance field (how deep each pixel sits inside the drawing) is read two ways. Thick regions that survive as the water level rises become the fat parts (head, body). A flood whose cost grows the thinner the passage becomes then finds the tips of thin parts (ears, tails, limbs). The boundaries fall where a real plush pattern would put its seams — at the necks. A third reading covers what neither finds: the silhouette is decomposed into simple shapes — inscribed circles and rectangles that never reach outside the drawing. Where no existing shape can grow without swallowing transparent background (the notch between two feet, the round corners of a neckless head), a new shape is placed, and that region becomes a part of its own.
- **Placing the bones.** Where two parts touch becomes a joint. The part that reaches all the others in the fewest steps becomes the root, and the rest hang from it as a tree.
- **Skinning.** Every vertex of the model — whatever the shape, thickness or polygon count — samples its weights from that same 2D field, blending across the nearest part boundary. Change the puffiness or the polygon count and the rig itself does not change; only the sampling does.
- **Editing.** Joints can be dragged on the model, inserted on a bone line, or deleted. The affected parts are simply re-flooded in the field, so an edit never breaks the weights anywhere else.

The exported GLB carries a standard glTF skin, so the rig poses as-is in Blender and other tools.

## How the painting works

The model is built from two pattern pieces, front and back — and painting lives on those same two pieces. The original illustration is never touched: each side carries its own paint layer, composited over the art for display and export, so the eraser can only ever remove paint, never the drawing.

- **Two ways in.** Paint on the flat pattern pieces, or directly on the model. A stroke on the model is projected onto the pieces through the same depth field that shapes the model, so where you point is where the paint lands — even on the turn at the rim, where one dab is split across the front and back pieces by its depth.
- **Lines run over the edge.** A stroke that crosses the outline in the flat view continues onto the other piece at the matching point on the contour, and a stroke drawn across the rim of the model stays continuous — the split is weighted so the displayed strength equals the set opacity everywhere, with no seam and no double-dark band.
- **Paint behaves like paint.** Within one stroke, overlapping dabs stay flat instead of building up; separate strokes layer. The brush is round with adjustable size and softness, the eyedropper samples the composited result, and every stroke is one undo step.
- **Pen pressure.** On a pen tablet, pressure drives the brush size between a minimum radius and the brush size; the stylus eraser end works as the eraser.
- **Relief follows the paint.** The bump map is derived from the painted composite, so painted detail gains relief too. Before export, everything is baked once into the GLB's textures.
- **Kept at double resolution.** Painting and carving are held internally at twice the texture size — like a Smart Object — and rendered down to the texture's size for display and export. Strokes and grooves land smoother than the texture's own pixels, while the texture sizes, the export size and the render cost stay exactly as they were; the double-size master is retained, so nothing is lost if a finer render is ever wanted.

## Recommended input

- Long side **1,024–2,048 px** (about 1,500 px is a good target)
- What the size feeds: the outline is fitted at up to 2,048 px and the bone field at 640 px, so larger art sharpens the silhouette and the rig. The rendered texture itself is capped at a 768 px long side — past that, the drawing's own detail no longer gets finer on the model (painting and carving are still kept internally at twice the texture size)
- Draw the subject filling the frame (about 5% margin) so no resolution is wasted
- Small images work too — one of the samples below started as a 200×200 px game icon

## Samples

| Sample | Input | Notes |
| --- | --- | --- |
| Mokoneko | built-in sample | The default cat, drawn from simple shapes |
| Usagi (bunny) | `usagi_front.png` + `usagi_rear.png` | Sphere shape, with a dedicated back illustration |
| Neko Coin | `neko_coin.png` | A 200×200 px icon, Dice shape + metal material |

## How to use

Open `index.html` in a browser (or use the GitHub Pages demo), drop a PNG, adjust, export GLB.

## Roadmap

- **Bones — shipped in v0.2.0, improved in v0.2.1.** Automatic part segmentation (v0.2.1 adds simple-shape decomposition, so neckless parts like feet and round heads are picked up too), bone generation, on-model joint editing, and gizmo pose checks are in. Exported GLBs carry the skin, ready to pose in Blender.
- **Texture editing — shipped in v0.3.0.** Painting lives on the two pattern pieces the model is built from (front / back): paint on the flat pieces or directly on the model, with pen pressure (size follows pressure between a minimum and the brush size), an eraser that only removes paint, an eyedropper, and per-stroke opacity. v0.3.1–v0.3.3 polished the feel: paint follows the pen with no lag, strokes keep their full strength across the turn, the solid back color no longer changes when painting starts, and the relief slider applies the moment it moves.
- **Mesh and image hardening — v0.3.4–v0.3.5.** The polygon slider's lower end became the parts floor described above, judged on the silhouette's clean distance field (a thin part is no longer certified as kept while the mesh covers only a third of it). The shape mask is now resampled with the tool's own deterministic kernel instead of the browser's, so symmetric drawings stay symmetric and results no longer depend on the browser. Silhouette detection no longer flips to a full-frame mask because of a single stray semi-transparent pixel or art touching a corner. A leftover verification hook that could POST an exported GLB to a URL was removed — exports are local downloads only.
- **Contour-first foundation — v0.4.0–v0.4.1.** The Plush and Sphere shapes no longer come from a grid mesher. The outline is divided into a polygon and that polygon is the basis of the mesh: front and back sheets are triangulated from it and inflated by the distance field. The old contour smoothness slider is gone — a single Polygon count slider sets the granularity (how finely the outline is linearized), with the parts floor from v0.3.4 re-derived as the coarsest granularity at which no part disappears. At the coarsest setting the silhouette is literally the polygon, with sharp ears; at 100% the outline is more faithful than the old grid ever reached. v0.4.1 seeds the interior with a regular triangular lattice (quality refinement now only patches the rim band), which also made rebuilding faster: about 0.5 s per build at the default setting.
- **Sculpting — v0.5.0–v0.5.6.** Six sculpt brushes recorded in the same 2D field as the shape, paint and rig: a dab never re-meshes — it re-lifts the existing vertices — so strokes stay interactive, and changing the polygon count re-samples the sculpt instead of losing it. Dent is clamped at the silhouette's core, so a part can never be carved away. The feel was then calibrated: within one stroke, Raise/Dent saturate at the stroke's target amplitude (the paint system's rule), and a double-click in sculpt mode no longer resets the camera. A brush footprint followed — the triangles inside the brush's reach are tinted, with the opacity following the brush's own falloff curve — first in the Overlay/Wireframe previews, then in Normal and Clay too. A sweep routed every status string through the language switch (a few had stayed Japanese in the English UI), and an adjustable preview light (horizontal / vertical angle, preview only) closed the series.
- **Dice unified — v0.6.0.** Dice no longer has a mesh path of its own: the dense-grid build, the planar remesh and the escalation guard are gone, and Dice is the flat case of the same contour-first foundation, its wall segmented from the contour polygon's own points. Triangle counts now follow the shape's complexity — the sample cat in Dice at 2% is 1,288 triangles instead of 3,380, and a flat title board is 742–860 instead of 4,560 — while the flat faces still carry the interior lattice, so Dice models keep the vertex field that bones (and sculpting) deform. The same work fixed a field defect with full-bleed art (drawings touching the frame could fail the floor search and collapse the interior seeding): padded distance field, an inside-region seed filter, and an orphan-vertex drop — the same field for every image.
- **Colour-faithful preview — v0.6.1.** The preview's lights added up to well over twice the drawn brightness, and an ACES tone curve compressed the excess into a pale wash — models looked lighter than the art. The rig now sums to about the drawn brightness with no tone mapping, so the preview shows the colours as drawn (the exported GLB was always faithful; only the preview lied). The light-angle sliders also moved out of the side panel into a slim bar directly under the 3D stage.
- **Carve — v0.7.0–v0.7.1.** A fourth paint tool carves relief into the normal map independently of the colour texture. Before, relief came only from the painted composite's brightness, so a groove needed a dark line under it — and on dark art a painted groove could even come out as a ridge. Carve holds its own signed height field: Carve in, Emboss and Level, a Depth slider, a relief-only overlay in the pattern view, and Clear carve. v0.7.1 draws the stroke's trajectory while carving — a cut is only shading, so the path shows where the knife has already been. The same series taught orbiting an axis lock: start a drag straight, or hold Shift, and the rotation stays on that axis for the whole drag.
- **Smart Object paint — v0.8.0.** Painting and carving are now kept internally at twice the texture size and rendered down to the texture's size for display and export — the Smart Object arrangement. Fine lines lose most of their stair-stepping and carved grooves keep their full depth and placement in the smaller map; the thinnest single-pixel lines do come out softer, which is the honest price of rendering down. Texture sizes, export size and render cost are unchanged, and the double-size master stays in memory for a possible future full-resolution export.
- **Sculpting for Dice — v0.8.1.** The sculpt brushes now work on all three shapes. Dice needed one rule of its own: porting the plush core floor would have left almost no dent travel on a thin die, so Dice's two faces share a single dent budget — the corner radius — each side clamped against the other side's current height. A thin die still dents the full budget from one side, and denting the same spot from both sides stops exactly at the shared floor instead of punching through. The wall follows the sheets' rim vertices, so sculpting near the edge never opens a gap.
- **GLB texture orientation fix — v0.8.2.** Exported UVs now follow the glTF convention, so textures appear correctly in Blender and game engines. The bake had been writing UVs in the tool's own preview convention — the preview never reads the baked UVs, so the flip only showed up outside the tool, with the model's pattern upside down in Blender. The preview, the embedded images and the skin weights are unchanged; only the exported UV coordinates moved.
- **Preview lighting, completed — v0.8.3–v0.8.8.** A series on the preview light rig. The peak gain was tamed first (up-facing surfaces could still stack the lights past the drawn brightness and clip pale colours to white), then the light bar grew: a Brightness slider (20–200%), full-sphere key positioning (vertical now spans −90° to +90°, plus a Front–back slider, so the light can sit directly behind or directly below the model), a marker in the stage showing where the key light is, and an on/off toggle for each light — key, fill, rim, hemisphere, environment — so the fixed studio lights can be switched away when a truly dark side is wanted. The last step found why the preview could still wash out on real hardware: three.js applies the scene environment's intensity (default 1.0) over the per-material value the tool sets, so the environment light had been running at full strength instead of the designed 0.15, arriving about a second after load. The rig now drives the scene-level intensity too, and pale colours keep their differences. All of it is preview-only; geometry, textures and exports never changed.
- **Simple motion.** After texture editing: a small motion sequencer, so a drawing can leave the tool as an animated game asset.

## License

MIT. See [LICENSE](LICENSE).

## Credits

- Inspired by / derived from [3d-inflate](https://github.com/PHUMWIWAT/3d-inflate) by PHUMWIWAT (MIT)
- Rendering: [Three.js](https://threejs.org/) (MIT)
