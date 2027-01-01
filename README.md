# FSP – Flexible Space Platform

**An open architecture for building industry on asteroids.**

[Start here](START_HERE.md) · [CAD gallery & STEP downloads](Engineering_Models/) · [Mission](Core/Mission.md) · [Engineering challenges](CHALLENGES.md) · [Industrial roadmap](ROADMAP.md)

![Loaded FSP Silo spacecraft with folded machinery and a detachable departure stage above Earth](Engineering_Models/images/departure.webp)

*Concept illustration of FSP-Silo in Earth orbit. [See the departure layout](FSP_Silo_Ship_Departure_Study_v0_1.png).*

**What if the ship that delivers the first excavator also becomes the first workshop on an asteroid?**

FSP studies a one-way delivery of 50 tonnes of industrial equipment to Ryugu. The ship stays. Its frame supports machinery, its heavy arms unload the cargo and its central workshop repairs equipment. The first test is a failure during unloading. Can the remaining robots secure the excavator, replace a failed drive and finish the job?

## The reference mission

| Payload target | Departure from 500 km Earth orbit | Ryugu rendezvous | Flight time |
| --- | --- | --- | --- |
| 50 tonnes | 4 December 2033 | 21 January 2035 | About 413 days |

These are study dates. Earth supplies all propellant for this flight. The [trajectory analysis](Core/Mission.md) ends at rendezvous. Anchoring, unloading and starting the workshop still require separate demonstrations.

## A common frame for three spacecraft

![Partially assembled hexagonal matrix with the service station at its centre above Earth](Engineering_Models/images/assembly.webp)

*Assembly study in low Earth orbit. The central workshop shown here predates v0.2.*

Construction starts at the centre and works outwards. Each new joint must stay within reach before the full rail system exists. The same frame must later carry propulsion loads and leave room to remove equipment. [Explore the matrix and radial trusses](Engineering_Models/#matrix-and-radial-trusses).

## The first repair

[<img src="Engineering_Models/images/workshop.webp" width="55%" alt="Seven-cell workshop with concentric tracks and central workbench">](Engineering_Models/#service-module-v02) [<img src="Engineering_Models/images/arm.webp" width="41%" alt="Service arm with a small gripper and lamp on separate auxiliary arms">](Engineering_Models/#service-module-v02)

Two heavy arms on the ship move large components. Two smaller arms in the workshop travel on their own circular tracks. In the v0.2 layout each has a pair of slender assistants, so one can hold a fastener while the other lights the work. [Inspect the CAD model](Engineering_Models/#service-module-v02) or [review the recovery test](Core/Platform.md#prove-that-the-workshop-can-recover-from-a-failure).

## Establishing industry

![Concept of an anchored excavator collecting material through a long articulated intake](Engineering_Models/images/excavation.webp)

*Surface concept based on the [v3 excavator](Engineering_Models/#excavator-studies).*

Start with one kilogram of asteroid simulant. Measure the recovered products, residue, losses and energy use. Which product would the workshop use first, and how much supply from Earth could it replace? [Follow the proposed industrial sequence](ROADMAP.md).

## Transportation

| [Silo](Engineering_Models/#ship-layouts) | [Methane v0.2](Engineering_Models/#methane-v02) | [Hydrogen v0.1](Engineering_Models/#hydrogen-v01) |
| --- | --- | --- |
| ![Paired pellet silos](FSP_Silo_Ship_RCS_Study_v0_4.png) | ![Side-by-side methane and oxygen tanks](Engineering_Models/images/Methane_v0_2.webp) | ![Radial hydrogen and oxygen tanks](Engineering_Models/images/Hydrogen_v0_1.webp) |
| Separate pellet silos | Both tanks fit within the frame height | The lighter hydrogen tank sits outboard |

The six corners show how the same frame can carry different propulsion systems. In the two liquid designs, blue marks oxygen and white marks fuel. [Compare tank layouts and download the models](Engineering_Models/#cryogenic-tank-layouts) · [View the departure stage from below](FSP_Silo_Ship_Departure_Underside_v0_1.png)

The study compares **nine combinations** of three ships and three detachable departure stages. Silo uses solid pellets. Methane and Hydrogen each use oxygen. All three remain candidates. Storage life, cooling, maintenance and launch mass all affect the choice. The conservative specific impulse targets allow room for redundancy and reliability.

[Compare the nine cases](START_HERE.md#mass-leaving-earth-orbit-tonnes) · [Inspect the vehicle budgets](Core/Vehicles.md) · [Review the inputs](Core/Reference.json)

## Latest developments

- [Engineering gallery](Engineering_Models/) now includes both cryogenic ships as editable Blender scenes and three new tank-pair STEP models.
- [Working vehicle budgets](Core/Vehicles.md) updated on 31 December 2026.
- [Deep Dives v0.3.0](FSP_Deep_Dives_v0_3_0.zip) covering matrix assembly, workshop repairs, site power and gas handling.
- [Ryugu comparison](Core/Mission.md) covering all nine ship and departure-stage combinations.

## Study files and independent review

| Read online | What it covers |
|---|---|
| [Platform](Core/Platform.md) | Assembly, cargo handling and the first repair |
| [Mission](Core/Mission.md) | Nine combinations of spacecraft and departure stages |
| [Vehicles](Core/Vehicles.md) | Propulsion options, mass budgets and engineering risks |
| [Reference data](Core/Reference.json) | Inputs, results and open questions for independent review |

The [live Core](Core/README.md) contains the latest planning figures. The [complete v4.0.0 ZIP](FSP_Complete_v4_0_0.zip) preserves Core, Research and History at release. Its vehicle mass allocations predate the December update. Download the [CAD files](Engineering_Models/) separately.

[Archived v3.6.0 documents](archive/v3.6.0/)

## Project Status

FSP is a conceptual architecture, not a validated spacecraft design. Further research, independent analysis and experimental validation are required.

The initials originally stood for Fluidized Solid Propellant. The name evolved as the project developed from a propulsion concept into a broader industrial platform.

## Open Collaboration

Choose an [open engineering challenge](CHALLENGES.md) and share a calculation, a test result or a failure case. Include the model version and enough detail to reproduce the result. Independent criticism and alternative designs are welcome.

## Licensing

Unless otherwise noted, the FSP documentation, text, data files and illustrations
are © 2026 Øystein Glømmi and licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Please credit: "FSP – Flexible Space Platform, Øystein Glømmi", link to this
repository and the license, and indicate if changes were made.

This license does not grant patent or trademark rights. Third-party material
remains subject to its own terms.

## Author

Initiated by Øystein Glømmi, Norway.
