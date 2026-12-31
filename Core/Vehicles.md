# Three ships, three different constraints

[Core](README.md) · Vehicle studies

## How much hardware can we afford?

The revised Silo planning ledger gives **81.60 t** including a 20% dry-hardware allowance. We retain **78 t** as the historical common trajectory comparison point, not as a demonstrated dry mass for any variant. Its corresponding hardware ceiling before allowance is 65 t; the revised variant allocations are not yet propagated through the route and launch calculations. The frame takes 17 t, other common systems 15.5 t and all six corner supports together 4 t. The common subtotal is 36.5 t.

Working mass allocations updated 31 December 2026:

| Component (t, before reserve) | Silo | Methane | Hydrogen direct | Hydrogen 90 K + 20 K |
| --- | ---: | ---: | ---: | ---: |
| Common platform | 36.50 | 36.50 | 36.50 | 36.50 |
| Empty silo/tank sets | 12.00 | 13.80 | 15.54 | 15.54 |
| Motor packages | 9.00 | 4.50 | 4.50 | 4.50 |
| Followers and exterior mechanisms | 3.00 | — | — | — |
| Loading equipment | 1.50 | Open | Open | Open |
| Power and batteries | 2.00 | 0.88 | 5.39 | 2.13 |
| Thermal systems | 1.00 | 2.50 | 11.50 | 5.09 |
| 90 K shield | — | — | — | Open |
| RCS dry modules | 3.00 | 3.00 | 3.00 | 3.00 |
| **Allocated subtotal** | **68.00** | **61.18** | **76.43** | **66.76** |
| **Allocated subtotal incl. 20%** | **81.60** | **73.42** | **91.71** | **80.11** |
| Remaining within 78 t, before reserve | −3.00 | 3.82 | −11.43 | −1.76 |
| Remaining within 80 t, before reserve | −1.33 | 5.49 | −9.76 | −0.09 |

Totals use unrounded tank and cooling/power study values where available. RCS dry hardware now has its own planning allocation; separate pulse propulsion if required, unresolved integration and any remaining feed hardware are not separately allocated. A negative remaining allowance means the comparison ceiling has already been exceeded. Positive remaining allowance is not free payload or evidence of mass closure. Apply the 20% allowance once; do not double-count tank-side fittings, motor-package equipment or structural supports. The liquid storage cases use a preliminary thermal calculation at 1.5 AU; the methane thermal allocation is increased from the calculated 1.98 t to provide planning room for redundancy and fault isolation, not a demonstrated reliability improvement.

### Distributed reaction control (RCS)

Allocate **3.0 t of dry RCS hardware per ship**. The intended architecture uses independent, robotically replaceable modules, each with a local tank, nozzle, valves/control, mounting bracket and conditioning hardware as required. No ship-wide gas distribution lines are assumed. Consumable propellant is accounted for separately; the retained gas inputs in the reference missions do not establish the RCS share or adequacy. Determine the module count, geometry, required impulses and torques, propellant use, redundancy and safe operations near irregular rotating asteroids before crediting any capability. Avoid double counting any separate pulse propulsion or hardware included in the main motor packages.

### Cryogenic main motor package screen

The shared route study assumes six nominal 100 kN main engines. Public upper-stage engine data establish an order of magnitude for engine mass, not a selection of flight hardware for FSP.

| Reference engine | Propellant | Vacuum thrust | Published engine mass | Vacuum Isp |
| --- | --- | ---: | ---: | ---: |
| [Avio M10, vacuum configuration](https://aerospace.aicqpiemonte.it/wp-content/uploads/2023/05/AICQ_FBetti_.pdf#page=17) | Methane/oxygen | 98.1 kN | 230 kg | 361.5 s |
| [RL10C-1, NASA comparison](https://ntrs.nasa.gov/api/citations/20110015783/downloads/20110015783.pdf#page=10) | Hydrogen/oxygen | ~106 kN | ~190 kg | 448.5 s |
| [JAXA LE-5B-3](https://www.rocket.jaxa.jp/rocket/h3/le5b.html) | Hydrogen/oxygen | 137 kN | ~300 kg | 448 s |

For both liquid variants, allocate 3.0 t for six main engines (500 kg planning allowance per engine) and 1.5 t for local feed hardware, valves, controls and service interfaces: **4.5 t per ship**. This excludes tanks, primary corner structure, RCS, separate pulse propulsion if required, and additional support not yet identified. Reconcile the actual boundaries of motor and feed hardware before design closure. The references do not demonstrate years-long storage, robotic replacement or restart reliability, and they do not change the FSP Isp or thrust assumptions. The pressure-fed option remains open and requires its own tank and pressurisation mass assessment.

## Silo · bulk solids

The attraction is long storage without a cryogenic supply chain. Each of six groups has separate fuel and oxidizer vessels and two candidate paths for each material. The concept would meter pellets, reduce their size if needed and convey material to the propulsion unit. Gas assistance is an option. If a path jams, the proposed recovery is to isolate the affected unit and make it accessible to the service arms. Flow through the remaining paths has to be demonstrated.

The 12 t empty-vessel allowance covers all six pairs. Retain the provisional 9 t motor-package and 1.5 t loading-equipment allocations. Revise followers and exterior mechanisms from 4 to 3 t, combined power and batteries from 0.3 to 2 t, and thermal systems from 1.5 to 1 t. With the 3 t RCS allocation this gives 68 t before reserve and 81.6 t after reserve. The earlier 78 t route comparison therefore needs a new mass sensitivity run before treating it as a mission based on this ledger. The thermal allocation is for equipment temperature control and transient heat rejection rather than continuous cryogenic inventory cooling; material storage stability and feed-system heat rejection still need verification.

At 220 s and the assumed 0.6 MN, the ideal total flow would be about 278 kg/s. Test throughput, blockage recovery, wear and electrical demand with inert materials. The oxidizer, feed power, reliable isolation and engine performance remain open. No local propellant supply is assumed.

### How much power would feeding require?

This earlier sensitivity uses Silo with 24 HBM-25 modules and holds ship dry mass at 78 t. It has not been rerun at the revised 81.6 t allocated subtotal. Assume the feed equipment draws 5 or 10 kWh per tonne of combined material. These two values are illustrative. No measured feed energy is available.

| Ship thrust | Ship burn | Pellets used at departure | Feed power | Energy for this burn |
| --- | ---: | ---: | ---: | ---: |
| 600 kN | 10.7 min | 178.9 t | 5.01–10.01 MW | 0.89–1.79 MWh |
| 500 kN | 14.4 min | 200.2 t | 4.17–8.34 MW | 1.00–2.00 MWh |
| 450 kN | 17.8 min | 223.1 t | 3.75–7.51 MW | 1.12–2.23 MWh |

At 600 kN the ship carries 205.1 t and retains 26.2 t for arrival and margin. Lower thrust reduces average power but the longer departure burn uses more pellets. At 300 kN the search found no solution for this configuration.

Supplying the 600 kN case from batteries alone at an assumed usable 150 Wh/kg would require 6.0–11.9 t before accounting for added ship mass. That exceeds the revised 2 t combined power and battery allocation, which also covers non-battery equipment. Even allocating all 2 t to batteries at the assumed 150 Wh/kg would provide only 300 kWh; a 1.5 t battery portion would provide 225 kWh before other loads. The two cold departure stages in the Silo comparison each cover the entire departure. Processing their 26.2 t arrival and margin inventory would require 131–262 kWh at the illustrative feed-energy values. Peak discharge power, remaining energy, other loads and thermal management still need separate verification.

Measure electrical input per tonne and peak load with representative inert material. Then repeat the mass and trajectory calculation with the power source, heat rejection and other ship loads included. The present mass budget cannot establish feasibility.

## Methane · removable tank pairs

A methane ship needs less tank volume than a hydrogen ship in the equal-impulse comparison. The design could use carbon and water recovered at the destination if purification and energy costs permit. Each corner receives separate methane and oxygen tanks. The reference oxygen-to-fuel mass ratio is 3.5.

The main test is to keep both fluids usable during assembly, cruise and a power interruption. Measure heat ingress, power demand, losses and recovery time. The landing site must also supply a usable carbon stream before the ship can rely on local refuelling.

## Hydrogen · removable tank pairs

Hydrogen reduces propellant mass and could use water as the source of both propellants. The working oxygen-to-fuel mass ratio is 6. The challenges are insulation, cold storage, power demand and robot access.

Direct cooling already exceeds the common hardware allowance before motors are included. The two-temperature study assumes a 90 K shield intercepts 75% of the incoming heat. After allocating the 4.5 t main motor package and 3 t RCS hardware, the two-temperature case reaches 80.11 t including reserve before counting the shield and other unresolved equipment. This exceeds both comparison ceilings (78 t and 80 t). Measure shield mass, heat leakage and power-off hold time before selecting a feasible mass target.

## Where the hypergolic option ends

HBM remains a departure candidate. Its assessment includes leaks in Earth orbit, plume exposure of the departing ship, safe separation and disposal of the spent stage. The assumed 2% unused inventory stays with that stage. Separation cannot remove material already deposited on the ship.

A storable liquid main ship remains useful for comparison. Keeping that ship at the site introduces a separate question about long-term containment and safe recovery of hardware. Local manufacture and routine refilling would add repeated exposure during production, storage, transfer and maintenance. Reconsider those activities only with evidence on containment, detection, waste handling, independent servicing and the cost of returning equipment to shared use. No particular hypergolic pair has been selected.

## Tank handling reference

The original six-pair sizing study used 90% liquid fill. The values below include the tank body, insulation and tank-side fittings. A flight may carry a partial fill. Size the arm and mounts for the actual handling state, including inertia and liquid motion.

| Tank | Empty, t | Loaded at reference fill, t |
| --- | ---: | ---: |
| Methane | 1.08 | 12.22 |
| Oxygen with methane | 1.22 | 40.24 |
| Hydrogen | 1.51 | 6.57 |
| Oxygen with hydrogen | 1.08 | 31.47 |

## Why earlier figures differ

The original reference holds dry mass at 70 t, payload at 50 t and ideal velocity change at 4 km/s. Using propellant mass = 120 × (exp(4000 / (9.80665 × Isp)) − 1) gives 646.3 t at 220 s, 301.0 t at 325 s and 212.7 t at 400 s. With only 400 t of pellets the ideal Silo result is 3.16 km/s.

This exercise excludes staging, reserves, gas and operating losses. Use [Mission](Mission.md) for Ryugu. Treat the assumed performance of ship engines and separate departure modules independently.

## Will propulsion work after a long wait?

Track time since filling, time since the last engine firing and exposure to service at the site separately. A full tank tells us how much propellant remains. A successful start also depends on the condition of the feed system, controls and engine.

For each ship and departure stage, propose checks after **6 months, 18 months and 5 years** of inactivity where relevant. Include the actual Ryugu sequence with approximately 413 days between departure and rendezvous. Test a first start after storage and a restart after prior firing separately. A departure module separates before cruise. It only needs to demonstrate the duty assigned to it.

| System | Evidence to collect |
| --- | --- |
| Silo | Condition of stored pellets, feeder and grinder motion, isolation of a blocked path and recovery with onboard tools |
| HBM | Containment, retained pressure, valve function, isolation and first start after storage |
| Methane and Hydrogen | Available liquid, inlet conditions, seal integrity, valve response, conditioning demand and start behaviour after thermal cycling |
| Turbopump option | Bearing and rotor condition, pump readiness after dormancy, diagnostic access and robotic replacement |
| Pressure-fed option | Tank and pressurant mass, pressure retention, regulator reliability and restart margin |

Keep both methane feed options open. [NASA's Morpheus study](https://ntrs.nasa.gov/citations/20140009917) documents a pressure-fed methane and oxygen engine and reports startup instability during ground tests. It establishes a precedent for the architecture. It provides no long-duration restart guarantee for FSP. Recalculate tank mass, thrust and performance for each option before transferring the 325 s assumption to a specific design.

Record successful starts, failed attempts, time to stable thrust, consumables, repairs and any external intervention. Define the required thrust profile, allowable losses and recovery time before testing. Withhold credit for relocation after five years of industrial work until a representative used system demonstrates it. The first delivery assumes no relocation.
