# 23-Digit Abacus with Adjustable Resistance (Prototype)

[日本語](README_jp.md)

> **⚠️ This prototype has not been printed or tested.** All weight and strength figures are calculated. Until a one-column sample has been checked, do not print the whole abacus or give it to a school or user. For normal use, print [ver. 2026](../../README.md).

Bead resistance can be set to one of five steps, separately for each column. This addresses [issue #2](https://github.com/MrBearing/OpenTactileAbacus/issues/2).

![Overview](images/overview.png)

## How It Works

The bead shape, column pitch (13.5 mm) and tilting motion are the same as in ver. 2026. Each column gains one spring strip and one slider below its beads.

1. Pulling the tongue at the back by one step (2.4 mm) makes the slider's peaks raise the spring strip by 0.2 mm.
2. The strip's arms bend and press harder on the underside of the beads.
3. Friction rises at the bead's underside and at its two side pivots, so the beads feel heavier.

The number of dots showing is the current step, and can be read by touch. Return every column to step 1 when not in use, because the springs lose force if left at step 5.

| Item | Calculated value |
|---|---|
| Bead resistance added by the spring | about 5.5 gf at step 1, about 19 gf at step 5 |
| Spring arm strength (pressed with 1.7 N) | safety factor 1.78 |
| Spring strip pulled with 90 N | safety factor 1.6 |
| Slider pulled with 90 N | safety factor 1.6 (coarse analysis, for reference only) |

- The friction coefficient is assumed to be 0.3. Friction already present in the bead pivots is not included.
- With poor print quality, every strength case is calculated to fail before its target load.
- Drops, long-term loss of spring force, and the holding strength of the dovetail and lock bars have not been calculated.

Overall size is about 324 × 106 × 29 mm.

## Files

| File | Quantity | Material |
|---|---|---|
| `stl/frame_beads_left.stl`, `stl/frame_beads_right.stl` | 1 each | PLA |
| `stl/spring_preload_0.4mm.stl` | 23 | PETG, 0.1 mm layers |
| `stl/slider.stl` | 23 | PETG |
| `stl/lock_bar_left.stl`, `stl/lock_bar_right.stl` | 1 each | PETG |
| `stl/spring_preload_0.3mm.stl`, `stl/spring_preload_0.5mm.stl` | for tuning | PETG, 0.1 mm layers |

- `3mf/`: the parts above laid out on three 256 mm square plates
- `step/23digits_adjustable_resistance.step`: CAD data of the assembled abacus

It takes about 306 g of PLA and 101 g of PETG, plus supports. No screws or other bought parts are used.

## Print Settings

The 3MF files carry only the layout, wall count, infill, layer height and whether the frame has supports. **Set these yourself in the slicer:**

- **Slice gap closing radius:** `0.02 mm`. A larger value fuses the beads to the frame.
- **Support interface for the frame:** assign Bambu Support For PLA/PETG and set the top Z distance to `0 mm`. Do not use `0 mm` without this support material.

## Test One Column First

1. With the slicer's cut tool, cut off about 20 mm (one column) from the outer end of the left frame, and the same length from the outer end of the left lock bar. Print one spring strip and one slider.
2. Assemble the column as described below.
3. Check that each step feels heavier, and that beads do not fall over by themselves at step 1. If not, try the strip with 0.3 mm (lighter) or 0.5 mm (heavier) preload. The 0.5 mm strip is calculated to touch the beads as it goes in, so do not force it if it is tight.
4. Wearing eye protection, tie a cord to the tongue at step 5 and pull slowly with a scale up to 9 kg (about 90 N).
5. Move the slider from step 1 to step 5 and back 50 times.

If anything pulls out, shifts or cracks, revise the design instead of printing the whole abacus.

## Assembly

1. From the underside, remove all supports in the channels and below the beads.
2. Wear eye protection and rest the frame on a table so it cannot move. Insert a flat-head screwdriver about 3 mm wide into the hole at the bottom of each bead and rock it back and forth to break the print bonds. Keep your hands out of the blade's path. **Do this before fitting any spring strips.**
3. Lay the right frame on a table and lower the left frame straight down onto it to join the dovetails.
4. Place a spring strip on a slider, line them up at step 1, and push both together into the channel from the back until they stop. Repeat for all 23 columns.
5. With every column at step 1, insert the short lock bar from the left and the long one from the right. Keep the split end outward and push until it clicks.
6. Move every column from step 1 to step 5, then pull each tongue firmly at step 5. Do not use the abacus if any strip comes out or a bar moves.

To take it apart, squeeze the bar's split end through its hole with a thin screwdriver and push the bar outward.

## Safety

- Not for children under 3. Beads and broken pieces are small enough to swallow. Always supervise anyone who puts objects in their mouth.
- Stop using it at once if you find a crack, a break or a loose part.
- Before giving it to users, have someone qualified in product safety check the design and the printed abacus.
- Please also read the [Disclaimer](../../DISCLAIMER.md).
