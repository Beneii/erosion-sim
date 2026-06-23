# erosion-sim

Hydraulic erosion simulation with Ghibli-style anime water. Single self-contained HTML file, no build step.

## Run

```
python -m http.server 8788
```

Then open `http://localhost:8788`.

## What it is

A 2048² terrain simulation rendered with Three.js. The terrain is generated procedurally, then shaped by:

- **Hydraulic erosion** — particle droplets carve valleys and deposit sediment
- **Thermal erosion** — talus-angle slumping softens ridges
- **Priority-flood depression filling** — fills inland lakes
- **Flow accumulation** — determines where rivers form

Water is rendered as a separate mesh on top of the terrain with:

- **Beer-Lambert depth absorption** — shallow water is clear, deep water is dark blue
- **Animated Voronoi caustics** — cel-shaded, faster in rivers (inspired by [cortiz2894/water-anime-shader](https://github.com/cortiz2894/water-anime-shader))
- **Mipmapped ripple normals** — no aliasing at distance
- **Shoreline foam** — only at the true wet/dry boundary, not on every shallow cell
- **River whitewater** — high-flow cells get extra brightness
- **Volumetric cloud reflections** — 6-step raymarch shared between sky dome and water

The terrain bed under water is sand/dirt/rock rather than grass. Island falloff pushes land away from edges with an offshore shelf.

## What we figured out (session notes)

These were the hard problems solved during the build:

**Fingerprint aliasing on water** — animated Voronoi caustics aliased badly at distance. Tried many things (shore foam, depth tint, bloom, z-fighting). Fix: mipmapped normal map texture replaces analytic sine ripples. Also tab-hidden throttling was causing frame-rate issues that looked like GPU perf problems.

**Shore foam speckling everywhere** — foam keyed to `depth < threshold` hit every shallow cell, causing white specks across the whole map. Fix: `aShore` vertex attribute marks only true wet/dry boundary cells (computed by finding wet cells touching dry, then 2-pass dilation).

**Raised water slab** — river max-dilation was also dilating lake/sea levels, raising a flat slab of water onto adjacent flat land. Fix: dilate `riverLvl[]` separately, then merge: `if(riverLvl[i]>surfTmp[i]) surfTmp[i]=riverLvl[i];`

**Uint16 index overflow at 2048²** — 2048² exceeds 65535 vertices. Fix: `Uint32Array` + `THREE.Uint32BufferAttribute`.

**White specks from tiny water bodies** — at 2048² resolution, many tiny lakes/streams each show as solid foam blobs. Partially addressed with `LAKEMIN=0.45` and `RIVMIN=0.3` thresholds to suppress small water bodies.

## Tech

- Three.js r160 via importmap, no bundler
- `GS = 2048` grid, `W = 158` world units, `RELIEF = 34`
- Uint32 index buffer shared by terrain and water meshes
- PCFSoftShadowMap + UnrealBloomPass (strength 0.25, radius 0.5, threshold 0.9)
- All shaders inline in the HTML

## What's next

- Further tune anime caustic scale/speed
- Reduce remaining white speck noise from tiny isolated water bodies
- Possible: erosion visualisation replay mode
