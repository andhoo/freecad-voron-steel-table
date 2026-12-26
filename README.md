# freecad-voron-steel-table

> **Note:** Work in progress / not yet physically built.

A parametric [FreeCAD](https://www.freecad.org) macro that generates a steel
table frame for a Voron 3D printer: legs, upper/lower frames, crossbeams,
end plates with welded hex nuts, mounting (STEP caster or levelling feet),
and wooden top/lower boards — as an editable, sketch-based part tree.

<p align="center">
  <img src="images/assembled.png" alt="Assembled Voron steel table in FreeCAD, showing the part tree" width="100%">
  <br><em>Assembled steel table with wooden boards and GD levelling casters</em>
</p>

## Requirements

- FreeCAD 1.1.x (developed and verified on 1.1.1; FreeCAD 26.3 is expected
  to work but is not yet tested). The macro runs in the FreeCAD GUI
  (Macro → run); plain Python cannot load it.

## Installation

1. Copy these two files together into your FreeCAD Macro folder
   (on Windows with FreeCAD 1.1: `%APPDATA%\FreeCAD\v1-1\Macro\`):
   - `3d printer tafel.FCMacro`
   - `Footmaster_Leveling casters_GD-40-S.stp`
2. In FreeCAD, open **Macro → Macros…**, select the macro and run it.
3. Set the main dimensions and options in the start dialog and confirm.

<p align="center">
  <img src="images/start-dialog.png" alt="Macro start dialog with dimensions, profiles and mounting options" width="340">
  <br><em>Start dialog: main dimensions, profiles, mounting and board thicknesses</em>
</p>

The STEP caster is loaded from the folder next to the macro file, so keep
both files together after copying.

## What you get

- A `Voron_Stalen_Tafel` part container with one PartDesign body per physical
  part (legs, beams, crossbeams, end plates, hex nuts, feet/casters, boards),
  each built from a fully constrained sketch.
- A **`Parameters` VarSet**: edit dimensions (`Length_X`, `Depth_Y`,
  `Height_Z`, …), tube profiles, thread size and board thicknesses there —
  or open a sketch and edit its named constraints. Everything updates on
  recompute.
- Dimensions in millimetres; steel weight is estimated from the steel volume
  (× 7.85 kg).
- Mounting options under the legs: real Footmaster GD-40-S levelling caster
  (STEP), parametric levelling feet, or end plate only.
- Top board mounted per leg: welded steel top plate with a hex nut
  underneath, flat washer, cylindrical socket-head screw in a counterbore
  and a plastic cover cap flush with the board surface (Misumi MTCS style).
- A **`Stuklijst` spreadsheet** (parts list) with quantities and lengths,
  kept in sync with the geometry, plus total working height and estimated
  steel weight on the `Samenvatting` object.

## Exploded view

Set **`Parameters.Explode`** between 0 (assembled) and 1 (fully exploded).
Every part's placement is expression-driven, so scrubbing this one value
spreads the boards, frames, end plates and casters apart — no need to
re-run the macro.

<p align="center">
  <img src="images/exploded-view.png" alt="Exploded view of the table in FreeCAD with the part tree and Parameters panel visible" width="100%">
  <br><em>Exploded view at Explode = 0.30 — every part is a separate body in the tree</em>
</p>

Thin grey guide lines along each mounting stack show how the parts belong
together (they are hidden inside the parts when assembled). The macro also
creates an A3 TechDraw page ("Exploded view") with an isometric exploded
snapshot, centre lines and numbered balloons matching the parts list; the
casters are simplified blocks on that page. Regenerate the macro to refresh
the drawing after changing dimensions.

## Notes

- The greyed-out parameters in the VarSet (`Num_Crossbeams_Upper/Lower`,
  `Crossbeam_Direction`, `Mounting_Type`, `LowerBoard_Placement` and the
  board/end-plate on/off switches) are fixed at generation time: they
  decide which bodies are created. Change them by re-running the macro.
- Tube profiles always stand upright: the largest profile dimension is
  vertical.
- `AGENTS.md` contains implementation notes for developers/agents working
  on this code.

## License

Copyright (c) 2026 Andre Hoogendoorn. Licensed under the
[Creative Commons Attribution-NonCommercial 4.0 International](https://creativecommons.org/licenses/by-nc/4.0/)
(CC BY-NC 4.0) — see [LICENSE](LICENSE). You may use, modify and share
this macro for noncommercial purposes, with attribution. Commercial use
requires separate permission from the author.

Voluntary donations are welcome, but are never required for use and grant
no additional rights.
