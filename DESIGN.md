# Monsoon Works: design notes

## The idea

A village rain factory in one slab of earth. The "kettle" is a narrow-gauge steam locomotive in a brick engine shed; when it is stoked its plume builds into a
cloud, the cloud drifts over the paddy and pours, and the sun comes out on a wet, green field. The story is one loop of 56 s, so the cloud is made, spent and made
again. The slab is cut away on all four sides to show the soil under the yard (topsoil, mud, gravel, bedrock) and stands on a walnut plinth with a brass plaque, in
a soft studio with a contact shadow. The eye path runs shed, plume, cloud, paddy, road, tea corner, with the neem and palms framing the right and left.

The brief for this rebuild: nothing hand-made from primitives and nothing AI-generated. Every object is a captured or artist-made model, every surface a captured
material; what is authored here is the layout, the joins, the weather and the light.

## The slab (metres; y up; the camera sits at +x +z looking toward -x -z; screen right is +x and -z)

| Region | Extent | Notes |
|---|---|---|
| Slab | x -15..15, z -12..12, 2.7 m deep | cut away on all four sides down to the plinth |
| Plinth | 1.25 m margin, 0.95 m high | walnut, brass plaque |
| Engine shed | x -12.6..-6.6, z -11.6..-3.4 | brick piers, timber frame, clay tile roof; open on its +x side and its +z end; raised concrete pad |
| Track | x = -9.6, z -11.6..3.5, gauge 762 mm | ends at a buffer stop; ballast comes from the ground |
| Apron | x -6.25..-3.3, z -11.6..-2.9 | the working yard in front of the shed |
| Village road | z 6.3..9.5 | along x, with the pole line at z = 10.75 (x -12.6, -4.6, 3.4, 11.4) |
| Paddy | x 2.0..12.9, z -5.4..4.4 | two plots at yard level, ringed and divided (at x = 7.45) by bunds about 19 cm high |
| Rocky mound | centre (0.8, -10.4), 3.9 x 2.3 m | at the back |

## What is where (every piece is a real model)

| Place | Models |
|---|---|
| In the shed | BR 01 steam locomotive on the track; compressor, welding cart, drill press, tool cart, storage cart, generator, hand truck, propane tank, barrels, crates, tyre, rusted can |
| The road | auto rickshaw (faces +x), Vespa (faces -x), three timber-and-wire poles from the Poly Haven pole set |
| Tea corner (8.3, 10.85) | table, two folding stools, tea set, lantern, enamel pot, metal jug, jug, stool, potted plants, planter box |
| The back | rock faces, moss rocks, boulders, stump, dead trunk and a root; two coconut palms, a date palm, two banana plants, the neem (10.8, -7.7) |
| Ground cover | about 2,000 instanced plants: grass, fern, shrubs, periwinkle, dandelion, nettle, weed, plus scattered stones |
| The paddy | grass tufts used as rice seedlings (stubble when dry, upright green blades when the water is in) |

## Light and colour

* One warm late-afternoon sun (azimuth 68 degrees, elevation 44 degrees) that lights the faces the camera sees, plus the "Immenstadter Horn" HDRI for sky and
  reflections, warmed so the picture never goes blue. The sun dims and warms as the cloud thickens and comes back at the sun-break.
* Physically based materials throughout. The grade is ACES with a gentle S-curve and slightly lifted saturation, applied per supersample, then a light sharpen.
* The big plants are shot in bright light in their scans; the shader brings their greens and bark down to afternoon shade. Stones and soils darken and gloss as the
  rain wets them (porosity and sheen are set per material).

## Weather

* **Cloud.** A 3D density grid (68 x 31 x 56 cells of 0.5 m, rebuilt every frame on the CPU) is filled with lumps that grow out of the plume, then carved with
  tiling 3D noise in a half-resolution ray-march with short light taps toward the sun, so the cloud has a flat base, billowing tops and a dark underside in the
  storm. A baked sun-transmittance and sky-openness grid also shades the ground and the plants under it, so the cloud's shadow crosses the yard.
* **Steam.** A train of puffs, each a pure function of time (80 per loop, 11 s life), so no state is kept.
* **Rain.** 5,200 streaks inside a column that follows the cloud, wind-slanted; each drop falls in 0.7 s, so 80 falls fit the loop exactly. More drops appear as
  the downpour grows; a veil and lit mist live in the cloud volume; rings spread on the water and puddles.
* **Wetness.** A rain-swept capsule from where the first drops fall to the cloud's centre darkens and glosses everything inside it, and a drying front retreats at
  the end. Puddles gather on the road, and the paddy water rises to 9 cm inside its bunds, reflects a grey-silver rain sky and takes rain rings.
* **Wind.** Trees and plants sway in the shader with the wind of the storm.

## The loop

`story(t)` returns every signal as a pure function of t and is built so that t = 0 and t = 56 agree. The cloud is gone by 54 s and slips back to where it forms.
`qa/seam.mjs` compares more than 3,000 values (uniforms, lights, camera, the cloud grid's bytes) at both ends.

## Joins (nothing fused, floating or intersecting)

Every piece is placed from the numbers of the pieces it stands on: the shed walls from the pad, the beams from the piers, the roof from the beams; the track bed
from the ground; objects from the ground under their footprint (`ground: 'max'` for things that need a flat spot, `'min'` for rocks and anything on uneven ground,
with a stated `embed` so a base sits slightly in soil); things on tables from the measured tabletop. The placement registry feeds `audit()`, which checks every
item's bounding box against the slab, the ground under it and the shed's solids. After the last layout pass it reports nothing floating, sinking, overlapping or
outside. A close-up sweep (`qa/inspect.mjs`) then looks at each junction in the render: shed corners, the locomotive on its rails, wires and insulators, wheels on
the road, tea-corner legs, tree roots, rock bases, paddy bunds and the four slab edges. Things found and fixed that way: the generator and a container floating by
10 cm, a pot overlapping a pole, the coconut palm's crown poking into the cloud, orange flares in the cut-away (the rock-face model's texture is an unwrapped
atlas, so it was swapped for a tiling capture), dark leaf-shard "seedlings" in the paddy, and maroon stones (vertex colours).

## Quality ladder and budget

| Rung | Render scale | Multisampling | Ambient occlusion | Cloud steps | Plants drawn | Shadow map |
|---|---|---|---|---|---|---|
| eco (3x screens only) | 2x | 2 | off | 16 | 35% | 1024 |
| lite | native | 2 | off | 22 | 55% | 2048 |
| medium | native | 4 | 8 | 30 | 80% | 2048 |
| high | native, glow | 4 | 12 | 38 | 100% | 4096 |
| ultra | at least 1.5x, glow | 2 | 12 | 46 | 100% | 4096 |
| max | at least 2x, glow | 2 | 16 | 56 | 100% | 4096 |

The controller (`src/core/governor.js`) never goes below the screen's native pixel ratio, backs off only when a step buys frames, and climbs again when frames
allow. At the medium rung the scene is about 5 million triangles in 470 to 570 draw calls, depending on the moment of the loop, and about 6 million in about 585 calls at
high and above, where every plant is drawn (the neem's 1.1 million leaf triangles are thinned and drawn by GPU instancing; the shadow pass sees a third of them).

## Why it looks the way it does

* The camera is a locked three-quarter shot (azimuth 45, elevation 32, a long 20.5 degree lens) so the slab reads as a miniature without wide-angle distortion;
  zoom only moves the frame.
* Warm, not blue: the sky is tinted warm, the shadows are brown-grey, and water reflects grey-silver, so a wet scene stays earthy.
* No empty ground: the yard, road verge, paddy bunds and mound are planted and strewn with stones, roots and debris at the scale of the real thing, and the shed
  floor is full of working clutter.
