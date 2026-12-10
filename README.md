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

<p>
  <img width="669" height="400" alt="demo_image_mokoneko_01" src="https://github.com/user-attachments/assets/7cdc37cc-42c7-4950-9017-a5976d301fb9" />

  
  <img src="usagi_front.png" width="200" alt="Usagi — front illustration">
  <img src="usagi_rear.png" width="200" alt="Usagi — back illustration">

  
  <img width="669" height="400" alt="demo_image_usagi_03" src="https://github.com/user-attachments/assets/9b611344-d45e-40d6-9159-bedde5878515" />

  
<img width="669" height="400" alt="demo_image_usagi_02" src="https://github.com/user-attachments/assets/8e762fef-773e-4078-817c-6a5fd93826f8" />


<img width="669" height="400" alt="demo_image_usagi_01" src="https://github.com/user-attachments/assets/846cc116-f5fc-4e28-b270-eae500abd8c9" />

  <img src="neko_coin.png" width="200" alt="Neko Coin — 200x200 game icon">
  
  <img width="669" height="400" alt="demo_image_coin_02" src="https://github.com/user-attachments/assets/d55f1471-ea7b-466b-8b64-5e49cbf4c1aa" />
  
<img width="669" height="400" alt="demo_image_coin_01" src="https://github.com/user-attachments/assets/d0e3810d-eb74-46a2-a2ef-6636460f37e6" />

</p>

Sample inputs: the Usagi (front and back illustrations) and the Neko Coin.
Drawings like these are what the tool turns into models — see the live demo.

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

## License

MIT. See [LICENSE](LICENSE).

## Credits

- Inspired by / derived from [3d-inflate](https://github.com/PHUMWIWAT/3d-inflate) by PHUMWIWAT (MIT)
- Rendering: [Three.js](https://threejs.org/) (MIT)
