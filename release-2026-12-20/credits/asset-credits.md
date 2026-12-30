# Asset credits

Every third-party model in this repository is CC0 (public domain). Credit is not required; it is recorded here so the origin of each file is not lost. The CC0 wording below is copied from each pack's own page or `License.txt`.

The two packs are:

- **Stylized Nature MegaKit (Standard)** by Quaternius, https://quaternius.itch.io/stylized-nature-megakit, licence shown as "(CC0 License)".
- **Racing Kit 2.0** by Kenney, https://kenney.nl/assets/racing-kit, licence "Creative Commons Zero, CC0" (`License.txt` in the download: "free to use in personal, educational and commercial projects").

Collected on 2026-10-26. The file names in the repository follow `public/assets/README.md`; the SHA-256 is of the file as downloaded, before any change made here.

| In the repo | Original file | Pack | Triangles | Used | Changes | SHA-256 of original |
|---|---|---|---|---|---|---|
| `public/assets/environment/tree-01.glb` | `CommonTree_2.gltf` | Stylized Nature MegaKit | 5,648 | yes | Textures shrunk to 512 px and desaturated to 0.55 by `tools/optimize-glb.py`; normal map unlinked (its image is replaced by a 1×1 stub). | `77815a4783e100f0…` |
| `public/assets/environment/tree-02.glb` | `CommonTree_5.gltf` | Stylized Nature MegaKit | 3,182 | yes | Textures shrunk to 512 px and desaturated to 0.55 by `tools/optimize-glb.py`; normal map unlinked (its image is replaced by a 1×1 stub). | `235ca6a7d05174ed…` |
| `public/assets/environment/tree-03.glb` | `Pine_5.gltf` | Stylized Nature MegaKit | 1,646 | yes | Textures shrunk to 512 px and desaturated to 0.55 by `tools/optimize-glb.py`; normal map unlinked (its image is replaced by a 1×1 stub). | `9cda8a6dc6f44a7f…` |
| `public/assets/environment/rock-01.glb` | `Rock_Medium_2.gltf` | Stylized Nature MegaKit | 244 | yes | Texture shrunk to 512 px and desaturated to 0.5 by `tools/optimize-glb.py`. | `d0f109a37af56178…` |
| `public/assets/environment/rock-02.glb` | `Rock_Medium_1.gltf` | Stylized Nature MegaKit | 342 | yes | Texture shrunk to 512 px and desaturated to 0.5 by `tools/optimize-glb.py`. | `929f7acb5877311e…` |
| `public/assets/track/streetlight.glb` | `lightPostModern.glb` | Racing Kit | 198 | yes | File unchanged; recoloured to warm grey in code (`KENNEY_LAMP`). | `8fd8fccc65f53cf5…` |
| `public/assets/track/grandstand.glb` | `grandStand.glb` | Racing Kit | 128 | yes | File unchanged; recoloured to the palette in code (`KENNEY_BUILDING`). One bay of a stand, repeated six times. | `6f5db4f9d9fd8208…` |
| `public/assets/track/barrier.glb` | `barrierWhite.glb` | Racing Kit | 28 | no | Unchanged. Not used by the game yet. | `44bf654b08bb96bd…` |
| `public/assets/environment/building-01.glb` | `pitsOffice.glb` | Racing Kit | 88 | yes | File unchanged; recoloured to the palette in code. Used as the pit office, four in a row. Not the Bible's `building-01` (a 2–3 storey terracotta facade), which does not exist yet. | `32a39cf3b1051d65…` |

The full SHA-256 values are in the manifest the models were collected with; the first 16 characters are enough to match a file.

## Original Amber Circuit assets

Apex R, Vela GT, Kite RS, Tavi XR, Forge V8 and Mistral S are original sports bodies for Amber Circuit. Their body and glass profiles live in `src/CarDesigns.ts` and `src/CarModel.ts`. The spoke, hub and wing endplate are original bevelled parts generated offline with Sculta 0.4.6. The source for those parts is in `tools/machine-parts.mjs`. The game uses the resulting mesh data in `src/MachinedParts.ts`. Paint, glass, tyres and lights use the game's own materials.

The surface textures, logo and icons come from the project's art pass.
