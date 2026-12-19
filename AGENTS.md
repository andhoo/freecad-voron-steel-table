# FreeCAD 1.1.1 macro — Voron 2.4 stalen tafel

## Runtime / verification
- Only runs inside the FreeCAD 1.1.1 GUI (Macro → run): imports `FreeCAD`, `FreeCADGui`, `Part` and Qt at module load, so plain `python` cannot load it. Entry point is `run_macro()` behind an `if __name__ == "__main__"` guard.
- No package, build, test, lint or typecheck config. Verify by running in FreeCAD, recomputing, and inspecting the model plus the `Spreadsheet::Sheet` named `Stuklijst` (created by `run_macro()`). `App.Console.PrintMessage` still logs the BOM, but this profile has `Std_ReportView=0` in `user.cfg`, so don't rely on the hidden Report view.
- Headless smoke test (verified): run `& "C:\Program Files\FreeCAD 1.1\bin\FreeCADCmd.exe" <script.py>`, where the script `exec(compile(src, macro_path, "exec"), {"__name__": "voron_macro", "__file__": macro_path})` and instantiates `VoronTafelParametrisch(obj, {})` directly — don't call `run_macro()` (dialog; `GuiUp=0` headless). Setting `__file__` matters: `_macro_map()` resolves the GD STEP next to the macro via `__file__`, else falls back to the MacroPath preference. Then `doc.recompute()`, call `_vul_stuklijst_blad(doc, obj.Stuklijst)`, and recompute again before `sheet.get(...)` works.
- Each run adds a fresh `Part::FeaturePython` object named `VoronTafel` to `App.ActiveDocument` (creates `Voron_Stalen_Tafel` if none); it does not update an existing object.

## Two file pairs must stay in sync
- Canonical: `Macro/3d printer tafel.FCMacro` + `Macro/Footmaster_Leveling casters_GD-40-S.stp`. `C:\Users\Opencode\Projects` is a junction to `D:\Users\andre\Projects`, so the same files appear under either drive.
- FreeCAD loads `%APPDATA%\FreeCAD\v1-1\Macro\3d_tafel.FCMacro` (different filename) and the GD loader reads the STEP next to that macro. Keep both copies byte-identical, or the GUI runs the old macro / loads no STEP. After editing the canonical macro, copy both files to `%APPDATA%\FreeCAD\v1-1\Macro\` (macro renamed `3d_tafel.FCMacro`; quote the canonical path — it has spaces). Check with:
  `(Get-FileHash "$env:APPDATA\FreeCAD\v1-1\Macro\3d_tafel.FCMacro").Hash -eq (Get-FileHash "D:\Users\andre\Projects\FreeCAD\v1-1\Macro\3d printer tafel.FCMacro").Hash`
  (same pattern for `Footmaster_Leveling casters_GD-40-S.stp`).

## Geometry invariants — do not "fix"
- `_haal_profiel_rechtop()` returns `(min(b,h), max(b,h), wand, r)`, so the largest profile dimension is always vertical (Z). `PROFIEL_BIBLIOTHEEK` intentionally stores some entries height-first (e.g. `50x30...` → `(30, 50, ...)`); keep that normalization and don't reorder tuples to match labels or trust their stored order.
- Members are built directly on world X/Y/Z with `Part.makeBox`, fillets, `cut` and `translate` — no `Placement` rotations, which caused the original tilting bug.
- `execute()` rebuilds `obj.Shape` as a compound (steel + hardware + wood) on every recompute. `Totale_Werkhoogte`, `Geschat_Staalgewicht_kg`, `Stuklijst` and `Materiaal_Faces` are computed, read-only results (`setEditorMode(..., 1)`).
- Keep property names and group prefixes (`1_Afmetingen` … `6_Samenvatting` plus `7_Weergave`); saved documents depend on them. `onDocumentRestored()` backfills `Stuklijst`, `Weergave` and `Materiaal_Faces` for older documents.
- `Leveling_Casters_GD` uses the real STEP caster: `_laad_gd_caster()` reads it once via `Part.read` into `_GD_CASTER_CACHE`, then `copy()` + `translate()` per leg. Mount face is Z=0 (`optimalBoundingBox().ZMax == 0`), but bbox X is asymmetric (-30.975…50, wheel trail) — translate as-is per leg; do not bbox-center/normalize.
- `maak_gelaste_moer()` builds an ISO 4032 hex nut (`MOER_MATEN`: across-flats/height/tap-drill) with its base at Z=0, welded on top of each end plate; the bolt comes from the caster/foot below. Nuts are steel, move with the plates, and are included in steel weight and BOM.
- Use `optimalBoundingBox()` for STEP height (70 mm); plain `BoundBox` is inflated to ~134.7 mm by B-spline control points. `Hoogte_Caster_Of_Voet` only affects `Stelvoeten`; `Schroefdraad_Maat` does not change the fixed STEP.
- `Combi_4x_Caster_Plus_4x_Steun` and `Combi_Steun_Offset` were removed; don't reintroduce them. Dimensions are mm; steel weight = total steel `Volume` / 1e6 × 7.85 kg. Enum values such as `Leveling_Casters_GD` and `M12` are persisted in documents — preserve them.

## Exploded view / BOM
- `Weergave` enum (`Samengevoegd` / `Explode`, group `7_Weergave`) only translates groups via `z_offset()` / `verschuif()` in `execute()`; never rotate or change dimensions. `EXPLODE_Z` orders the layers (both boards above their frame — `onderblad` at -60, `onderframe` at -180), `eindplaat` (plates + welded nuts) at -260 separate from legs/casters, and `montage` (casters/feet) at -420; `EXPLODE_XY` spreads the legs radially (XY only, no Z for the legs themselves), `EXPLODE_FRAME_XY` spreads front/back/left/right liggers in Y/X and `EXPLODE_DWARS_STAP` spreads crossbeams along their perpendicular axis. Toggling back rebuilds the original positions.
- The start dialog has `chk_explode` → `get_config()["Weergave"]`; the property stays editable in the Data tab.
- BOM rows are `onderdeel|profiel|aantal|lengte` in `obj.Stuklijst` (one row per unique type, including the GD caster). `_vul_stuklijst_blad()` creates/updates the `Spreadsheet::Sheet` `Stuklijst` with headers `Onderdeel | Profiel / materiaal | Aantal | Lengte (mm)`; a document recompute is needed before `get()` works in headless tests.
- `onChanged()` refreshes the sheet and appearance via `QtCore.QTimer.singleShot(0, ...)` in the GUI only; guard with `App.GuiUp`.

## Appearance
- `execute()` stores face counts in the read-only `Materiaal_Faces` (`7_Weergave`) property; it must not set appearance itself. `_pas_weergave_toe()` runs after `doc.recompute()` in `run_macro()` and via `QTimer` on `Shape` / `Materiaal_Faces` changes, because FreeCAD's view provider can reset per-face materials during recompute.
- `_pas_weergave_toe()` assigns per-face `ViewObject.ShapeAppearance` (FreeCAD 1.1) with a `DiffuseColor` fallback for older bindings; face counts must follow the compound order steel → hardware → wood. Reuse the shared `App.Material` objects instead of allocating one per face (4 STEP casters = 11,736 hardware faces, verified).
- `MATERIAAL_WEERGAVE` defines staal/hardware/hout; wood faces alternate two close tones (hence four reused materials). Set `ShapeColor`, `LineColor` and `DisplayMode = "Flat Lines"` before `ShapeAppearance`, never after.

## Dialog / compatibility
- `VoronTafelDialoog` tries PySide6, falls back to PySide2, and uses `exec_()`; keep both bindings working.
- The dialog exposes main dimensions, profiles, crossbeam counts, mounting, thread, board thicknesses and the `chk_explode` weergavetoggle. `Profiel_Dwarsbalken` silently mirrors `Profiel_Liggers` from the dialog. Change `Richting_Dwarsbalken`, `Hoogte_Onderframe`, `Hoogte_Caster_Of_Voet`, `Eindplaatjes_Aan`, `Eindplaat_Dikte`, `Onderblad_Plaatsing` and `Bovenblad_Oversteek` in the Data tab.
