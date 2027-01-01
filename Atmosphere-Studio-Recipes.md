# Atmosphere Studio
Field guide for games and digital art · Edition 1 · January 1, 2027

## Standing direction — “Make it prettier”

The artist chooses the look. The person or AI making the scene chooses the techniques. Run the entire 12-point review below without asking the artist to name effects. Start with the biggest visual weakness. Preserve the approved composition, character identity, art direction and gameplay. Compare before and after from the same camera at the same moment. Keep changes that help the eye find the subject. Leave irrelevant effects off.

First look at the picture small. Can you see the subject, the direction of light and the distance between planes? Fix those first. Inspect surfaces at full size afterward. If the scene moves, watch a camera pass for shimmer, sliding textures and frame drops.

## 01 / Cloud Studio
Reference  •  Cloud Lab by Lovis Odin, first recording at 09-19-06. Companion file  •  [Cloudroom](index.html)

1. Block out the silhouette with a low bank of overlapping spheres, offset towers and smaller edge forms. Blend distances with a smooth minimum.
2. Break up the boundary with seeded 3D noise, from broad billows down to fine wisps. Animate the noise slowly. Convert signed distance into a soft density field.
3. March each camera ray through the volume. For step length d and extinction k, opacity is 1 − exp(−density × k × d). Accumulate front to back, weighting by remaining transmission. Stop when nearly opaque.
4. Sample from each occupied point toward the sun. More cloud along that path means deeper shade. Approximate bounced light with several attenuation rates. Let sky fill tint the shadows. Boost forward scattering when looking toward the sun.
5. Look for a luminous rim on the sunward side, readable shadow detail and a coherent silhouette. Match sun direction to landscape shadows and water glints.

Apricot Dusk starting preset for Cloudroom, with extra framing room

```json
{"seed":17,"height":1,"detail":1,"density":10,"angle":117,"elevation":16,"warmth":1,"bounce":0.87,"zoom":0.87,"time":0}
```

Save settings beside the exported image. Use transparent PNG layers for artwork or distant game skies. For moving clouds use the WebGL 2 renderer with a reduced-resolution buffer and check performance. Other engines need a shader port.

## 02 / The 12-point visual review
Reference  •  Boat rally recording at 09-39-43, January 1, 2027. The terms follow the visible captions in order. The directions are our own translation. Times are approximate. The reel does not supply the original prompts or project settings.

| Time | Technique | How to direct the picture |
|---|---|---|
| 00:07 | Procedural noise | Shape broad terrain first. Break up uniform banks, rock and vegetation with smaller variations. Keep resting places for the eye. |
| 00:10 | Normal maps | Give small ripples and bark relief by changing how light catches them. Use actual geometry for waves that change the outline. |
| 00:13 | Roughness map | Control the spread of highlights. Let wet stone catch tighter reflections than dry stone. Check the result at a grazing angle. |
| 00:16 | Ambient occlusion | Reduce indirect fill in tight gaps, under roots and around contact points. Back off if objects develop dirty outlines. |
| 00:20 | HDRI sky | Use a high-dynamic-range environment for sky color, fill and reflections. Match the sun position and avoid getting two sets of highlights. |
| 00:23 | Soft shadows | Anchor objects with crisp contact shadows that soften as they extend away. Preserve patterns of light between branches. |
| 00:26 | Planar reflection | Mirror the scene across calm water and distort it with ripples. Let reflections strengthen at shallow viewing angles. For rough seas or slow devices try a sky reflection first. |
| 00:29 | Subsurface scattering | Let light pass through thin leaves or petals when backlit. A two-sided foliage shader can approximate this. Preserve dark branches. |
| 00:32 | Particles | Tie spray to hull speed and water contact, mist to falls, pollen to wind. Let particles disperse and fade. Keep the subject visible. |
| 00:35 | Volumetric light | Let haze reveal light where trees or clouds interrupt it. Separate distant layers while preserving foreground contrast. |
| 00:40 | Motion blur | Think shutter speed and panning. Let nearby scenery streak past a tracked subject. Protect the interface and offer an off switch. |
| 00:42 | Color grade | Set exposure and white balance, protect bright reflections, then shape contrast and color. Check neutral surfaces and skin before committing. |

## Applying the review

**Island Legends** — Start at the normal strategy camera. Separate shallow turquoise water from deeper channels, anchor buildings with contact shade and reserve the strongest glints for open water. Keep paths, units and shorelines legible. Leave blur off in the overhead view. Save fine spray and leaf transmission for walk mode.

**Painted Forest** — Frame a backlit tree against a distant ridge. Use cool sky fill, warm transmitted light in the canopy and progressively lighter distant values. Let the player’s selected shutter speed govern streaking in the photograph. Check fast and slow exposures from a tripod.

**Digital artwork** — Keep the approved silhouette and perspective. Use separate editable layers for contact shade, reflections, atmospheric depth and final grade. Mask the grade away from colors that must stay accurate. At print size check for halos and repeating textures.

## Carry into another project

Give this file to the collaborator or coding assistant with the scene. Say “Use Atmosphere Studio. Make it prettier.” Save the original view, changed view, preset, camera, time of day and any performance measurements together. This guide describes the review process. Only the cloud prototype has accompanying rendering code in this edition.
