# Open engineering challenges

[Home](README.md) · [CAD and STEP files](Engineering_Models/) · [Mission inputs](Core/Reference.json) · [Industrial roadmap](ROADMAP.md)

**Start with a stalled arm halfway through unloading the excavator.** The cargo still needs support. One drive has stopped, access to a spare may be blocked and the remaining arm has to reach the fault. A single reproducible collision could change the layout of all three spacecraft.

## A first CAD review

1. Open the [service module](Engineering_Models/#service-module-v02). Record the model version, units and starting pose. Choose a tool or spare to retrieve.
2. Park one carriage at the least convenient position on its track. Hold the failed joints fixed. State which joints on the surviving arm you allow to move.
3. Trace the approach, grasp and return to the bench. Include the object being carried. Record the minimum clearance and any rail segment that must be removed.
4. Share a marked-up view of the tightest point and a proposed change. If the path works, report which assumptions made it possible.

This checks local workshop access. The [ship-level test](Core/Platform.md#prove-that-the-workshop-can-recover-from-a-failure) also requires securing the load, replacing the failed drive and restoring the cargo route after an interruption.

## Other questions worth testing

| Question | Useful evidence | Decision affected |
| --- | --- | --- |
| Can the frame be built from the centre out? | A joint sequence showing arm reach and temporary support at each stage | Assembly order and tool placement |
| Can the matrix carry asymmetric loads with less mass? | A load case, joint assumptions, deflections and buckling margins compared with the [frame study](Engineering_Models/#matrix-and-radial-trusses) | Bracing and usable cargo positions |
| What storage delay changes the preferred ship? | A comparison at equal payload with time, cooling power, losses and restart assumptions stated | [Vehicle selection](Core/Vehicles.md) |
| Can the excavator stop without breaking its anchorage? | Measured forces, displacement and release behaviour across loose and cohesive simulants | Foot geometry and allowable digging loads |
| Is recovered heat useful to the next batch? | Heat delivered at the required temperature, timing, losses and auxiliary power | Heat storage and radiator sizing |
| Can a locally made part earn a place in the workshop? | A fit test, rejection rate, inspection method and successful replacement after a power interruption | Which spare to manufacture first |

## Share a result

[Open an issue](https://github.com/Oglommi/FSP-Architecture/issues/new) with the affected file and version in the title. Include the assumptions, units, method, observed result and the design decision it changes. Attach a calculation, screenshot or reproducible test where possible. A failure case is useful even when the fix remains unknown.
