# Millora CNC DXF & Cabinet Cut-List Samples (`4×8` Plywood · 10-Layer R12)

Free, production-grade sample cabinet deliverables exported directly from **[Millora 3D Studio](https://millora3d.com)** — open them in **AutoCAD, VCarve Pro / Aspire, Fusion 360, QCAD, SketchUp, or Excel** to inspect layer organization, edge-banding deductions, and multi-material sheet nesting before starting your own build.

Want to resize these exact cabinets to your own wall width, ceiling height, beams, or `1220×2440 mm` / `48"×96"` stock sheets?  
Open either `.json` file directly in **[millora3d.com/studio](https://millora3d.com/studio)** (`Export Pack → Import .json`) — **free to design & edit in your browser, no account required**.

---

## Included Sample Projects (CC0 Public Domain)

| Sample Folder | Cabinet Type | Overall Size (`in` / `mm`) | Nested `48"×96"` (`3/4"`) Sheets | Included Files | Live Editable Designer |
|---|---|---|---|---|---|
| [`01-master-wardrobe-4x8/`](./01-master-wardrobe-4x8/) | Master Built-In Wardrobe (White Oak carcass + Matte White fronts + 2 fluted glass doors + 4 drawers) | `94 1/2" W × 94 1/2" H × 23 5/8" D` (`2400 × 2400 × 600 mm`) | **6 Carcass** (`80%`) + **3 Fronts** (`52%`) + **2 Outsourced Glass Doors** (`47` wood panels) | 10-Layer `.dxf`, 3-Section `.csv`, HD 3D `.png`, 2D Cut Diagram `.png`, `.json` | [Wardrobe Designer →](https://millora3d.com/wardrobe-designer) |
| [`02-hollow-coffee-bar-sideboard-4x8/`](./02-hollow-coffee-bar-sideboard-4x8/) | Hollow Open-Side Coffee Bar Sideboard (Walnut carcass + Matte White fronts + 4 fluted glass upper doors + open pass-through counter) | `86 5/8" W × 92 1/2" H × 17 11/16" D` (`2200 × 2350 × 450 mm`) | **5 Carcass** (`75%`) + **2 Fronts** (`44%`) + **4 Outsourced Glass Doors** (`40` wood panels) | 10-Layer `.dxf`, 3-Section `.csv`, HD 3D `.png`, 2D Cut Diagram `.png`, `.json` | [Coffee Bar Designer →](https://millora3d.com/coffee-bar-sideboard-designer) |

---

## Visual Preview

### 1. Master Built-In Wardrobe (`01-master-wardrobe-4x8`)
![Master Built-In Wardrobe 3D Render](./01-master-wardrobe-4x8/wardrobe-4x8-3d-render.png)
![Master Built-In Wardrobe 4x8 Cut Diagram](./01-master-wardrobe-4x8/wardrobe-4x8-cut-diagram.png)

### 2. Hollow Open-Side Coffee Bar Sideboard (`02-hollow-coffee-bar-sideboard-4x8`)
![Hollow Coffee Bar Sideboard 3D Render](./02-hollow-coffee-bar-sideboard-4x8/coffee-bar-4x8-3d-render.png)
![Hollow Coffee Bar Sideboard 4x8 Cut Diagram](./02-hollow-coffee-bar-sideboard-4x8/coffee-bar-4x8-cut-diagram.png)

---

## 10-Layer CNC DXF (`R12 / AC1009`) Standard

All `.dxf` files in this repository are **100% pure ASCII AutoCAD R12 (`AC1009`)** for maximum compatibility across CAM & CAD software (VCarve Pro, Aspire, Fusion 360, AutoCAD, LibreCAD, QCAD, SketchUp, and industrial panel saws):

| Layer Name | Purpose | Typical CAM / Shop Usage |
|---|---|---|
| `01_SHEET_OUTLINE` | Outer raw stock boundary (`48"×96"` or `1220×2440 mm`) | Sheet setup & zeroing reference |
| `02_TRIM_BORDER` | Perimeter trim allowance (squaring margin) | Skip or perimeter facing pass |
| `03_PART_CUTOUT` | Closed rectangular panel toolpaths (`P01..Pxx`) | Profile cut (outside) with saw/bit kerf |
| `04_EDGE_BAND` | Exposed edge-banding indicators per edge | Shop edge-bander operator reference |
| `05_GRAIN_ARROW` | Wood-grain orientation arrows on panels `>= 45 mm` | Veneer / grain matching verification |
| `06_PART_LABEL` | Part ID, name & net cut dimensions | Engraving / label printing / visual QC |
| `07_USABLE_OFFCUT` | Shaded salvageable offcut rectangles | Save for future drawer parts / fillers |
| `08_DEFECT_ZONE` | Marked knot / blemish avoidance zones | Visual verification around sheet defects |
| `09_SAW_PATH` | Guillotine panel-saw cut sequence lines | Table saw / beam saw sequential rip & crosscut |
| `10_TITLE_BLOCK` | Sheet index, material group, utilization & legend | Drawing control & material separation |

> **Strict Multi-Material Nesting**: Notice that **Carcass panels** (White Oak / Walnut) and **Door Fronts** (Matte White) are never mixed onto the same sheet — each material group gets its own labeled sheet sequence (`C#1..` vs `D#1..`), while slim-frame **Fluted Glass Doors** are automatically separated into the outsourced hardware/glass section of the BOM CSV.

---

## How to Customize These Plans for Your Own Room

1. Visit **[millora3d.com/studio](https://millora3d.com/studio)** (runs in any desktop or mobile browser, zero login).
2. Click **Export Pack → Import `.json`** and select either `wardrobe-4x8-project.json` or `coffee-bar-4x8-project.json`.
3. Adjust overall wall width, ceiling height, soffit beam, wall outlets, finishes, or switch between **Imperial (`in` / `48"×96"`)** and **Metric (`mm` / `1220×2440 mm`)**.
4. Inspect live **10-point clearance checks**, **2D ⇄ 3D fly-in part locator**, and **transparent DIY vs showroom cost estimate** for free.

More dedicated planners:
- [Cabinet Cut List Optimizer (`4×8` & `1220×2440`)](https://millora3d.com/cabinet-cut-list-optimizer)
- [Built-In Wardrobe Designer](https://millora3d.com/wardrobe-designer)
- [Coffee Bar & Hollow Sideboard Designer](https://millora3d.com/coffee-bar-sideboard-designer)
- [Cabinet Cost Calculator](https://millora3d.com/cabinet-cost-calculator)

---

## License

The sample drawings, DXF files, CSV cut lists, and JSON project definitions in this repository are dedicated to the public domain under **[CC0 1.0 Universal](./LICENSE)**. Always verify your site measurements, scribe fillers, and actual sheet thickness before making final cuts.
