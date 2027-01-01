# FSP engineering models

[Home](../README.md) · [Platform](../Core/Platform.md) · [Review a design](../CHALLENGES.md)

The gallery contains seven STEP models and two editable Blender scenes. The Silo ship STEP predates the latest service module. Both cryogenic scenes include the v0.2 workshop. All dimensions below are in millimetres unless stated otherwise.

| Download | Contents | First check |
| --- | --- | --- |
| [Three tank pairs · ZIP](cad/Tank_pairs.zip?raw=true) | Two methane layouts and one hydrogen layout in STEP | Can each tank be removed independently? |
| [Methane v0.2 · ZIP](cad/FSP_Methane_v0_2.zip?raw=true) | Full ship in Blender | Check the top clearance at the rail. |
| [Hydrogen v0.1 · ZIP](cad/FSP_Hydrogen_v0_1.zip?raw=true) | Full ship in Blender | Trace the outboard lifting path. |
| [Service module v0.2 · ZIP](cad/Service_Module_v0_2.zip?raw=true) | Workshop with 528 solid bodies | Can both arms reach a clamped part? |
| [Silo ship v0.9 · XZ](cad/Silo_v0_9.step.xz?raw=true) | Integrated ship with intermediate bracing | Which cells have an unobstructed removal path? |
| [Excavators v3 and v4 · ZIP](cad/Excavators_v3_v4.zip?raw=true) | Two separate STEP files | How much space does unloading require? |

Extract ZIP files before importing. For the Silo ship, open the XZ archive with 7-Zip or run `xz -dk Silo_v0_9.step.xz`. The expanded STEP is about 85 MB. Preserve the original units and inspect clearances before combining layouts.

## Service module v0.2

![CAD view of the complete workshop](images/workshop.webp)

Two service arms run on concentric tracks around a 1,580 mm workbench. Six surrounding cells provide room for tools, spares and component handover. The smaller access points sit outboard of the tracks. Removing a full cassette may require lifting a rail section.

| Dimension | Model value |
| --- | ---: |
| Overall width × depth × height in the shown pose | 6,424 × 6,019 × 3,793 |
| Track centreline diameters | 3,000 and 3,800 |
| Depth below the reference plane | 1,830 |
| Auxiliary arm tube diameters | 24 and 30 |

<img src="images/arm.webp" alt="One service arm with a precision gripper and work light on separate articulated arms" width="540">

The arm is part of the workshop download. The exported geometry passed a static solid and interference check in the illustrated pose. Testing moving clearances, rail bypass, cable routing, mass and attachment to the ship remains open. Several bodies represent occupied space. Deriving hardware mass from their solid volume would overstate it.

## Matrix and radial trusses

![Bracing detail from the v0.9 matrix model](images/matrix.webp)

The Silo v0.9 file includes the frame. Its nominal 169-position grid retains 145 positions after corner cutouts, before further losses to access and equipment. The clear side is 1,220 mm. Adjacent grid nodes are about 1,237.32 mm apart.

![Four sections of one radial truss with joints marked in white](images/radial.webp)

*Radial truss study, labelled in Norwegian. The four colours identify proposed prefabricated sections from the centre to one corner. The axial projection is compressed.*

[Assembly drawings and parts lists in Deep Dives v0.3.0](../FSP_Deep_Dives_v0_3_0.zip)

## Ship layouts

![Silo ship showing paired silos, circular tracks and heavy arms](../FSP_Silo_Ship_RCS_Study_v0_4.png)

These visual studies add detail beyond the structural STEP. [Departure view](../FSP_Silo_Ship_Departure_Study_v0_1.png) · [Underside](../FSP_Silo_Ship_Departure_Underside_v0_1.png) · [Space view](../FSP_Silo_Ship_Space_View_v0_3.png)

## Cryogenic tank layouts

Each ship carries six pairs. Blue denotes liquid oxygen and white denotes fuel. The [STEP archive](cad/Tank_pairs.zip?raw=true) contains the paired tanks and their support frames. The Blender files show how the assemblies sit on the ship. Engines and attachment points are provisional. Feed lines, cooling hardware and structural loads still need engineering work.

| Layout | Fuel module Ø × height | Oxygen module Ø × height | Pair height with base |
| --- | ---: | ---: | ---: |
| Methane v0.2 | 2.90 × 7.19 m | 3.30 × 7.17 m | 7.91 m |
| Methane v0.2 Wide | 4.13 × 4.63 m | 4.30 × 5.16 m | 5.88 m |
| Hydrogen v0.1 | 4.30 × 8.46 m | 4.14 × 4.64 m | 9.18 m |

Dimensions are rounded external envelopes. At the [reference fill of 90%](../Core/Vehicles.md#tank-handling-reference), the six pairs hold about 301 t of propellant for Methane or 213 t for Hydrogen. Actual mission loads vary. These layout studies leave the [vehicle budgets](../Core/Vehicles.md) unchanged.

### Methane v0.2

![Methane ship with six side-by-side tank pairs around the frame](images/Methane_v0_2.webp)

The taller pair fits just below the 8 m frame top. Its engine axis is 16.20 m from the ship centre. The two tanks have different diameters so their lifting points sit at nearly the same height.

![Wide methane pair on the left and taller pair on the right](images/Methane_Comparison_v0_2.webp)

*Left: Wide reference geometry. Right: the narrower pair used in the ship scene.*

Both shapes preserve the same internal volume. The combined inner vessel surface grows from about 100.8 to 112.3 m² per pair. The next comparison should include insulation mass, heat ingress and the space needed to release the mounts.

[Download the Methane Blender scene](cad/FSP_Methane_v0_2.zip?raw=true)

### Hydrogen v0.1

![Hydrogen ship with a rail arm positioned over the outer tank](images/Hydrogen_v0_1.webp)

The pair turns 90° relative to Methane. The heavier oxygen tank sits over the engine at a radius of 15.57 m. The hydrogen tank sits at 20.47 m, bringing the overall span across opposite support rings to 45.62 m.

<img src="images/Hydrogen_Corner_v0_1.webp" width="425" alt="Oxygen tank above the engine on the left and taller hydrogen tank on the right">

**Can the arm remove the hydrogen tank?** The illustrated shoulder is about 9.88 m horizontally from the outer lifting point. The three links total about 11.97 m. With a vertical gripper and a fixed shoulder, ideal geometry allows roughly 6.3 m of upward travel from the lifting point. The image shows an approach pose. Test a short lift followed by outward translation, including the release hardware, joint limits, swept volume and load at the wrist.

[Download the Hydrogen Blender scene](cad/FSP_Hydrogen_v0_1.zip?raw=true)

## Excavator studies

| v3 · Extended intake | v4 · Folded for transport |
| --- | --- |
| ![Extended excavator CAD](images/ex3.webp) | ![Transport excavator CAD](images/ex4.webp) |
| Approximate bounding box 22.05 × 8.10 × 4.40 m | Approximate bounding box 11.18 × 8.24 × 4.23 m |

The revisions differ in geometry. A continuous deployment path between them remains to be designed and checked. [See the surface concept](../ROADMAP.md).

## Reading the images

The departure image above Earth on the home page and the surface excavation scene are AI-assisted concept illustrations based on project layouts. The service module, arm and excavator previews use CAD geometry with illustrative colours. Use the versioned STEP files for measurements. All models are preliminary engineering studies.

[Project credits and licensing](../README.md#licensing)
