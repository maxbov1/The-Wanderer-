# Wanderer prototype pack

A first look at building the Wanderer, a small solar drone meant to live outdoors. It holds the concept, an engineering spec and the 3D files.

> **Do not build or power this yet.** Four serious hazards are still open: no power switch, bare propellers that can start by themselves, unprotected battery charging, and unfused wiring that rain can reach. See "Open hazards" in `docs/engineering_spec.md`. Have someone qualified check the design first.

## What's inside

| Path | What it is | How to open it |
|---|---|---|
| `docs/concept.md` | The idea in brief, with a link to the original page | Any text editor, or GitHub |
| `docs/engineering_spec.md` | Materials, weights, power, checks, hazards and assembly | Any text editor, or GitHub |
| `parts_inventory.csv` | Every part with weight and use | Excel, Google Sheets, Numbers |
| `cad/step/wanderer_assembly.step` | The whole robot as solid parts | FreeCAD (free), Fusion, Onshape, SolidWorks |
| `cad/stl/` | One file per printed part, laid flat | Any slicer, such as PrusaSlicer, Bambu Studio or Cura |
| `cad/source/` | The editable design, as text | A text editor. The 3D Builds page in Claude reads this format; ordinary CAD programs do not |

STL files are in millimetres and carry no material or slicer settings.

| Print | Copies | Material | Walls | Infill |
|---|---|---|---|---|
| hub.stl | 1 | PA12-CF | 4 | 40% |
| petal_frame.stl | 4 | PA12-CF | 3 | 60% |
| motor_mount.stl | 4 | PA12-CF | 4 | 60% |
| leg.stl | 4 | PA12-CF | 4 | 100% |
| dome.stl | 1 | LW-ASA | 2 | 60% |
| belly.stl | 1 | LW-ASA | 2 | 60% |

The hub needs supports, and the dome and belly need a little.

## Open the 3D files locally

### Quick look: F3D

[F3D](https://f3d.app) is a small, free viewer that opens both STEP and STL files.

| System | Install |
|---|---|
| macOS | `brew install f3d` |
| Windows (with Chocolatey) | `choco install f3d` |
| Debian or Ubuntu | `sudo apt install f3d` |

Then, from the terminal:

```bash
git clone https://github.com/maxbov1/The-Wanderer-.git
cd The-Wanderer-

f3d cad/step/wanderer_assembly.step   # the whole robot
f3d cad/stl/hub.stl                   # one printed part
```

If F3D says it can't read the STEP file, load its CAD plugin:

```bash
f3d --load-plugins=occt cad/step/wanderer_assembly.step
```

### Measure, section, hide or edit parts: FreeCAD

[FreeCAD](https://www.freecad.org) is a free, full CAD program, and a much larger install.

| System | Install | Open the robot |
|---|---|---|
| macOS | `brew install --cask freecad` | `open -a FreeCAD cad/step/wanderer_assembly.step` |
| Linux (with snap) | `sudo snap install freecad` | `freecad cad/step/wanderer_assembly.step` |
| Windows | Installer from freecad.org | File > Open, then choose the STEP file |

These programs show the shapes only. Part weights and uses are in `parts_inventory.csv`, and the assembly steps are in `docs/engineering_spec.md`. The labelled parts view, animated assembly and flight simulation run only on the 3D Builds page in Claude.

## Using git

Git suits this project: the notes, parts list and design source are plain text, so changes show line by line.

- Treat `cad/source/` as the master copy. STEP and STL files are exports, so replace them whenever the source changes.
- Tag each version you print or test, for example `git tag v0.1-concept`.
- Track each hazard and test print as an issue.
- Choose a licence before you make the repository public.
