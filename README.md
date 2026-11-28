# Monsoon Works

A photoreal, endlessly looping diorama of a village rain factory, drawn live in WebGL on a walnut plinth. A narrow-gauge steam locomotive stands in its brick
engine shed and is stoked until its plume builds into a rain cloud. The cloud drifts over the paddy field, pours, thins and lets the sun through; the paddy
fills and turns green, the road gathers puddles, then everything dries and the loop closes. An auto rickshaw and a scooter wait on the village road beside a
tea corner, under palms, a banana grove and a neem tree.

Every object is a real model and every surface a real photographed material, made by other artists and credited in `CREDITS.md` (and under the **Credits**
button in the page). There are no hand-modelled low-poly stand-ins and no AI-generated models. What is original here is the site plan, the weather, the light, the
animation, and the way the pieces are joined.

* One 56-second loop that closes seamlessly (frame 0 is frame 56). Everything that moves is a pure function of the loop clock, and `qa/seam.mjs` checks 3,000 values
  at t = 0 and t = 56 (the only one that differs is the rain's own clock, which repeats exactly 80 times in a loop).
* 64 real models (33 MB), 12 captured material sets (7 MB) and one HDRI sky (1.6 MB): about 42 MB of assets, about 1.1 million source triangles.
* The picture never renders below the screen's native pixel ratio. When a machine struggles, effects go first (supersampling, glow, ambient occlusion, cloud
  detail, plant density, shadow size), never sharpness.

## The loop

| Time | What happens |
|---|---|
| 0 to 6 s | Calm, dry late afternoon. The locomotive idles, a thin plume rises, the paddy is dry stubble. |
| 6 to 22 s | The locomotive is stoked. The plume thickens and condenses into a cumulus above the shed. |
| 22 to 31 s | The cloud drifts over the paddy and darkens. The first drops fall at 24 s. |
| 31 to 42 s | Downpour. The paddy fills, puddles collect on the road, the ground darkens and shines. |
| 42 to 49 s | The rain eases, the cloud thins to white and the sun breaks through. The wet world glints. |
| 49 to 56 s | The cloud rains itself out, the paddy drains and the ground dries (a time-lapse), and it is calm again. |

## Run it

* **Hosted.** The published Monsoon Works page is this same page, with the models, textures and sky published next to it.
* **Offline, from the two-part package.** Unzip `monsoon-works-offline-1of2.zip` and `monsoon-works-offline-2of2.zip` into the same folder (both hold one
  `monsoon-works/` folder, so they merge), then from inside it run `python3 -m http.server 8000` and open `http://localhost:8000/`. A small server is needed
  because a page opened from `file://` is not allowed to fetch its own models.
* **One file.** `node build.mjs --standalone` writes `monsoon-works.html` (about 56 MB, everything embedded), which opens straight from `file://`.

The first moments compile shaders; a progress bar shows loading.

| Input | Action |
|---|---|
| mouse wheel / pinch | zoom up to 4.5x (the camera angle is locked; zoom only moves the frame) |
| drag, or arrow keys | move the frame when zoomed |
| double-click / double-tap, or `0` | reset the view |
| `+` / `-` | zoom |
| `Credits` (top left) | the models' credits and licences (the same list as `CREDITS.md`); `Esc` or `Close` shuts it |
| `Q` | lock maximum quality (press again for automatic) |
| `Space` / tap | with *reduced motion* on the loop starts and stops (it opens on a still frame mid-downpour) |

### URL parameters

`?t=33` freeze at a time · `?from=20` start the loop at a time · `?q=0..4` force a quality rung (lite, medium, high, ultra, max on a 1x screen) ·
`?dpr=2` force the pixel ratio · `?ss=1.5` force supersampling · `?bloom=0` switch the glow off · `?dens=0.5` draw half the plants · `?sharp=0..1` sharpening ·
`?qa=1` the headless-check mode used by `qa/` (top rung, no governor, drawing buffer kept, Credits button hidden).

## Build

```
npm install
node tools/prep.mjs               # raw models in assets-src/ -> assets/glb/*.glb (metres, grounded, simplified, meshopt-compressed)
node tools/textures.mjs           # captured material sets -> assets/tex/*.webp (colour, normal, AO/roughness/metalness)
node build.mjs                    # src/ -> dist/app.js, index.html, dist/monsoon-works.artifact.html
node build.mjs --standalone       # also monsoon-works.html with every asset embedded
```

`index.html` loads `dist/app.js` and fetches `assets/`; serve the folder (`python3 -m http.server`, or `node qa/serve.mjs`) or open it with file access allowed.
The raw downloads in `assets-src/` are not part of the package (their sources and licences are in `CREDITS.md`); `assets/` holds the processed models, so
`node build.mjs` works as shipped.

## Checks (`qa/`)

| Script | What it does |
|---|---|
| `shoot.mjs` | frozen frames at chosen times, sizes and zooms |
| `inspect.mjs` | close-ups of 34 named junctions (shed, track, poles, vehicles, tea corner, trees, rocks, paddy, slab edges) for fused, floating or intersecting objects |
| `seam.mjs` | every shader uniform, light, camera value and the cloud grid at t = 0 and t = 56 |
| `governor-test.mjs` | the quality controller against simulated GPUs (strong, marginal, weak, 30 fps-capped, a transient slowdown, a 3x phone) |
| `credits.mjs` | the Credits panel at desktop and phone width: focus, Escape, backdrop, tab trap, keys, links |
| `sheet.py` | the beats contact sheet |

The site plan is audited in the page itself (`__diorama.audit()`): every placed item is checked against the slab, the ground under it and the shed's solids for
floating, sinking, overlap and out-of-bounds. The shipped layout reports none.

## Limits

Frames were rendered and checked with a software renderer (SwiftShader), which is slow but exact: it shows the real picture, not the real frame rate. The quality
ladder and its controller are simulated and unit-tested, but not timed on a physical GPU here. Under the software renderer the page starts on a lighter rung.

Model credits and licences: `CREDITS.md`. Design notes: `DESIGN.md`.
