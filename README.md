# Wanderer prototype pack

A first look at building the Wanderer, a small solar drone meant to live outdoors. It holds the concept, an engineering spec and the editable 3D design.

> **Do not build or power this yet.** Four serious hazards are still open: no power switch, bare propellers that can start by themselves, unprotected battery charging, and unfused wiring that rain can reach. See "Open hazards" in `docs/engineering_spec.md`. Have someone qualified check the design first.

## What's inside

| Path | What it is | How to open it |
|---|---|---|
| `docs/concept.md` | The idea in brief, with a link to the original page | Any text editor, or GitHub |
| `docs/engineering_spec.md` | Materials, weights, power, checks, hazards and assembly | Any text editor, or GitHub |
| `parts_inventory.csv` | Every part with weight and use | Excel, Google Sheets, Numbers |
| `wanderer_assembly.step` (release file) | The whole robot as solid parts | FreeCAD (free), Fusion, Onshape, SolidWorks |
| `*.stl` (release files) | One file per printed part, laid flat | Any slicer, such as PrusaSlicer, Bambu Studio or Cura |
| `cad/source/` | The editable design, as text | A text editor. The 3D Builds page in Claude reads this format; ordinary CAD programs do not |

STEP and STL files are generated from the design, so they are not kept in this repository. Look for them under Releases. STL files are in millimetres and carry no material or slicer settings.

| Print | Copies | Material | Walls | Infill |
|---|---|---|---|---|
| hub.stl | 1 | PA12-CF | 4 | 40% |
| petal_frame.stl | 4 | PA12-CF | 3 | 60% |
| motor_mount.stl | 4 | PA12-CF | 4 | 60% |
| leg.stl | 4 | PA12-CF | 4 | 100% |
| dome.stl | 1 | LW-ASA | 2 | 60% |
| belly.stl | 1 | LW-ASA | 2 | 60% |

The hub needs supports, and the dome and belly need a little.

## Using git

Git suits this project: the notes, parts list and design source are plain text, so changes show line by line.

- Treat `cad/source/` as the master copy. STEP and STL files are exports, so make new ones whenever the source changes and attach them to a release.
- Tag each version you print or test, for example `git tag v0.1-concept`.
- Track each hazard and test print as an issue.
- Choose a licence before you make the repository public.
