# FSP · Flexible Space Platform

**What can a freight spacecraft do after it delivers its cargo?**

A robot unloads an excavator on a small asteroid. A drive fails during installation. Can another arm recover the load and bring the drive to a workshop on the ship? Can the team finish the installation with the tools and spares already there?

That is the first industrial job FSP aims to make possible. The ship stays at the site. Its frame can support equipment, its arms can move parts and its service station can become the first workshop. Each of those uses has to earn its place in the mass budget.

**Øystein Glømmi · Norway · 30 December 2026 · v4.0.0**  
Open concept study. This release documents the concept and its open engineering questions. Silo, Methane and Hydrogen remain under study.

## The first shipment

The working case delivers **50 tonnes of industrial equipment** to asteroid Ryugu. Assembly starts in low Earth orbit. The ship departs in December 2033 and reaches the asteroid in January 2035 in the trajectory study. The calculation ends at rendezvous. Anchoring and commissioning are separate demonstrations.

The first shipment must work with supplies from Earth. We give priority to designs that avoid transferring cryogenic liquids between tanks in Earth orbit. A robot could install a tank filled on Earth. That still leaves the problems of refrigeration, connecting the tank and recovering from a power failure.

## How long can the operator wait?

A cheap launch slot only helps if the equipment can wait for the rest of the ship. A completed ship also needs time to diagnose faults and repeat tests. How long can the operator defer a delivery without losing the mission? What evidence shows that the engines will start when needed?

## What arrives at the workshop?

An Earth-filled hypergolic booster module (HBM) separates after its departure burn. A ship using the same chemistry for rendezvous brings its tanks, plumbing and residual propellant to the work site. We retain HBM for departure and use a hypergolic ship as a transport benchmark only. The initial industrial plan excludes local hypergolic propellant production and refilling.

## What to read

1. [Platform and operator](Platform.md) follows the cargo from assembly to the first repair and defines what counts as useful production.
2. [Mission and transport](Mission.md) compares three ships and three departure stages. It separates launch mass, departure mass and mass delivered to the site.
3. [Vehicle studies](Vehicles.md) explains why each ship is worth investigating and where its mass budget is most vulnerable.
4. [Reference data](Reference.json) gives the planning inputs, computed results and links by filename to their origins. A null value means the answer is open.

Core is self-contained for a first review. Research contains the working models and industrial background. History preserves the earlier designs and their original wording. Neither is needed to read Core.

## Where the comparison is most sensitive

The common 78 t dry mass lets us compare routes before the hardware is designed. The revised vehicle planning ledger (31 December 2026) allocates 81.6 t to Silo including reserve, with other variants still incomplete; the variant-specific budgets and unallocated hardware are listed in [Vehicle studies](Vehicles.md). The earlier 78 t route and launch comparisons have not been rerun with these new allocations. No vehicle has demonstrated the reference mass. The Silo feed system could need more power than the ship can supply. Methane and Hydrogen depend on uninterrupted cooling or enough storage margin to survive outages. The launch counts assume the loads fit. These are distinct questions to test before choosing a ship.

## What would change the decision?

A lighter vehicle could still be a poor choice if its equipment cannot operate after arrival. Compare the cost of delivering the same functioning plant, the time to first production and the work it can sustain before the next shipment. A launch count alone cannot settle that choice.

Solar electric and hybrid transport remain open for a separate trajectory and power study. The nine chemical combinations do not rank those alternatives.

## Attribution

[Oglommi/FSP-Architecture](https://github.com/Oglommi/FSP-Architecture) · Documentation attribution follows the repository's [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) notice. Credit Øystein Glømmi, link to the source and identify changes. Consult the original terms for third-party material.
