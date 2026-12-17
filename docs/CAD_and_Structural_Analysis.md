---
title: "Falcon Force Delivery UAV: CAD Model and Structural Analysis"
subtitle: "SolidWorks design, manufacturing files and finite-element verification"
author: "Mohamed Ashraf Abdelgawad (CAD and structural analysis)"
date: "December 2026"
---

# 1. Summary

Falcon Force is a long-endurance, fixed-wing delivery UAV designed and built by a UDC Design/Build/Fly team in 2024. This document covers only my part of the project: the **complete SolidWorks CAD model** of the aircraft, the **drawing package and laser-cutting files** made from it, and the **SolidWorks Simulation studies** that checked the structure before it was manufactured. Aerodynamic and propulsion sizing were done by other team members and are left out. Figures and values come from my CAD files, from SolidWorks screenshots, and from the team's final report.

| Item | Value |
|---|---|
| Overall length × span × height | 927 × 1,154 × 143 mm (span 1,159 mm across the winglets on the three-view drawing) |
| Layout | Mid-mounted rectangular wing with winglets, conventional tail, tractor motor |
| Primary structure | 3 mm plywood lattice frame inside a 5 mm PVC-foam box fuselage, two aluminium wing spars |
| Parts | 40 item numbers in the bill of materials, about 60 SolidWorks parts and sub-assemblies |
| Mass | 1,586 g calculated from the CAD, 1,615 g weighed with screws and glue |
| Studies | Wing under lift, motor mount under thrust (two supports × two loads), wing-spar holders under lift (two supports) |

![Falcon Force UAV, isometric view of the SolidWorks assembly (fuselage skin shown transparent)](../renders/aircraft_isometric.png)

# 2. Materials

The team had to use the materials the UDC lab provided:

| Material | Density (g/cm³) | Used for | Made by |
|---|---|---|---|
| 5 mm PVC foam ("white foam") | 0.714 | Fuselage skin, vertical and horizontal tails, winglets | Laser cutting |
| Turkish XPS ("blue foam") | 0.024 | Wings and ailerons | Hot-wire cutting |
| 3 mm plywood | 0.69 | Internal structure, motor mount, payload container, servo horns, spar holders | Laser cutting |
| Aluminium | 2.57 | Wing spars (front 12 mm, rear 8 mm) | Manual saw |
| Balsa | 0.26 | Aileron servo-horn holders | Laser cutting |

The simulation material models:

- **XPS foam** (custom isotropic material): E = 20 MPa, ν = 0.45, G = 8 MPa, ρ = 24 kg/m³, tensile strength 0.6 MPa, compressive strength 0.3 MPa.
- **Plywood** (custom linear-elastic **orthotropic** material, aligned with a reference coordinate system on each part): E~x~ = 16.3 GPa, E~y~ = 0.62 GPa, E~z~ = 1.11 GPa; ν~xy~ = 0.43, ν~yz~ = 0.38, ν~xz~ = 0.49; G~xy~ = 910 MPa, G~yz~ = 190 MPa, G~xz~ = 1,180 MPa; ρ = 690 kg/m³; tensile strength in x = 50 MPa.
- **Spars**: aluminium alloy 1060 from the SolidWorks library, chosen with the UDC team because the exact grade of the aluminium bought was unknown.

# 3. CAD model

The top-level assembly is **`cad/Assem2.SLDASM`**. Purchased items (motor, ESC, battery, receiver, servos, servo horns) and the payload container are in `cad/components/`, and the plywood internal structure is in `cad/inner/`. The motor, propeller and payload container have their own part files in `cad/components/`. They are not inserted in `Assem2`, but they do appear in the exploded-view drawing.

![Side view (fuselage skin transparent, showing the internal structure, servos and spars)](../renders/aircraft_side.png)

![Top view](../renders/aircraft_top.png)

![Front view](../renders/aircraft_front.png)

## 3.1 Fuselage

A box fuselage folded from 5 mm PVC foam, sized to just fit the components. It carries the aerodynamic shape and protects the electronics and payload. A door cut in the upper surface gives access to the payload and the internals. The fuselage was designed flat (`fuselageflat`, `fuselagedxf2`) so its outline could be laser-cut and folded.

![Fuselage](../renders/fuselage.png)

## 3.2 Internal structure

The 3 mm plywood frame is the aircraft's skeleton. It carries the flight, landing and handling loads, and provides the mounting points for the motor mount, the wing spars and the payload. Two lattice side walls are joined by bulkheads and a base plate with slot-and-tab joints. Triangular and circular cutouts save weight while keeping the walls stiff.

![Internal structure](../renders/internal_structure.png)

## 3.3 Motor mount

The motor plate is tied to the front bulkhead by plywood hinges:

- **three 6 mm hinges**, on the sides and the bottom, for lateral and vertical stiffness;
- **two 3 mm hinges** on top, for a lighter attachment;
- **an extra 6 mm hinge** bridging the two upper hinges, to react motor torque and spread the load.

![Motor mount, exploded](../renders/motor_mount_exploded.png) ![Motor mount installed in the fuselage](../renders/motor_mount_installed.png)

## 3.4 Wings and spars

A constant-chord blue-foam wing (mean chord 250 mm) with PVC-foam winglets. Two aluminium spars run through the wing: a 12 mm front spar for bending from lift, and an 8 mm rear spar for torsion. The spars are held by plywood **spar holders** built into the side walls of the internal structure. The ailerons are cut out of the wing panel and driven by servos through balsa horn holders.

![Wing with spars and spar holders](../renders/wing.png)

## 3.5 Payload container

A slot-and-tab plywood box. Its sides lock into its base, which is fixed to the base of the internal structure, so it can't move sideways or lengthways. Cable ties through the structure hold it down vertically and keep it easy to remove.

![Payload container](../renders/payload_container.png) ![Payload position in the internal structure](../renders/payload_installed.png)

## 3.6 Empennage

Horizontal and vertical tails in 5 mm PVC foam. The horizontal tail is slotted into the fuselage and joined to the vertical tail. The rudder and elevator servos sit at the tail.

![Tail assembly](../renders/tail_side.png) ![Tail assembly, rear view](../renders/tail_rear.png)

## 3.7 Mass breakdown

| Part | Mass (g) | Part | Mass (g) |
|---|---|---|---|
| Fuselage | 84.5 | Main bulkhead | 6.04 |
| Vertical tail | 10.73 | Rear bulkhead | 2.37 |
| Horizontal tail | 25.23 | Inner sides | 69.82 |
| Wings | 109.09 | Inner base | 10 |
| Aileron holders | 13.96 | Motor-mount hinges | 32.35 |
| Servo horns | 3.26 | Rear-bulkhead hinges | 14.55 |
| Front spars | 101.33 | Motor | 137 |
| Rear spars | 64.48 | ESC | 63 |
| Spar holders | 36.51 | Battery | 370 |
| Motor mounts | 19.68 | Receiver | 20 |
| Container | 222 | Servo motors | 60 |
| | | RX battery | 110 |
| **Total (calculated)** | **1,585.9** | **Total (weighed, with screws and glue)** | **1,615** |

# 4. Drawing package and manufacturing files

The drawing package has two A3 sheets: an **exploded view with the 40-item bill of materials** (scale 1:6), and an **isometric view with three dimensioned orthographic views** (scale 1:8).

![Exploded view and bill of materials](../drawings/exploded_view.png)

![Isometric and three views](../drawings/isometric_and_three_views.png)

The CAD parts were converted to DXF and nested onto sheets for laser cutting. The DXF outlines also gave each part's area, which set how many plywood, foam and balsa sheets to buy. File names are as used in the project:

| DXF file | Contents | Extent (mm) |
|---|---|---|
| `innerdxf1/2/3.DXF` | 3 mm plywood nests: internal-structure walls, bulkheads, hinges, spar holders and container panels (three iterations) | about 500 × 500 |
| `whitefoam1.DXF` | PVC-foam sheet: fuselage panels, tail surfaces and winglets | 592 × 865 |
| `fuselageflat.DXF`, `fuselagedxf2.DXF` | Fuselage flat patterns | 855 × 350, 855 × 310 |
| `vertical&horizontal1.DXF` | Horizontal and vertical tail outlines | 721 × 156 |
| `saftey4.DXF`, `safety3.DXF` | Plywood support links and hinges | 176 × 91, 53 × 39 |
| `balsa1.DXF` | Balsa aileron servo-horn holders | 181 × 66 |
| `damages.DXF` | Single replacement panel | 80 × 194 |

![Plywood laser-cut nest (innerdxf2)](../drawings/dxf/previews/innerdxf2.png)

# 5. Structural analysis (SolidWorks Simulation)

All studies are **linear static** with a **blended curvature-based mesh**, using the materials in section 2. They checked the three load paths most likely to fail: the wing under lift, the motor mount under thrust, and the spar holders that pass wing loads into the fuselage.

## 5.1 Wing under lift

- **Load:** 20 N total, applied as a uniform force on the upper surfaces of both wing panels to represent lift.
- **Supports:** the side walls of the internal structure were fixed, representing the wing-fuselage joint.
- **Inertial relief** was turned on to represent the free-flying aircraft.
- **Mesh:** blended curvature-based mesh; maximum element 30.35 mm, minimum 1.52 mm, 8 elements per circle, growth ratio 1.4.

![Fixtures on the internal-structure side walls](analysis/wing_fixtures.png) ![20 N lift on the wing surfaces](analysis/wing_load_20N.png)

| Result | Value |
|---|---|
| Maximum von Mises stress | **24.98 MPa** |
| Maximum displacement | **5.97 mm**, at the outer upper wing, falling to about 1 mm near the root |

![Wing von Mises stress](analysis/wing_stress.png) ![Wing displacement](analysis/wing_displacement.png)

## 5.2 Motor mount under thrust

- **Loads:** 20 N (15 N static thrust plus a 5 N margin), then 30 N (a further 15 N margin), applied on the four motor screw slots of the motor plate.
- **Mesh:** blended curvature-based; maximum element 9.06 mm, minimum 0.45 mm, growth ratio 1.2.
- **Support A, front bulkhead fixed:** isolates the motor plate and hinges, so they alone carry the thrust. This finds weaknesses in the mount itself.
- **Support B, rear bulkhead fixed:** includes the side walls and bulkheads, testing the whole load path to the rear.

![Load on the motor screw slots](analysis/motor_mount_load_on_screw_slots.png) ![Orthotropic plywood axes on the motor plate](analysis/motor_mount_coordinate_system.png)

| Support | Load | Max von Mises | Max displacement | Yield used in study | Factor of safety |
|---|---|---|---|---|---|
| A, front bulkhead fixed | 20 N | 7.57 MPa | 0.158 mm | 31.7 MPa | 4.2 |
| A, front bulkhead fixed | 30 N | 11.36 MPa | 0.236 mm | 31.7 MPa | 2.8 |
| B, rear bulkhead fixed | 20 N | 5.94 MPa | 0.221 mm | 37.0 MPa | 6.2 |
| B, rear bulkhead fixed | 30 N | 8.91 MPa | 0.322 mm | 31.7 MPa | 3.6 |

![Front bulkhead fixed, 20 N, stress](analysis/mm_front_fixed_20N_stress.png) ![Front bulkhead fixed, 20 N, displacement](analysis/mm_front_fixed_20N_displacement.png)

![Front bulkhead fixed, 30 N, stress](analysis/mm_front_fixed_30N_stress.png) ![Front bulkhead fixed, 30 N, displacement](analysis/mm_front_fixed_30N_displacement.png)

![Rear bulkhead fixed, 20 N, stress](analysis/mm_rear_fixed_20N_stress.png) ![Rear bulkhead fixed, 20 N, displacement](analysis/mm_rear_fixed_20N_displacement.png)

![Rear bulkhead fixed, 30 N, stress](analysis/mm_rear_fixed_30N_stress.png) ![Rear bulkhead fixed, 30 N, displacement](analysis/mm_rear_fixed_30N_displacement.png)

The stress peaks sit at the hinge roots and the motor plate. With the rear bulkhead fixed, deflection collects in the long side walls ahead of the support, which is why it is larger than in support A despite the lower stress.

## 5.3 Wing-spar holders

- **Load:** 17 N of lift on the inner faces of the spar holders.
- **Support 1, internal-structure side walls fixed:** isolates the holders, giving their worst-case stress.
- **Support 2, front and rear bulkheads fixed:** a fuller picture of how the frame carries the load.

![17 N on the spar holders](analysis/spar_holder_load_17N.png)

| Support | Max von Mises | Max displacement |
|---|---|---|
| 1, side walls fixed | 0.10 MPa | 0.0002 mm |
| 2, bulkheads fixed | 1.17 MPa | 0.0067 mm |

![Side walls fixed, stress](analysis/spar_holder_sides_fixed_stress.png) ![Side walls fixed, displacement](analysis/spar_holder_sides_fixed_displacement.png)

![Bulkheads fixed, stress](analysis/spar_holder_bulks_fixed_stress.png) ![Bulkheads fixed, displacement](analysis/spar_holder_bulks_fixed_displacement.png)

## 5.4 Conclusions

- **Motor mount:** a factor of safety of at least 2.8 against plywood yield at 30 N, twice the required thrust, with deflection under 0.35 mm.
- **Spar holders:** a peak stress of 1.17 MPa is a small fraction of the plywood's strength, and the deflection is negligible.
- **Wing:** 6 mm of tip deflection at 20 N. The stiffness was judged adequate, and the physical bending test confirmed it (see section 7).

The team concluded that the structure was safe to manufacture.

# 6. Review and recommendations

Looking back at the studies, these points would strengthen the analysis or matter on a next iteration:

1. **The wing study's peak stress has to be in the spars, and its margin there is small.** XPS fails at 0.6 MPa in tension, so the 24.98 MPa peak can only be in the aluminium spars. Against the 1060 alloy used in the model (yield about 27.6 MPa), that is a factor of safety of only **about 1.1**. Probe the peak location, and if the spars are a 6xxx alloy, rerun with its properties (6061-T6 yields at about 275 MPa).
2. **The wing was only loaded at about 1.3 g.** 20 N is about 1.3 times the aircraft's 15.8 N weight, while the mission includes a vertical loop. Linear results scale with load, so at a 2.5 g design load factor (about 40 N), the spar stress would be about 50 MPa (above 1060 yield) and the tip deflection about 12 mm. A load-factor-based case (for example n = 2.5 to 3 with a 1.5 safety factor) is the usual basis for sizing.
3. **Fixtures and inertial relief together.** Inertial relief balances loads on an unsupported model. With the inner side walls also fixed, check that the reaction forces at the fixtures are close to zero, to confirm the fixtures are not carrying load.
4. **Plywood strength.** Different studies used different plywood yield values (31.7 and 37.0 MPa), and wood has no true yield point. A single strength value per direction (for example the 50 MPa tensile strength in x) and a direction-aware failure check would make the factors of safety consistent.
5. **Errors in the team report.** In the 30 N rear-bulkhead results, the "Stress" and "Displacement" labels are swapped: the plot labelled "Stress" shows displacement (URES, 0.322 mm max). Table 18 gives the empty weight as 1,390 **kg** (should be g) and the wing span as 1,210 mm, longer than the 1,154 mm overall width. The drawing title blocks read "FLACON FORCE" and "ISOMETIRC".

# 7. Validation on the built aircraft

- **Motor mount static load test:** a 2.58 kg sandbag (about 25 N) hung from the installed motor mount. No damage or permanent deformation, consistent with the factors of safety above 2.8 predicted at 30 N.
- **Wing bending test:** the aircraft was suspended by the fuselage under distributed loads while the wing-tip deflection was watched. It passed, matching the stiff, low-deflection behaviour in the FEA.

# 8. Files

| Path | Contents |
|---|---|
| `cad/Assem2.SLDASM` | Top-level SolidWorks assembly (SolidWorks 2025) |
| `cad/*.SLDPRT` | Fuselage, wing panels, ailerons, tails, winglets, spars, motor mount, hinges, door |
| `cad/inner/` | Internal structure parts and sub-assemblies, spar holders, nesting assemblies |
| `cad/components/` | Motor, ESC, battery, receivers, servos, servo horn, payload container |
| `cad/fuselagedxf2.SLDDRW` | Drawing used for the fuselage flat-pattern DXF |
| `exports/Falcon_Force_UAV.STEP` | Neutral STEP AP214 export of `Assem2`, for any CAD program |
| `drawings/` | Exploded view, three-view sheet, DXF cutting files and previews |
| `renders/` | Views of the assembly and the subsystems |
| `analysis/` | Material set-up, loads, fixtures, meshes and result plots |
