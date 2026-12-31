# Three ships, three different constraints

[Core](README.md) · Vehicle studies

## How much hardware can we afford?

The provisional Silo ledger gives 77.76 t. We use **78 t** as a common test point to expose differences between vehicles. With a 20% allowance on dry hardware, the working budget before that allowance is 65 t. The frame takes 17 t, other common systems 15.5 t and all six corner supports together 4 t. The common subtotal is 36.5 t.

| Case | Common systems plus storage and assigned cooling/power, t | Left before 20% allowance, t |
| --- | ---: | ---: |
| Silo | 48.50 | 16.50 |
| Methane | 53.16 | 11.84 |
| Hydrogen direct | 68.93 | -3.93 |
| Hydrogen 90 K + 20 K | 59.26 | 5.74 |

The remaining allowance must cover engines, feed systems, attitude control, service hardware and any missing support equipment. Silo also needs power and thermal hardware within this remainder. The liquid cases use a preliminary thermal calculation at 1.5 AU. Test the full trajectory and power interruptions before relying on these estimates.

## Silo · bulk solids

The attraction is long storage without a cryogenic supply chain. Each of six groups has separate fuel and oxidizer vessels and two candidate paths for each material. The concept would meter pellets, reduce their size if needed and convey material to the propulsion unit. Gas assistance is an option. If a path jams, the proposed recovery is to isolate the affected unit and make it accessible to the service arms. Flow through the remaining paths has to be demonstrated.

The 12 t empty-vessel allowance covers all six pairs. Earlier estimates allocate 9 t to motor packages, 4 t to followers and external mechanisms, 1.5 t to loading equipment, 0.3 t to power and 1.5 t to thermal systems. These add 16.3 t to the 48.5 t subtotal. Applying the allowance once gives 77.76 t. Only 0.2 t remains before reserve for unresolved items, including attitude control.

At 220 s and the assumed 0.6 MN, the ideal total flow would be about 278 kg/s. Test throughput, blockage recovery, wear and electrical demand with inert materials. The oxidizer, feed power, reliable isolation and engine performance remain open. No local propellant supply is assumed.

### How much power would feeding require?

Use Silo with 24 HBM-25 modules. Hold ship dry mass at 78 t. Assume the feed equipment draws 5 or 10 kWh per tonne of combined material. These two values are illustrative. No measured feed energy is available.

| Ship thrust | Ship burn | Pellets used at departure | Feed power | Energy for this burn |
| --- | ---: | ---: | ---: | ---: |
| 600 kN | 10.7 min | 178.9 t | 5.01–10.01 MW | 0.89–1.79 MWh |
| 500 kN | 14.4 min | 200.2 t | 4.17–8.34 MW | 1.00–2.00 MWh |
| 450 kN | 17.8 min | 223.1 t | 3.75–7.51 MW | 1.12–2.23 MWh |

At 600 kN the ship carries 205.1 t and retains 26.2 t for arrival and margin. Lower thrust reduces average power but the longer departure burn uses more pellets. At 300 kN the search found no solution for this configuration.

Supplying the 600 kN case from batteries alone at an assumed usable 150 Wh/kg would require 6.0–11.9 t before accounting for added ship mass. That exceeds the provisional 0.3 t power allocation. The two cold departure stages in the Silo comparison each cover the entire departure. Their ships still need feed power at arrival.

Measure electrical input per tonne and peak load with representative inert material. Then repeat the mass and trajectory calculation with the power source, heat rejection and other ship loads included. The present mass budget cannot establish feasibility.

## Methane · removable tank pairs

A methane ship needs less tank volume than a hydrogen ship in the equal-impulse comparison. The design could use carbon and water recovered at the destination if purification and energy costs permit. Each corner receives separate methane and oxygen tanks. The reference oxygen-to-fuel mass ratio is 3.5.

The main test is to keep both fluids usable during assembly, cruise and a power interruption. Measure heat ingress, power demand, losses and recovery time. The landing site must also supply a usable carbon stream before the ship can rely on local refuelling.

## Hydrogen · removable tank pairs

Hydrogen reduces propellant mass and could use water as the source of both propellants. The working oxygen-to-fuel mass ratio is 6. The challenges are insulation, cold storage, power demand and robot access.

Direct cooling already exceeds the common hardware allowance before motors are included. The two-temperature study assumes a 90 K shield intercepts 75% of the incoming heat. The remaining 5.74 t must also cover the shield itself. Measure shield mass, heat leakage and power-off hold time before accepting the 78 t case as feasible.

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
