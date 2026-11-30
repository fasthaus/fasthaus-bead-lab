# Fasthaus Bead Lab

**Pixel → bead → G-code.** Turn a pixel pattern (or any image) into raised beads on a woven, knit-textured wall, and export a print file for Bambu Lab printers.

**Status: beta, not yet print-tested.** The output has been checked against real Bambu Studio exports, but not yet printed. Print the calibration cup first.

## What it does
- **Pattern:** upload pixel art (1 pixel = 1 bead), or convert any photo or logo. Pixel grids in screenshots are detected automatically. You can then paint and edit the pixels.
- **Model:** use the built-in cup generator, or import an STL shell (cups, vases, lamp shades).
- **Wall:** a woven wave texture with a ribbed bottom band and a smooth rim band.
- **Flat panel mode:** section 2 has a *Flat panel* option — a flat plaque printed standing, with a wedge foot and a brim, for portraits and signs. The front face is plain and carries the beads; import an image (Halftone works well) and it fills the front at the exact bead grid. It prints as a single-wall shell, so a wide flat front may flex — keep it standing with the foot and brim.
- **No seam:** above the base the wall prints as one continuous spiral (like vase mode), so there is no seam line, and the rim finishes with a level lap. Un-retracts are folded into moving extrusions, so no blobs land on the outside face. Turn off *Spiral wall* in Wall texture to go back to an aligned seam.
- **Design scale:** in 3 · Placement, makes the design bigger or smaller on the wall (25–300%). By default bead sizes and spacing scale with it, so the design keeps the same beads and layout, just zoomed; the page warns when beads go below what the nozzle can form or above what the calibration cup tests. Untick *Scale beads and spacing with the design* to keep bead size fixed and redraw the design with more or fewer beads instead.
- **Rotate on bed (Z):** in 3 · Placement, rotate the whole model 0/90/180/270° about the vertical axis — handy for which way a panel faces or to reposition on the plate.
- **Reset per section:** every numbered section has a Reset button that returns just that section to its defaults (keeping your printer and nozzle, with their presets applied again). A toast offers Undo.
- **Beads:** set size, spacing, pause after each bead, and an anti-tail lift.
- **Bead height:** beads build up over several layers (2 on the 0.4/0.6 nozzles, 3 on the 0.8) so they protrude from the wall instead of being a single-layer nub. Set *Bead height* in 5 · Beads; the total plastic per bead is unchanged, it's just taller and less squashed.
- **Single nozzle & colour:** every printer here has one nozzle, so each AMS colour change is a full cut-and-flush. For a scattered design, *Beads in wall filament* prints clean raised beads with no changes; the tool now warns when AMS would mean many changes and suggests keeping AMS for a few colour bands.
- **Varied bead sizes (default for imports):** imported images are turned into *Halftone* beads on a square grid, sized to fit the wall: full beads inside the shape, smaller beads where the outline only partly covers a bead, and darker = bigger in photos. Pixel art is redrawn without its grid first. *Shape* (size follows the room to each colour area's edge) and *Equal* are still available, and so is a staggered grid. Smaller beads use less plastic and pause for less time.
- **Prime tower (AMS):** after every filament change the nozzle goes to a small tower beside the part, primes and wipes there, then hops to the bead retracted. The flush ooze and the first unsteady extrusion stay off the model. The tower is sized for the colours per layer (16–32 mm), placed where the bed has room, and stops at the last change. While it is being built the spiral breaks once per layer at the seam point (the panel's end edge). In 6 · Colour it is *Auto* by default: on for flat panels and for small or sparse beads, off for cups with big, plentiful beads (the strawberry cup printed clean without one), which keep the unbroken spiral. *On* and *Off* force it either way.
- **Colour:** beads in the wall filament, or real AMS changes for multi-colour beads. Bead colours are read from the uploaded image (up to 3) and fill slots 2–4 automatically; a colour that matches the wall prints with slot 1. Each sample motif loads its own palette. Colour bands change the wall colour at set heights.
- **Export:** a Bambu `.gcode.3mf` that opens straight into Preview in Bambu Studio, or plain `.gcode`.

## Supported printers
| Printer | Nozzle | Multi-colour (AMS) |
|---|---|---|
| Bambu Lab P2S | 0.4 mm | yes |
| Bambu Lab A1 | 0.6 mm, 0.8 mm | yes (AMS lite) |

The start/end code, filament-change sequences and `.gcode.3mf` structure come from real Bambu Studio 02.08 exports for these printers.

## Sample motifs
Built-in samples, printed as halftone beads on a 2 mm grid: **UAE flag** (default; white wall with red, green and black beads), **Palm** (from the Fasthaus palm logo) and **Camel**.

![Samples](assets/samples.png)

## Use it
Open the site and pick a sample or upload an image. Choose your printer, nozzle and material, check the 3D preview and the checks panel, then click **Export**.

Settings, presets and any pasted start code are saved only in your own browser.

## Files
- `index.html`: the whole app (three.js is loaded from cdnjs and jsDelivr)
- `templates.json`: printer profiles taken from Bambu Studio exports
- `assets/`: Fasthaus logo, logomark, the motif preview sheet and the bead-size blueprint

---
Made for [Fasthaus](https://www.fasthaus.ae).
