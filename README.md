# Falcon Force: Long-Endurance Delivery UAV (CAD and Structural Analysis)

> The complete SolidWorks model of a fixed-wing delivery UAV, with its drawing package, laser-cutting files, and the finite-element studies used to check the structure before manufacture.

![Falcon Force UAV, isometric view](renders/aircraft_isometric.png)

📄 **[CAD and structural analysis report (PDF)](docs/CAD_and_Structural_Analysis.pdf)** · [Markdown version](docs/CAD_and_Structural_Analysis.md)

## Overview

Falcon Force was designed, built and flown by a UDC Design/Build/Fly team in 2024. **My part was the complete aircraft CAD model and its SolidWorks structural analysis.** This repository covers only that work.

| | |
|---|---|
| Length × span × height | 927 × 1,154 × 143 mm |
| Layout | Mid-mounted rectangular wing with winglets, conventional tail, tractor motor |
| Structure | 3 mm plywood lattice frame inside a 5 mm PVC-foam box fuselage; blue-foam wing on two aluminium spars |
| Mass | 1,586 g calculated from the CAD, 1,615 g weighed |
| Parts | 40-item bill of materials, about 60 SolidWorks parts and sub-assemblies |

## CAD model

| Side (fuselage skin transparent) | Top |
|---|---|
| ![Side](renders/aircraft_side.png) | ![Top](renders/aircraft_top.png) |

| Internal structure | Motor mount | Wing and spars |
|---|---|---|
| ![Internal structure](renders/internal_structure.png) | ![Motor mount](renders/motor_mount_exploded.png) | ![Wing](renders/wing.png) |
| **Payload container** | **Fuselage** | **Tail** |
| ![Payload container](renders/payload_container.png) | ![Fuselage](renders/fuselage.png) | ![Tail](renders/tail_side.png) |

- **Fuselage:** a box folded from 5 mm PVC foam, with an access door on top.
- **Internal structure:** 3 mm plywood lattice walls, bulkheads and a base, joined with slot-and-tab joints. It carries the motor, spars and payload.
- **Motor mount:** a plywood plate tied to the front bulkhead by 6 mm and 3 mm hinges, plus a 6 mm torque hinge.
- **Wing:** hot-wire-cut XPS with a 12 mm front and an 8 mm rear aluminium spar, held by plywood spar holders in the frame.
- **Payload:** a slot-and-tab plywood container locked to the frame base and secured with cable ties.

## Drawings and manufacturing

![Exploded view with bill of materials](drawings/exploded_view.png)

- [`drawings/exploded_view.png`](drawings/exploded_view.png): A3 exploded view with the 40-item bill of materials.
- [`drawings/isometric_and_three_views.png`](drawings/isometric_and_three_views.png): A3 isometric view and dimensioned three views.
- [`drawings/dxf/`](drawings/dxf): laser-cutting DXF files for plywood, PVC foam and balsa, nested on sheets, with [previews](drawings/dxf/previews).

## Structural analysis (SolidWorks Simulation)

| Study | Load and support | Max von Mises | Max displacement |
|---|---|---|---|
| Wing | 20 N lift, frame side walls fixed, inertial relief | 24.98 MPa | 5.97 mm |
| Motor mount | 20 N / 30 N on the motor screw slots, front bulkhead fixed | 7.57 / 11.36 MPa | 0.16 / 0.24 mm |
| Motor mount | 20 N / 30 N, rear bulkhead fixed | 5.94 / 8.91 MPa | 0.22 / 0.32 mm |
| Spar holders | 17 N lift, side walls fixed / bulkheads fixed | 0.10 / 1.17 MPa | < 0.01 mm |

Linear static studies with blended curvature-based meshes. Plywood is modelled as an orthotropic material, XPS foam and aluminium 1060 as isotropic.

| Wing stress | Wing displacement | Motor mount, 30 N |
|---|---|---|
| ![Wing stress](docs/analysis/wing_stress.png) | ![Wing displacement](docs/analysis/wing_displacement.png) | ![Motor mount 30 N](docs/analysis/mm_front_fixed_30N_stress.png) |

The motor mount keeps a factor of safety of at least 2.8 at 30 N, twice the required thrust, and the built mount carried a 2.58 kg static load test. The report also reviews the studies. Its main point: the wing's 25 MPa peak can only be in the aluminium spars, which leaves a factor of safety of only about 1.1 against 1060 aluminium at a 1.3 g load case, so a load-factor-based wing case is recommended. Every result plot, mesh and set-up screenshot is in [`docs/analysis/`](docs/analysis).

## Repository structure

```
delivery-uav-cad/
├── cad/                         # SolidWorks 2025 model
│   ├── Assem2.SLDASM            # Top-level aircraft assembly
│   ├── *.SLDPRT                 # Fuselage, wing, ailerons, tails, winglets, spars, mount, hinges
│   ├── inner/                   # Internal structure, spar holders, nesting assemblies
│   └── components/              # Motor, ESC, battery, receivers, servos, payload container
├── exports/
│   └── Falcon_Force_UAV.STEP    # STEP AP214 export, opens in any CAD program
├── drawings/                    # Drawing sheets and DXF laser-cutting files
├── renders/                     # Views of the assembly and subsystems
└── docs/
    ├── CAD_and_Structural_Analysis.pdf
    ├── CAD_and_Structural_Analysis.md
    └── analysis/                # Simulation set-up and result images
```

## Opening the model

- **SolidWorks (2025 or newer):** clone or download the repository, keep the folder layout as it is, and open `cad/Assem2.SLDASM`. Parts are found by relative path.
- **Any other CAD program:** open `exports/Falcon_Force_UAV.STEP`.
- The motor, propeller and payload container have part files in `cad/components/` but are not inserted in `Assem2`.

## Tools

SolidWorks 2025 · SolidWorks Simulation (linear static FEA) · DXF / laser cutting · hot-wire foam cutting

## Author

**Mohamed Ashraf Abdelgawad**, Aerospace Engineering, Cairo University: CAD and structural analysis
[GitHub](https://github.com/mohamed-ashry21) · [LinkedIn](https://www.linkedin.com/in/mohammed-ashraf-2868a1339)
