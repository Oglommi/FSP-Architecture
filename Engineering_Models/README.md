# FSP engineering models

[Home](../README.md) · [Platform](../Core/Platform.md) · [Review a design](../CHALLENGES.md)

The four STEP files below capture different design iterations. Open them separately. The full ship predates the latest service module. All dimensions below are in millimetres unless stated otherwise.

| Download | Contents | First check |
| --- | --- | --- |
| [Service module v0.2 · ZIP](cad/Service_Module_v0_2.zip?raw=true) | Workshop with 528 solid bodies | Can both arms reach a clamped part? |
| [Silo ship v0.9 · XZ](cad/Silo_v0_9.step.xz?raw=true) | Integrated ship with intermediate bracing | Which cells have an unobstructed removal path? |
| [Excavators v3 and v4 · ZIP](cad/Excavators_v3_v4.zip?raw=true) | Two separate STEP files | How much space does unloading require? |

Extract ZIP files before importing. For the ship, open the XZ archive with 7-Zip or run `xz -dk Silo_v0_9.step.xz`. The expanded STEP is about 85 MB. Preserve the original units and inspect clearances before combining layouts.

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

## Excavator studies

| v3 · Extended intake | v4 · Folded for transport |
| --- | --- |
| ![Extended excavator CAD](images/ex3.webp) | ![Transport excavator CAD](images/ex4.webp) |
| Approximate bounding box 22.05 × 8.10 × 4.40 m | Approximate bounding box 11.18 × 8.24 × 4.23 m |

The revisions differ in geometry. A continuous deployment path between them remains to be designed and checked. [See the surface concept](../ROADMAP.md).

## Reading the images

The departure image above Earth on the home page and the surface excavation scene are AI-assisted concept illustrations based on project layouts. The service module, arm and excavator previews use CAD geometry with illustrative colours. Use the versioned STEP files for measurements. All models are preliminary engineering studies.

[Project credits and licensing](../README.md#licensing)
