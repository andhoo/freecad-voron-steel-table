# FreeCAD 1.1.1 macro — Voron 2.4 stalen tafel

## Runtime / verification
- Only runs inside the FreeCAD 1.1.1 GUI (Macro → run): imports `FreeCAD`, `FreeCADGui`, `Part` and Qt at module load, so plain `python` cannot load it. Entry point is `run_macro()` behind an `if __name__ == "__main__"` guard.
- No package, build, test, lint or typecheck config. Verify by running in FreeCAD, recomputing, and inspecting the model plus the BOM printed to the Report view via `App.Console.PrintMessage` (not stdout). Headless smoke tests work with `C:\Program Files\FreeCAD 1.1\bin\FreeCADCmd.exe -c "..."`, but exec the macro with `__name__` != `__main__` to skip the dialog.
- Each run adds a fresh `Part::FeaturePython` object named `VoronTafel` to `App.ActiveDocument` (creates `Voron_Stalen_Tafel` if none); it does not update an existing object.

## Two file pairs must stay in sync
- Canonical: `Macro/3d printer tafel.FCMacro` + `Macro/Footmaster_Leveling casters_GD-40-S.stp`. `C:\Users\Opencode\Projects` is a junction to `D:\Users\andre\Projects`, so the same files appear under either drive.
- FreeCAD loads `%APPDATA%\FreeCAD\v1-1\Macro\3d_tafel.FCMacro` (different filename) and the GD loader reads the STEP next to that macro. Keep both copies byte-identical, or the GUI runs the old macro / loads no STEP. Check with:
  `(Get-FileHash "$env:APPDATA\FreeCAD\v1-1\Macro\3d_tafel.FCMacro").Hash -eq (Get-FileHash "D:\Users\andre\Projects\FreeCAD\v1-1\Macro\3d printer tafel.FCMacro").Hash`
  (same pattern for `Footmaster_Leveling casters_GD-40-S.stp`).

## Geometry invariants — do not "fix"
- `_haal_profiel_rechtop()` returns `(min(b,h), max(b,h), wand, r)`, so the largest profile dimension is always vertical (Z). `PROFIEL_BIBLIOTHEEK` intentionally stores some entries height-first (e.g. `50x30...` → `(30, 50, ...)`); keep that normalization and don't reorder tuples to match labels or trust their stored order.
- Members are built directly on world X/Y/Z with `Part.makeBox`, fillets, `cut` and `translate` — no `Placement` rotations, which caused the original tilting bug.
- `execute()` rebuilds `obj.Shape` as a compound (steel + hardware + wood) on every recompute. `Totale_Werkhoogte` and `Geschat_Staalgewicht_kg` are computed, read-only results (`setEditorMode(..., 1)`).
- Keep property names and group prefixes (`1_Afmetingen` … `6_Samenvatting`); saved documents depend on them.
- `Leveling_Casters_GD` uses the real STEP caster: `_laad_gd_caster()` reads it once via `Part.read` into `_GD_CASTER_CACHE`, then `copy()` + `translate()` per leg. Mount face is Z=0 centered at (0,0), so no normalization is needed.
- Use `optimalBoundingBox()` for STEP height (70 mm); plain `BoundBox` is inflated to ~134.7 mm by B-spline control points. `Hoogte_Caster_Of_Voet` only affects `Stelvoeten`; `Schroefdraad_Maat` does not change the fixed STEP.
- `Combi_4x_Caster_Plus_4x_Steun` and `Combi_Steun_Offset` were removed; don't reintroduce them. Dimensions are mm; steel weight = total steel `Volume` / 1e6 × 7.85 kg. Enum values such as `Leveling_Casters_GD` and `M12` are persisted in documents — preserve them.

## Dialog / compatibility
- `VoronTafelDialoog` tries PySide6, falls back to PySide2, and uses `exec_()`; keep both bindings working.
- The dialog only exposes main dimensions, profiles, crossbeam counts, mounting, thread and board thicknesses. `Profiel_Dwarsbalken` silently mirrors `Profiel_Liggers` from the dialog. Change `Richting_Dwarsbalken`, `Hoogte_Onderframe`, `Hoogte_Caster_Of_Voet`, `Eindplaatjes_Aan`, `Eindplaat_Dikte`, `Onderblad_Plaatsing` and `Bovenblad_Oversteek` in the Data tab.
