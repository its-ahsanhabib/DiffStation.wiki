# Viewing non-text files

Instead of "Binary files differ", DiffStation shows the version before and after a change of these files. It works in Changes, History, Files, Compare and Stashes, and when [resolving conflicts](Resolving-Conflicts). For files that are also text (SVG, DXF, draw.io, KiCad, EasyEDA, ASCII Altium files), the text diff is one click away: **Text**.

Common controls:

- **Side by side**, **Swipe** (drag a handle across the two versions) and, for drawings and boards, **Overlay**;
- both versions **zoom and move together**: wheel, **+ / −**, **Fit**, drag;
- a dark, light or checkerboard background.

Files stored with **Git LFS** say so, since the repository only has a pointer to them.

## Images

PNG, JPEG, GIF, WebP, AVIF, SVG, BMP and ICO, with each version's size. Images over 20 MB load when you ask.

## PDFs

Every page before and after, in one scrolling list with page N next to page N. Pages whose text changed, and pages added or removed, are marked, and **↑ / ↓** jump between them. Pages are drawn as they scroll into view, so long PDFs stay quick. JavaScript inside a PDF never runs.

## DXF drawings

2D drawings in the drawing's own coordinates. The **overlay** shows what's only in the old version in red, what's only in the new one in green, and dims the rest.

Beside the drawing is a list of what changed, entity by entity: added, removed, changed (moved, reshaped, edited text, a block whose contents changed) and restyled (another layer, color or line type), plus changed layers. Pick one to zoom to it. Entities are matched by their geometry, so a file saved again with new handles shows no changes. DWG files aren't drawn yet.

## draw.io diagrams

`.drawio` files (diagrams.net), compressed or not, one page at a time; the page list says which pages changed. Shapes and connectors that were added, removed or changed are outlined in green, red and amber, and listed with what changed (text, position or size, colors, connections). Pick one to zoom to it.

Nothing in a diagram can run or load anything. Shapes from draw.io's extra libraries are drawn as plain boxes.

## KiCad schematics and boards

`.kicad_sch`, `.kicad_pcb` and KiCad 4–5 `.sch` files are drawn by DiffStation itself, with the reader and painters of [KiCanvas](https://github.com/theacodes/kicanvas), so **KiCad doesn't need to be installed**. An old `.sch` gets its symbols from the project's cache library (`<project>-cache.lib`) in the same commit; `.sch` files from other tools stay text.

Boards show one picture per layer. Switch layers on and off, and see which layers changed (**Changed** shows only those). A schematic is drawn from that one file, so a sub-sheet of a hierarchy may show references as `R?`.

## EasyEDA schematics and boards

DiffStation draws these itself, so EasyEDA isn't needed:

- **EasyEDA Standard** documents (`.json`, recognised by what's inside them);
- **EasyEDA Pro** projects (`.epro`) and loose Pro files (`.esch`, `.epcb`, `.esym`, `.efoo`).

You get the same comparison as for KiCad, plus:

- a **picker** for the sheets and boards in a file, marking those that changed, were added or were removed;
- a list of **parts** that were added, removed, changed (value, footprint) or moved. Pick one to zoom to it.

A sheet or board from an **unpacked Pro project** (with `project.json`, `SYMBOL/` and `FOOTPRINT/` beside it) is drawn with its parts' symbols and footprints, read from the project as it was in the same commit.

Pro keeps poured copper outside the board's file, so a pour is drawn as a dashed outline. Images and 3D models are left out.

## Altium schematics and boards

DiffStation draws Altium schematic sheets (`.SchDoc`) and boards (`.PcbDoc`) itself, so Altium Designer isn't needed. Both ASCII and binary files work. They are read with [altiumts](https://github.com/tscircuit/altiumts), an open-source (MIT) library.

Circuit Studio boards (`.CSPcbDoc`) are drawn too, the same way. Circuit Studio keeps its schematics as ordinary `.SchDoc` files.

You get the same comparison as for EasyEDA files:

- **Side by side**, **Swipe** and **Overlay** (red: only before, green: only after);
- on a board, one switch per layer, with the board's own layer names (Top Layer, Top Overlay, Mechanical 13…). Copper, silkscreen and the board outline are shown at first; **All** shows the rest;
- a list of **parts** that were added, removed, changed (comment, footprint) or moved. Pick one to zoom to it.

Good to know:

- altiumts is young, so an unusual board can come out with something missing. The text diff of an ASCII file is still one click away.
- A big board takes a few seconds per version to draw (about 4–5 seconds for a 9 MB four-layer board).
- The frame is the board outline stored in the file. Some boards store an outline much larger than the board you see.
- A part's comment is often blank on a board; its designator, footprint and position are there. On a sheet, `=Value`-style comments are filled in from the part's parameters.
- Libraries (`.SchLib`, `.PcbLib`, `.IntLib`) and project files (`.PrjPcb`) aren't drawn.
