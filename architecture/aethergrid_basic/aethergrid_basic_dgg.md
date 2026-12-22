# AetherGrid: Basic
## 1. Introduction & Design Philosophy
AetherGrid: Basic is the foundational electrical power and thermodynamics module for Hytale within the Aethernet ecosystem. Built around real-world electrical engineering, grid stabilization, and classical thermodynamics, it rejects abstract "magic energy cubes" and lossless infinite batteries in favor of tangible, physically routed power infrastructure.

### Core Principles
- **No Magic Energy:** Electrical power is not an abstract integer pool; it behaves according to voltage tiers, conductor resistance, inductive transmission losses, and active frequency balance—while prioritizing Quality of Life over punishing micro-management.
- **No Wireless Power Teleportation:** Every watt generated must travel across physically routed cables, poles, substations, and transformers from source to load. (*It's Current, not magic.*)
- **Form Follows Function:** Generators, boilers, turbines, substations, and transformer banks occupy clear physical footprints and require logical engineering layouts—from water intake channels to high-voltage transmission corridors.
- **Configurable Realism (QoL Toggle):** By default, AetherGrid: Basic protects players from catastrophic frustration—overloaded lines trip breakers or throttle output rather than burning down bases. Enabling **Realism Mode** unlocks full grid frequency physics ($50\text{ Hz}$ nominal), thermal line limits, and permanent component burnout if safety interlocks are neglected.
- **Zero-Tick-Lag Architecture:** Power lines and multiblock plants do not run continuous per-block world scans. Cables exist as lightweight coordinate-and-parameter JSON splines, while multiblocks register static operational parameters once upon explicit controller validation.

---

## 2. Electrical Fundamentals & Voltage Tiers
Rather than pushing arbitrary energy units through a single universal wire, AetherGrid: Basic divides power distribution into three distinct voltage tiers. Matching conductor cross-sections and transformer stages to facility demand is essential for efficient power delivery.

### 2.1 Voltage Tiers & Cable Infrastructure
Power transmission scales across three standardized voltage levels, each bound to specific cable types, insulation classes, and routing rules:

- **Low Voltage (LV — $230\text{ V} / 400\text{ V}$):**
  - **Gameplay Role:** Local machine hookups, workshop distribution, and early-game point-to-point circuits.
  - **Conductors:** Insulated copper cables routed along walls, ceilings, or floor ducts via cable anchors. Short runs only; high current draw over long LV lines causes steep resistive voltage drop.
- **Medium Voltage (MV — $10\text{ kV} / 20\text{ kV}$):**
  - **Gameplay Role:** Facility-wide distribution trunks connecting powerhouses and industrial halls to local sub-substations.
  - **Conductors:** Heavy armored cables or local utility poles. Balances moderate installation cost with substantially lower transmission losses across medium base distances.
- **High Voltage (HV — $110\text{ kV}+$):**
  - **Gameplay Role:** Long-distance overland transmission linking remote hydro dams, wind ridges, or resource outposts back to the main industrial grid.
  - **Conductors:** Uninsulated overhead aluminum-steel lines suspended between **HV Pylons** via parametric spline routing. Touching live uninsulated HV conductors without safety gear deals severe electrical damage.

### 2.2 Transformers, Substations & Breakers
Machines operate within strict input voltage tolerances. Stepping voltage up for transport and down for consumption requires dedicated switchgear:

- **Step-Up / Step-Down Transformers:** Multi-port units bridging `LV <-> MV` and `MV <-> HV`. Each transformer has a rated apparent power cap ($\text{kVA} / \text{MVA}$); sustained operation above rated capacity builds thermal load.
- **Substations & Distribution Cabinets:** Modular switching yards that split trunk lines into protected branch circuits. Equipped with mechanical or SCADA-controlled **Circuit Breakers** capable of isolating faulted sections or executing automated load shedding.
- **Physical Dead-Locking:** Active power lines and energized switchgear mechanically lock based on ownership permissions (and optional **Aethernet Auth Server** policies), preventing accidental dismantling under load.

---

## 3. Baseline Power Generation (Thermodynamics & Renewables)
AetherGrid: Basic establishes two primary generation paths: weather- and terrain-driven renewables, and a classical thermodynamic steam cycle that forms the mechanical backbone for all later thermal power plants.

### 3.1 Solar Arrays & Environmental Maintenance
Photovoltaic panels provide clean, silent daytime power for early outposts and remote telemetry nodes, governed by real environmental factors:

- **Native DC Output:** Solar panels generate Direct Current (DC) and require an **Inverter** before feeding AC distribution lines or synchronizing with the grid.
- **Weather, Sun Angle & Altitude:** Output scales dynamically with solar elevation, cloud cover, and biome clarity.
- **Surface Soiling & Maintenance:** Exposed panels gradually accumulate dust, sand, or snow depending on biome and weather, reducing conversion efficiency over time. Engineers can restore peak output manually or automate cleaning via sprayers and **Aether: SCADA** triggers.

### 3.2 Wind Turbines & Aerodynamic Placement
Wind generation rewards verticality, terrain awareness, and spatial planning:

- **Altitude & Biome Scaling:** Wind speed increases with elevation and open exposure (coastal cliffs, mountain ridges, open plains), while dense forests or enclosed valleys suffer severe turbulence penalties.
- **Wake Turbulence (Spacing Rule):** Placing wind turbines too close together causes upstream rotors to disrupt airflow for downstream units, sharply reducing yield and accelerating mechanical wear.
- **Vertical Wind turbine:** For sepcial placement on hillside or in Canyons a vertical wind turbine is the only option

### 3.3 Thermal Coal Power: Compact Multiblock vs. Modular Steam Cycle
To support smooth progression without locking players out of early thermal generation, AetherGrid: Basic splits coal-fired power into two distinct architectural tiers: an all-in-one starter multiblock and a fully modular, multi-stage Rankine steam plant.

#### Option A: Compact Coal Power Plant (All-in-One Starter Multiblock)
Designed as a self-contained, plug-and-play entry point into reliable baseline power before players have built dedicated water treatment, large piping networks, or SCADA automation:

- **Unified Structure:** Combines firebox, internal water jacket, single-stage turbine, and alternator into one compact, pre-defined multiblock validated via a single Controller Block.
- **Simple Logistics:** Accepts solid fuel (coal, charcoal, biomass, wood, coke coal, petro coal) and raw water directly through standard ports, outputting steady AC power and ash without requiring external steam pipes or condenser loops.
- **Hard Efficiency & Output Ceiling:** Because internal heat transfer and exhaust condensation are fixed inside the compact chassis, thermal efficiency remains deliberately modest and cannot scale with advanced heat recovery or high-pressure superheating.

#### Option B: Modular Steam Cycle (Custom Multi-Stage Plant)
When industrial demand outgrows compact starter units, engineers decouple each thermodynamic stage into individual machines and custom multiblocks connected via **Aether: Production** fluid/steam pipes:

- **Combustion Chamber (Firebox):** Burns solid fuels (coal, charcoal, petcoke, biomass) with controlled air intake to generate thermal energy (`°C / MW_th`) and ash. Because heat is transferred via dedicated thermal interfaces, the downstream steam loop can later accept heat from gas turbines, nuclear reactors, or fusion cooling loops without rebuilding the turbine hall.
- **Steam Boiler:** Transfers firebox heat into pressurized feedwater, producing saturated or superheated steam. Operating without sufficient water level risks dry-boiling damage in Realism Mode.
- **Steam Turbine & Alternator:** Expands high-pressure steam across scalable multi-stage rotor blades to drive a synchronous generator, delivering far higher megawatt output and rotational inertia than the compact plant.
- **Condenser & Cooling Loop:** Exhaust steam leaving the turbine is condensed back into liquid water using river water intakes, cooling towers, or radiator banks—closing the purified feedwater loop.
- **Feedwater Preheater (Economizer):** Recovers residual waste heat from the condenser or exhaust flue to pre-warm returning condensate before it re-enters the boiler, pushing overall thermal efficiency well beyond the compact multiblock's cap.

---

## 4. Grid Stability, Frequency & Energy Storage
In AetherGrid: Basic, electricity cannot simply sit inside cables. Total active generation must continuously match total active load—especially when **Realism Mode** is active.

### 4.1 Grid Frequency ($50.00\text{ Hz}$) & Inertia
- **Supply-Demand Equilibrium:** When load exceeds generation, turbine rotors slow down and grid frequency drops below $50.00\text{ Hz}$ (*brownout state*, slowing machine cycle speeds). When generation sharply exceeds load, frequency rises above nominal limits.
- **Rotational Inertia (Flywheels):** Heavy mechanical **Flywheel Units** coupled to the grid store kinetic rotational energy. They passively absorb sudden millisecond load spikes (such as large machines starting up), buying time for boilers or automated breakers to respond.
- **Automated Load Shedding:** Using priority relays or **Aether: SCADA** scripts, engineers can configure non-essential factory wings to disconnect automatically if frequency drops below critical thresholds ($< 49.2\text{ Hz}$), protecting core life-support and server infrastructure.

### 4.2 Energy Storage Systems
To bridge millisecond load transients, night cycles, calm weather windows, and sustained industrial bursts, AetherGrid: Basic offers three complementary storage technologies across distinct discharge timescales:

- **Mechanical Flywheels (Kinetic Short-Term Storage):**
  - **Gameplay Role:** Ultra-fast millisecond-to-second kinetic buffer designed to absorb sudden high-inrush spikes (such as large machines starting up or plasma ignition pulses) before slower generators can spool up.
  - **Operation:** Couples heavy, high-RPM vacuum-housed rotors directly to the AC grid via synchronous motor-generators. Converts electrical power into rotational inertia with near-instantaneous response times and virtually unlimited cycle life, balanced against continuous bearing/friction self-discharge losses while spinning.
- **Battery Banks (Electrochemical DC Storage):**
  - **Gameplay Role:** Fast-response short- to medium-term buffering for solar arrays, server rooms, and sub-stations.
  - **Operation:** Requires bidirectional **AC/DC Inverters** to charge from and discharge into the AC grid. Suffers gradual charge/discharge round-trip losses and cycle degradation over extended lifespans.
- **Pumped-Storage Hydroelectricity (Multiblock Reservoir):**
  - **Gameplay Role:** Massive grid-scale bulk energy storage built directly into the terrain.
  - **Architecture:** Connects an **Upper Reservoir** and **Lower Reservoir** (separated by elevation $\Delta y$) via reversible pump-turbines and penstock pipes.
  - **Physics-Based Capacity:** During surplus generation (e.g., midday solar peak), excess power pumps water uphill; during peak demand, water flows back down to generate sustained megawatt output proportional to stored volume $V$ and elevation head $\Delta y$.
---

## 5. Multiblock Lifecycle & Control Architecture
To guarantee server-side performance on large multiplayer worlds, all multiblock power structures (Boilers, Turbines, Cooling Towers, and Pumped-Storage Reservoirs) follow an explicit, event-driven lifecycle governed by a dedicated **Controller Block**.

### 5.1 Explicit Validation & JSON Persistence
- **Zero Passive Scanning:** Placing or removing blocks in the world triggers no background structure checks.
- **Controller Validation Trigger:** Once construction is complete, the engineer initiates validation from the Controller UI. The controller scans bounding coordinates once, calculates static physical constants (chamber volume $V$, head height $\Delta y$, thermal transfer surface), and serializes the active machine state and occupied coordinates into a persistent **JSON Structure Object**.
- **Staged Boot & Shutdown Logs:** Validation and devalidation execute across a few staggered server ticks while streaming live diagnostic steps to the Controller Terminal UI (`Scanning coordinates...`, `Calculating chamber volume...`, `Binding SCADA endpoints...`), eliminating tick spikes while giving clear fault feedback if a block is missing.

### 5.2 Devalidation & Structural Protection
- **QoL Dismantle Lock (`multiblock_protection`):** While a structure is in `FORMED` state, occupied blocks are protected from accidental breaking until the engineer triggers **Devalidate** at the Controller—cleanly closing valves, unregistering SCADA hooks, and unlocking the blocks for safe disassembly.

```json
{
  "multiblock_id": "aethergrid:steam_turbine_unit_01",
  "controller_pos": [210, 68, -145],
  "state": "FORMED",
  "static_parameters": {
    "nominal_frequency_hz": 50.0,
    "max_output_mw": 24.5,
    "inertia_constant_s": 4.2,
    "thermal_efficiency": 0.38
  },
  "bound_coordinates": [
    [210, 68, -145],
    [211, 68, -145],
    [212, 68, -145]
  ]
}
```

---

## 6. Ecosystem Integration (Aethernet & Aether: SCADA)
AetherGrid: Basic is designed from day one to operate both standalone and as a tightly integrated telemetry layer inside the wider Aethernet suite:

- **ANI & Telemetry Ports:** Transformers, Substations, Battery Banks, and Multiblock Controllers expose native data ports for **Aethernet** and **Aether: SCADA**, streaming real-time voltage, amperage, frequency ($\text{Hz}$), reservoir fill levels, and thermal states without polling overhead.
- **Remote Grid Orchestration:** Connected to **Aether: SCADA**, engineers can script full power-plant automation—from black-start sequences and flywheel engagement to priority-based brownout shedding and predictive solar-panel cleaning schedules.