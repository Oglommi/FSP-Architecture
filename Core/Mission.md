# A one-way delivery to Ryugu

[Core](README.md) · Mission and transport

## The case to reproduce

Use asteroid (162173) Ryugu to compare vehicles on one route. The study assumes a circular 500 km Earth orbit, departure on 4 December 2033 and rendezvous on 21 January 2035, about 413 days later. Ryugu is a test case. Site access and resource suitability still require investigation. Lunar staging remains an alternative outside this calculation.

The impulsive estimate is 4.077 km/s for departure and 0.099 km/s for arrival. The model adds 0.300 km/s to the arrival allowance. It integrates the departure burns in an Earth two-body model to match the required departure energy. Steering, exact encounter targeting, stage disposal, anchoring and surface operations require separate solutions.

The ship carries 50 t of equipment. Use 78 t dry for comparison, plus 1 t of retained gas for Silo or 0.5 t for the liquid vehicles. The dry figure includes contingency and empty ship tanks. Other studies use 70 t as a design goal and 85 t as a heavier case.

## How the departure works

Independent modules are filled on Earth. They burn as one stage and separate. The ship supplies any remaining departure impulse and retains propellant for arrival. A suffix such as 25 gives the maximum tonnes of propellant per module. The calculated load can be lower.

| Stage | Propellants | Assumed vacuum Isp | Module hardware assumption |
| --- | --- | ---: | --- |
| HBM | Storable hypergolic pair | 320 s | 4 t per 25 t capacity |
| MBM | Methane and oxygen | 370 s | 10% of fully loaded mass |
| HyBM | Hydrogen and oxygen | 450 s | 12% of fully loaded mass |

The assumed cluster thrust is 2 MN in total. Ship thrust is 0.6 MN in total. Neither value is an engine specification. The model leaves 2% of the stage's ignition propellant unused. It assumes 0.05% effective daily loss for cold stages and no storage loss for HBM. It assumes the ship can maintain its inventory through arrival. Failure to maintain cooling requires another calculation.

## Nine chemical configurations

For each pairing, retain the lightest delivery from the module study at 78 t dry under a 45 t individual module limit including its cradle. The following lift scenarios keep those configurations fixed. We have not optimised for fewest launches.

All masses below are tonnes. Ship and stage columns give propellant at departure. The stack includes hardware, gas and cargo. The three right columns count launch attempts assuming all succeed.

| Ship | Departure modules | Ship prop. | Stage prop. | Stack | 45 t | 100 t | 150 t |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Silo | 24 × HBM-25 | 205.1 | 600.0 | 1030.1 | 28 | 13 | 8 |
| Silo | 18 × MBM-32 | 26.2 | 505.3 | 724.5 | 23 | 12 | 7 |
| Silo | 12 × HyBM-32 | 26.2 | 340.8 | 548.3 | 17 | 9 | 5 |
| Methane | 12 × HBM-25 | 235.9 | 245.1 | 657.4 | 21 | 9 | 6 |
| Methane | 6 × MBM-36 | 207.6 | 211.9 | 572.1 | 15 | 8 | 5 |
| Methane | 12 × HyBM-25 | 35.8 | 288.2 | 493.5 | 17 | 7 | 5 |
| Hydrogen | 6 × HBM-25 | 212.7 | 127.4 | 492.6 | 15 | 7 | 5 |
| Hydrogen | 6 × MBM-25 | 212.7 | 105.5 | 463.4 | 13 | 7 | 4 |
| Hydrogen | 6 × HyBM-25 | 136.4 | 147.2 | 432.6 | 15 | 6 | 5 |

A launch vehicle also carries cradles, packaging and any propellant lost before departure. For example, Silo with HBM needs about 1,090 t delivered across 28 launches at 45 t capacity. The stack leaving orbit weighs about 1,030 t. No mass credit is taken for reusing the cradles.

## A storable liquid comparison

Could a ship avoid cryogenic storage and still beat Silo on departure mass? With 12 HBM-25 modules and a hypothetical storable hypergolic main engine at 320 s, the model gives **667.8 t** at departure. Methane with 12 HBM-25 modules gives 657.4 t. Silo with 24 HBM-25 modules gives 1,030.1 t. All three assume the same dry mass.

The benchmark includes 221.1 t of ship propellant and 270.2 t of stage propellant at ignition. Its 78 t dry allowance has no independent tank, containment or cleanup budget. The nine ship and stage combinations remain unchanged. No launch count or cost saving is inferred for this benchmark.

Earth supply removes the need for a local factory on the first trip. It still leaves the operator responsible for residuals, servicing and retirement of hardware at the destination. See [the workshop acceptance test](Platform.md) before assigning any reuse value.

## What a launch count means

The model divides the frame into six lots, remaining equipment into six packages and cargo into five 10 t loads. Liquid ships receive six tank pairs. Pellets travel in loads of at most 10 t, with 2% packaging. Allow 2 t per stage module or tank pair for support and 2 t per other separate flight. Group like items and allow pellet loads to share HBM flights. At 45 t, removing that last assumption increases the Silo and HBM campaign from 28 to 34 flights.

The assumed rhythm is one flight every seven days and three days for final checkout. Deliver the platform first, then storable inventory, ship tank pairs and cold departure modules. At 45 t, Methane with HBM needs 38 days of ship cooling before departure. With MBM it needs 80 days because the cold departure modules arrive last. Cooling must continue during cruise.

A lost flight adds one attempt and at least one weekly slot under the assumed replacement policy. Even a 14-day wait known before launch would push the first cold stage module above capacity for Methane with MBM, Methane with HyBM and Hydrogen with HyBM at 45 t. Unexpected delays also require a new trajectory check.

Treat the counts as packing examples. Launch envelope, payload approval, simultaneous handling of hazardous cargo, support loads and actual assembly times are unresolved. The study defers the volume review.

## Alternatives still open

A solar electric tug could deliver cargo on a slower trajectory. A hybrid could use a separate departure stage and electric cruise. Compare delivered equipment and arrival date after accounting for array degradation, power conversion, thruster life, thermal control and power available to the workshop. Reusing the chemical departure impulse in a low-thrust calculation would give a misleading comparison. No electric trajectory has been solved here.

## Buying launch capacity and allowing time for repairs

Separate three periods. Before the first cold delivery, the operator can seek spare capacity, split purchases among compatible providers and test equipment already in orbit. Once a cold tank arrives, refrigeration and power availability matter. After assembly, allow time for a fault investigation, replacement delivery and repeat testing before the departure window closes.

**Silo with HBM** has no cryogenic inventory. Test a campaign that buys inexpensive slots over several years and reserves months for integrated testing. Credit that flexibility only for demonstrated storage life of the pellets, sealed liquid modules, pressurisation systems, electronics and spacecraft. Longer waits add financing, inspections, station keeping and exposure to orbital debris.

**Methane with HBM** can defer its cold tank pairs until all storable modules are in place. **Hydrogen with HBM** can do the same. At 150 t both cases require ten days of pre-departure cooling in this schedule. Methane may offer more tolerance to a delay if its cooling system can sustain a longer hold. Measure that margin. With MBM or HyBM, even a Silo ship has a cold departure stage.

A provider may charge more for a replacement slot when a deadline leaves few alternatives. Compare binding prices, cancellation terms, backup providers and the cost of reserving a slot. Seek insurance quotes with matched cover, deductibles and exclusions for launch, orbital assembly and extended storage. Neither the size nor direction of a premium difference is known.

### What discount would offset the extra launches?

At 150 t per lift, compare each row with Hydrogen and HyBM. Each price column asks a separate question about equal launch expenditure. Use delivered mass including supports and packaging for kilogram pricing. Use the actual number of flights for whole-flight pricing.

| Ship and stage | Delivered to orbit, t | Flights | Relative price per kg | Relative price per flight |
| --- | ---: | ---: | ---: | ---: |
| Silo + HBM-25 | 1,086.2 | 8 | 42.2% | 62.5% |
| Methane + HBM-25 | 695.4 | 6 | 66.0% | 83.3% |
| Hydrogen + HBM-25 | 518.6 | 5 | 88.5% | 100.0% |
| Hydrogen + HyBM-25 | 458.9 | 5 | 100.0% | 100.0% |

For Silo and HBM, five reference flights divided by eight gives 62.5%. That means a 37.5% discount per flight would equalise launch expenditure. The separate mass tariff requires a larger discount. These thresholds say nothing about available prices. Add insurance, financing, cooling, operations and expected disruption costs before making a purchasing decision.
