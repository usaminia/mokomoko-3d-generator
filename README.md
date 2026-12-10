# MOKOMOKO 3D Generator

**v0.1.0 — Beta**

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

## What it does

- **PNG in, GLB out** — silhouette, colors and shading are taken from your illustration
- **3 shapes** — Plush (distance-based puff), Dice (flat extrusion with rounded corners), Sphere (round, ball-like inflation)
- **Polygon count slider (1–100%)** — around 3–10% is the sweet spot for game assets
- **Materials** — matte/gloss plastic, wood, cloth, metal, plus an auto-generated bump map from the image
- **Back side options** — solid color, same as front, a second illustration, or a tiled texture
- **Clay (untextured) preview mode** for checking the bare form
- **Wireframe / flat-shading preview** for inspecting the mesh

## Recommended input

- Long side **1,024–2,048 px** (about 1,500 px is a good target)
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

- **Bones — in development.** The models are built from a 2D silhouette, so the tool can find the parts (head, ears, arms…) and generate bones automatically. A first experiment already poses a bunny. A Rig tab for adjusting the joints by hand is planned.
- **Posing and simple motion.** Once bones land: pose checks, then a small motion sequencer, so a drawing can leave the tool as an animated game asset.
- **Texture painting — just an idea.** Painting on the model would take a proper drawing tool, so this one is an idea for later, not a promise.

## License

MIT. See [LICENSE](LICENSE).

## Credits

- Inspired by / derived from [3d-inflate](https://github.com/PHUMWIWAT/3d-inflate) by PHUMWIWAT (MIT)
- Rendering: [Three.js](https://threejs.org/) (MIT)
