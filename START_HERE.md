# FSP in one page

**Flexible Space Platform · Core v4.0.0 · Open concept study**

The cargo ship becomes the first workshop on an asteroid. It delivers 50 tonnes of industrial equipment and stays. Its frame supports machinery, its arms move loads, and its service station holds tools and spares.

**What happens if an arm fails halfway through unloading the excavator?** The remaining equipment must secure the load, replace the failed drive and reopen the cargo route. That [first repair](Core/Platform.md) gives us a concrete way to test whether the workshop earns its place on the ship.

Three propulsion options remain open. A failure of the pellet system would affect Silo. A failure of the shared repair layout would affect all three ships.

## One delivery to Ryugu

The [reference mission](Core/Mission.md) starts in a circular 500 km Earth orbit on 4 December 2033 and reaches Ryugu on 21 January 2035, about 413 days later. Earth supplies all propellant. The trajectory study ends at rendezvous. Anchoring and commissioning still require demonstrations.

- **Impulsive Δv estimates** are 4.077 km/s for departure and 0.099 km/s for arrival, with another 0.300 km/s allowed at arrival.
- **Ship dry mass** is set to 78 t for comparison. Each design still needs its own hardware budget.

### Mass leaving Earth orbit, tonnes

Read across a row to change the detachable departure stage. Read down a column to change the ship. Figures include cargo and stage hardware. The values in parentheses are assumed ship engine specific impulses.

| Ship | Storable hypergolic (HBM) | Methane (MBM) | Hydrogen (HyBM) |
| --- | ---: | ---: | ---: |
| Silo · solid pellets (220 s) | 1030.1 | 724.5 | 548.3 |
| Methane (325 s) | 657.4 | 572.1 | 493.5 |
| Hydrogen (400 s) | 492.6 | 463.4 | 432.6 |

The lightest combination assumes hydrogen storage and cooling will work. The heaviest, Silo with HBM, carries no cryogenic inventory. That could give the operator more time to buy launch slots, test the assembled ship and replace faulty hardware. The value of that flexibility depends on demonstrated storage life and actual launch prices.

**Why keep studying pellets?** A hypothetical storable liquid ship with HBM also avoids cryogenic storage and leaves orbit at **667.8 t**. To justify the extra mass, Silo needs evidence of an advantage such as easier robotic refilling, less contamination at the workshop or cheaper local production. All three remain open. The liquid benchmark also lacks a detailed containment and cleanup budget.

## What could change the decision?

| Scope | First check | What a poor result would mean |
| --- | --- | --- |
| Shared workshop | Disable an arm during unloading. Compare uptime and total delivered cost with a simpler mission carrying finished spares. | If spares deliver the same uptime for less, reconsider how much workshop to send. |
| Work site | Measure slip and reaction loads during digging and sudden stops. | If the plant loses its hold, change the anchoring method, operating loads or site before excavation. |
| Each ship | Budget all hardware and reserves. Test the required first start or restart after the cruise. | Extra mass requires a new trajectory and launch calculation. An unreliable arrival burn rules out that configuration until resolved. |
| Silo | Check oxidizer suitability and measure feed power, wear and blockage recovery with inert material. | Only 0.2 t remains before reserve for unresolved items including attitude control. At the illustrative feed demand, batteries alone would weigh 6–12 t for the Silo + HBM departure burn. |
| Methane and Hydrogen | Measure heat leakage and survival time without cooling during assembly and cruise. | Excess losses require more storage or power and a revised mass budget. Direct hydrogen cooling already exceeds the hardware allowance before engines are included. |

See [Vehicles](Core/Vehicles.md) for assumptions and tests. Solar electric and hybrid transport still need separate trajectory studies.

## For reviewers and AI assistants

1. Identify what you read and any files you could not access. Separate [project data](Core/Reference.json), your assumptions and your calculations.
2. State which claim a finding affects. Distinguish the shared platform, the site, the ship and the departure stage.
3. For a known risk, assess whether the proposed test or mitigation addresses it. Identify the evidence that would change your conclusion.
4. Report decisive objections plainly, including grounds to reject the concept. Give enough detail for another reviewer to reproduce the result.

[CAD gallery](Engineering_Models/) · [Engineering challenges](CHALLENGES.md) · [Industrial roadmap](ROADMAP.md)

[Core overview](Core/README.md) · [Platform](Core/Platform.md) · [Mission](Core/Mission.md) · [Vehicles](Core/Vehicles.md) · [Reference data](Core/Reference.json)

Øystein Glømmi, Norway · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
