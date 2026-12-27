---
name: scene-finish
description: Give a coded 2D or 3D scene, animation or game a finished look (realistic, storybook, graphic), or fix one that looks flat, fake or cheap. Also use to add a new look to the menu.
---

# Scene finish

"Make it look real" fails because it does not say what is missing. This skill picks a look, names what is missing, adds only the techniques that look needs, and proves each one earns its place.

**Works on** scenes built in code: three.js, WebGL, canvas, SVG, CSS, Blender scripts. On finished footage, only color, grain and glow are practical; say so.
**Does not fix** weak story, composition, modelling or acting. If one of those is the real problem, say so before adding effects.

## Method

1. **Pick one look** from the menu below. If the person has not named one, recommend one in a sentence with the reason. One shot has one look. A film may use two if each has a clear job.
2. **Get shape and framing right first.** View the scene with every effect off. The silhouette, focal point and camera must already read. Effects do not rescue plain boxes: detail in the models does much of the work.
3. **Show a still before motion.** Render one or two style frames and let the person pick or correct. If nobody is there to answer, choose one and say which.
4. **Name what is missing** under six headings: surface, light, depth, atmosphere, motion, finish. Write one plain line for each gap, such as "the cup floats: no contact shadow".
5. **Add techniques in this order:** light, surface, depth, atmosphere, motion, finish. Color grade comes last, because grading early hides lighting faults.
6. **Make every technique a switch.** Keep one settings object with an on/off flag and a strength for each. For interactive work, offer a small panel with All on and All off. For video, render the same frame with and without.
7. **Look at real frames.** Check a wide, a close moment, the fastest moment and the darkest moment. List faults, fix them, look again. Expect the first version with everything on to be wrong.
8. **Cut.** If switching a technique off changes nothing a viewer would notice, remove it.
9. **Hand over** the scene, the final settings to reuse in the next shot, what was cut, and what was not tested (for example, a real phone).

## Technique menu

| Need | 3D | 2D | Cost and advice |
|---|---|---|---|
| Light | Sky lighting (environment map) plus one main light that agrees with it | One light direction and color shared by every layer | Low. Biggest gain; do first |
| Light | Soft shadows | Offset, blurred shadow shapes | Medium. Limit the range |
| Surface | Procedural noise | Noise or grain texture | Low. Breaks up clean plastic |
| Surface | Normal maps | Painted or generated relief | Low |
| Surface | Roughness | Highlight shape and sharpness | Low. Needs sky lighting to show |
| Surface | Subsurface scattering | Warm edge color on thin parts | High if real. Fake it or skip it |
| Depth | Ambient occlusion | Darker edges where layers meet | Bake or fake it for static scenes |
| Depth | Depth haze, focus blur | Parallax, paler distant layers | Low to medium |
| Atmosphere | Light beams | Gradient shapes between layers | Fake with cones or sprites |
| Atmosphere | Particles: rain, dust, steam, spray | Same | Low to medium. Must react to the scene |
| Atmosphere | Planar reflection | Flipped, blurred, rippled copy | High in 3D. One surface, under half size |
| Motion | Motion blur | Smear shapes, directional blur | Protect the subject; reduce it on turns |
| Finish | Glow | Same | Only the brightest parts |
| Finish | Color grade, light grain | Same | Low. Always last |

## Looks

Each look is a card with the same fields. Follow its bans strictly: a look is defined as much by what it refuses.

### Realistic
- **Feels like:** a photograph or a live-action frame.
- **Best for:** products, food, places, vehicles.
- **Light:** sky lighting plus one motivated main light. Bright areas are small.
- **Surface:** noise, normal maps and varied roughness. Nothing perfectly clean.
- **Depth and air:** contact shadows, haze, slight focus blur.
- **Motion:** natural weight, motion blur on fast movement.
- **Finish:** gentle grade, light grain.
- **Banned:** outlines, pure black or white areas, even light from everywhere, glow on everything.
- **Pass test:** cover the subject. Does the empty set still look like a place?

### Storybook
- **Feels like:** an illustrated picture book you can move through.
- **Best for:** wide shots, world building, gentle humor.
- **Light:** two or three clean steps of shading. One cool color mood with one warm light that marks the focal point.
- **Surface:** flat color with very light texture. Shapes are chunky, rounded and slightly leaning.
- **Depth and air:** layered planes that get paler with distance.
- **Motion:** clear poses, a held beat, small secondary movement.
- **Finish:** soft and slightly muted.
- **Banned:** realistic reflections, fine surface noise, lens effects, many competing lights, busy detail behind the character.
- **Pass test:** shrink the frame to a thumbnail. Is there one clear shape and one warm spot?

### Graphic
- **Feels like:** a bold poster or an impact frame in anime.
- **Best for:** emotion, impact, close-ups, titles.
- **Light:** shadow is a flat shape, not a gradient.
- **Surface:** three to five flat colors, thick confident line.
- **Depth and air:** extreme crop, overlap and scale in place of haze.
- **Motion:** snappy, held frames, smears, hard cuts.
- **Finish:** clean, with optional print texture.
- **Banned:** gradients on the subject, realistic shadows, soft focus, filler shapes in the background.
- **Pass test:** does it still read in two colors?

## Adding a look

Add one only when a real project needs it and the existing looks cannot do the job. Then:

1. Collect two or three references. Describe what they share in your own words, and do not copy a living artist's or studio's signature work.
2. Make one style frame with the draft card, and get the person's approval.
3. Write the card with exactly the same fields, including bans and a pass test.
4. Raise the version number.

When the menu passes about six looks, move the cards into a `looks` folder, one file each, and keep only a short index here.

## Gotchas

- **Washed out:** main light or sky lighting too strong. Lower both before touching the grade.
- **One color everywhere:** haze, lights and grade share a hue. Give shadows and highlights different colors.
- **White hot spots:** too much light on a shiny surface. Lower the light, then raise roughness.
- **Mushy:** too much motion blur or glow. Halve both.
- **Objects float:** contact shadow missing.
- **Still looks cheap:** the models are too simple. Add detail to shapes, not effects.
- **Slow:** reduce reflections first, then shadows, then resolution. Report the frame rate and the device; never claim it runs well on a device that was not tested.

---

## Version history

- v0.1 — 2026-12-27 — Initial skill. Method used once, on a realistic 3D scene; the storybook and graphic looks and the 2D column are untested.
