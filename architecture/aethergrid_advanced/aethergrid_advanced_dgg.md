# AetherGrid: Advanced
## 1. Introduction & Design Philosophy
AetherGrid: Advanced expands the baseline electrical grid into high-density industrial power generation. Moving beyond solid fuels and weather-dependent renewables, it introduces hydrocarbon gas/oil combustion, Combined Cycle Gas Turbines (CCGT), and closed-loop nuclear fission—built around thermodynamic cascading, isotopic mass balance, and tight integration with **Aether: Production** and **Aether: SCADA**.

### Core Principles
- **Thermodynamic Cascading:** High-temperature exhaust is never wasted. Gas turbines feed waste heat directly into downstream steam loops, rewarding integrated multi-stage thermal architecture over isolated single-block generators.
- **Zero-Waste Resource Loops:** Refining and nuclear fuel chains follow strict stoichiometric ratios where virtually every byproduct serves a physical purpose—from petroleum coke boosting coal fireboxes to depleted uranium shielding reactor cores.
- **Clean Module Boundaries:** AetherGrid: Advanced handles **power generation, thermal conversion, and reactor physics**, whereas all upstream chemical refining, gas scrubbing, enrichment, and fluid piping reside strictly inside **Aether: Production**.
- **Configurable Realism & QoL:** Server administrators can toggle nuclear waste policies (`mox_zero_waste`) and thermal failure thresholds independently, balancing authentic engineering depth with multiplayer-friendly Quality of Life.
- **Event-Driven Multiblock Execution:** Large power complexes rely on explicit Controller validation, staged diagnostic terminal logs, and serialized JSON structure state—eliminating continuous world-scanning tick overhead.

---

## 2. Hydrocarbon & Combined Cycle Power (CCGT)
Once industrial facilities scale past solid-fuel boilers, AetherGrid: Advanced unlocks high-output gas and liquid hydrocarbon generation fed by purified fuels from **Aether: Production**.

### 2.1 Hydrocarbon Deposits & Fuel Integration
- **Oil & Natural Gas Geysers:** High-pressure subterranean reservoirs discovered across world biomes. Extracted via **Aether: Production** pumpjacks and wellheads before undergoing separation, scrubbing, and cracking. Geysers are infinite options but has random values. All geysers have random designed min and max values. 
    - **`min_value`:** Defines the minimal value that is beeing extracted from the geysers
        - **Oil:** Minimal extraction rate with the usage of the minimum energy for the pumpjack
        - **Gas:** Minimal rate of the gas coming out of the geyser
    - **`max_value`:** Defines the maximal value that is beeing extracted from the geysers
        - **Oil:** Maximal extraction rate with the usage of the maximum energy for the pumpjack
        - **Gas:** Maximal rate of the gas coming out of the geyser

    

- **Purified Fuel Grades:** Turbines and boilers require clean, standardized fuel cuts (purified natural gas, methane, light fuel oil) supplied via pressurized fluid pipelines. Feeding unrefined raw gas causes fouling, steep efficiency drops, and turbine blade damage in Realism Mode.
- **Petcoke Cross-Loop:** Heavy refinery residues processed into **Petroleum Coke** in *Aether: Production* route straight back into *AetherGrid: Basic* solid-fuel fireboxes as a high-calorific fuel upgrade.

### 2.2 Industrial Gas Turbines (Brayton Cycle)
- **Fast-Response Peak Generation:** Unlike slow-heating coal boilers, Industrial Gas Turbines spool up rapidly, making them ideal for compensating sudden grid frequency dips or nighttime solar drops under **Aether: SCADA** control.
- **Air-Fuel Compression:** Draws ambient air and pressurized fuel gas into an internal combustion chamber, expanding hot exhaust gases across turbine stages to drive a high-output synchronous alternator.
- **High-Temperature Flue Exhaust:** Leaves the gas turbine at extreme exhaust temperatures—providing the primary thermal input for combined-cycle recovery.

### 2.3 Combined Cycle Gas Turbine (CCGT / GuD Power Plant)
To achieve peak fossil-fuel efficiency, engineers couple an Industrial Gas Turbine directly into the modular Rankine steam architecture established in *AetherGrid: Basic*:

- **Heat Recovery Steam Generator (HRSG):** Replaces the coal firebox in a modular steam loop. Captures hot exhaust gases from one or more Gas Turbines to boil pressurized feedwater into superheated steam without burning additional fuel.
- **Dual-Stage Shaft Power:** Both the primary Gas Turbine alternator and the secondary Steam Turbine alternator synchronize onto the same MV/HV bus, dramatically increasing total megawatt output per unit of fuel consumed.

---

## 3. Nuclear Fission & Closed Fuel Cycle
AetherGrid: Advanced introduces a high-density **Liquid-Fuel Fission Reactor** governed by real natural uranium isotope ratios (`143:1`), breeder physics, and radiation shielding mechanics.

### 3.1 Isotope Mass Balance & Fuel Processing
All enrichment, chemical mixing, and reprocessing steps occur in **Aether: Production** before entering the reactor loop:

- **Natural Uranium Separation (`143 → 1 + 142`):** Processing `143` units of mined uranium yields `1` unit of **Enriched Uranium (U-235)** and `142` units of **Depleted Uranium (U-238)**—reflecting natural ~0.7% isotopic abundance.
- **Primary Liquid Nuclear Fuel (`1 + 19 = 20`):** Blending `1` unit of Enriched Uranium with `19` units of Depleted Uranium produces `20` units of `5%`-enriched **Liquid Fission Fuel**. Liquid-phase fuel eliminates complex 3D fuel-rod grid ticking inside the core, allowing deterministic flow, temperature, and reactivity simulation.
- **Plutonium Breeding & MOX Cycle (`1 + 99 = 100`):** Exposing remaining Depleted Uranium (`123` surplus units from the initial batch) to core neutron flux breeds **Plutonium-239 (Pu-239)**. Mixing `1` unit of bred `Pu-239` with `99` units of Depleted Uranium yields `100` units of high-energy **Liquid MOX Fuel**.
- **Zero-Waste QoL Setting (`mox_zero_waste`):**
  - **`true` (Default QoL):** Completing the full enrichment, breeding, and MOX cycle burns fuel completely residue-free—rewarding advanced engineering with a closed, waste-free fuel loop.
  - **`false` (Hardcore Realism):** MOX burnup produces minor high-level fission byproducts requiring active cooling and shielded containment.

### 3.2 Liquid-Fuel Fission Reactor Architecture
- **Core & Coolant Loop:** Liquid fuel circulates through a validated multiblock reactor vessel controlled by moderator insertion and primary coolant flow (**Aether: Production** pipes and SCADA valves). Thermal output drives external heat exchangers feeding **AetherGrid: Basic** steam turbines and condensers.
- **Depleted Uranium Shielding (Zero-Remainder Loop):** The final ~22–23 leftover units of Depleted Uranium from each `143`-unit natural batch are cast into **DU Shielding Blocks** surrounding the reactor vessel:
  - **Radiation Containment:** Suppresses hazardous ambient radiation around active cores, protecting nearby engineers and control rooms.
  - **Neutron Reflection Bonus:** A complete DU outer shell reflects escaping neutrons back into the active core, boosting `Pu-239` breeding efficiency at lower, safer operating temperatures.

---

## 4. Multiblock Lifecycle, Safety Interlocks & SCADA Integration
All advanced generation plants (Gas Turbines, HRSG Boilers, Fission Reactors) inherit the deterministic Controller lifecycle and integrate tightly with **Aether: SCADA**.

### 4.1 Static Validation & Staged Terminal Logs
- **One-Time Parameter Binding:** Activating **Validate** on the Controller Block scans the structure across staggered server ticks, computing exact shielding coverage, neutron reflection multipliers, thermal transfer capacity, and fuel flow limits before locking the JSON structure (`FORMED`).
- **Diagnostic Boot & Shutdown Output:** Streams live step-by-step status lines (`Checking DU shielding integrity...`, `Pressurizing primary fuel loop...`, `Binding SCRAM endpoints to SCADA...`) and locks blocks against accidental dismantling (`multiblock_protection = true`) until explicitly devalidated.

```json
{
  "multiblock_id": "aethergrid:liquid_fission_reactor_01",
  "controller_pos": [142, 64, -310],
  "state": "FORMED",
  "static_parameters": {
    "du_shielding_coverage": 1.0,
    "neutron_reflection_bonus": 1.15,
    "max_thermal_output_mw": 480.0,
    "mox_zero_waste": true
  },
  "bound_coordinates": [
    [142, 64, -310],
    [142, 65, -310],
    [141, 64, -310]
  ]
}
```

### 4.2 Automated SCRAM & Grid Regulation
- **Hardware & Software Interlocks:** Reactor controllers expose real-time telemetry (core temperature, coolant flow rate, neutron flux, radiation level) and instant control inputs (`SCRAM`, valve aperture, reactivity trim) to **Aethernet** and **Aether: SCADA**.
- **Emergency SCRAM:** In Realism Mode, loss of primary coolant flow or severe grid frequency decoupling triggers automated emergency fuel dump into sub-critical holding tanks, preventing core meltdowns when properly interlocked.