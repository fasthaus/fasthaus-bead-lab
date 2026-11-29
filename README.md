# Fasthaus Bead Lab

**Pixel → bead → G-code.** Turn a pixel pattern (or any image) into raised beads on a woven, knit-textured wall, and export a print file for Bambu Lab printers.

**Status: beta, not yet print-tested.** The output has been checked against real Bambu Studio exports, but not yet printed. Print the calibration cup first.

## What it does
- **Pattern:** upload pixel art (1 pixel = 1 bead), or convert any photo or logo. Pixel grids in screenshots are detected automatically. You can then paint and edit the pixels.
- **Model:** use the built-in cup generator, or import an STL shell (cups, vases, lamp shades).
- **Wall:** a woven wave texture with a ribbed bottom band and a smooth rim band.
- **Beads:** set size, spacing, pause after each bead, and an anti-tail lift.
- **Varied bead sizes (new):** in Photo / logo mode choose *Shape* (bead size follows the room to the shape's edge, so tips taper and wide areas fill; for logos) or *Tone* (darker = bigger bead, like a halftone; for photos). Beads sit on a finer, optionally staggered grid, sized between a smallest and largest bead. Smaller beads use less plastic and pause for less time. A calibration cup prints a grid of bead sizes and pause times so you can choose settings.
- **Colour:** beads in the wall filament, or real AMS changes for multi-colour beads. Bead colours are read from the uploaded image (up to 3) and fill slots 2–4 automatically; a colour that matches the wall prints with slot 1. Each sample motif loads its own palette. Colour bands change the wall colour at set heights.
- **Export:** a Bambu `.gcode.3mf` that opens straight into Preview in Bambu Studio, or plain `.gcode`.

## Supported printers
| Printer | Nozzle | Multi-colour (AMS) |
|---|---|---|
| Bambu Lab P2S | 0.4 mm | yes |
| Bambu Lab A1 | 0.6 mm, 0.8 mm | yes (AMS lite) |

The start/end code, filament-change sequences and `.gcode.3mf` structure come from real Bambu Studio 02.08 exports for these printers.

## Sample motifs
Built-in samples: **UAE flag** (default; white wall with red, green and black beads), **Palm** (made from the Fasthaus palm logo with varied bead sizes, 1.2–1.9 mm), and the pixel motifs Camel, Dallah, Falcon, Wind tower, Sun, Dhow and Sadu band (Sand wall, Sadu red, Palm green, Dallah gold).

![UAE motifs](assets/uae-motifs.png)

## Use it
Open the site and pick a sample or upload an image. Choose your printer, nozzle and material, check the 3D preview and the checks panel, then click **Export**.

Settings, presets and any pasted start code are saved only in your own browser.

## Files
- `index.html`: the whole app (three.js is loaded from cdnjs and jsDelivr)
- `templates.json`: printer profiles taken from Bambu Studio exports
- `assets/`: Fasthaus logo, logomark, the motif preview sheet and the bead-size blueprint

---
Made for [Fasthaus](https://www.fasthaus.ae).
