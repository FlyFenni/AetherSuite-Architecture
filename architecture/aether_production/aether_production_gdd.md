# Aether: Production
## 1. Introduction & Design Philosophy
Aether: Production is the chemical engineering, material processing, fluid logistics, and Aetherium refinement module of the Aethernet ecosystem for Hytale. While **AetherGrid** governs electricity, steam turbines, and reactors, Aether: Production holds the exclusive monopoly over matter transformation—bridging real-world industrial chemistry (distillation, cracking, gas scrubbing, isotope separation, and water purification) with the rigorously defined chemical rules of **Aetherium (`Ae`)**.

### Core Principles
- **Clark's Chemical Law:** *"Any sufficiently chemically described magic element is indistinguishable from a real existing element."* Aetherium is the sole fictional element in the suite, governed by strict stoichiometry, stereochemistry, and thermodynamic binding affinities rather than arbitrary magic rules.
- **Strict Matter-vs.-Energy Separation:** All fluid pipes, pumps, valves, separation columns, chemical reactors, and ore-processing lines live exclusively inside Aether: Production—supplying purified fuels, coolants, and isotopes to **AetherGrid** without duplicating machinery across modules.
- **Zero-Waste Interconnected Loops:** Byproducts are primary inputs elsewhere. Refinery petroleum coke fires *AetherGrid: Basic* boilers, depleted uranium builds *AetherGrid: Advanced* shielding, Lithium-7 feeds battery banks, and hydrocarbon/water tailings supply Aetherium.
- **Physical Fluid Routing & Control:** Fluids and gases do not teleport. Pressurized block-pipes, flow pumps, and SCADA-actuated control valves enforce real throughput, pressure drops, and isolation safety.
- **Event-Driven Multiblock Validation:** Fractionating towers, steam crackers, air separation units, and high-pressure synthesizers serialize static volume and thermal parameters into JSON upon explicit Controller validation—avoiding tick-heavy block scans.

---

## 2. Fluid Logistics, Piping & Control Valves
Before raw water, sour gas, crude oil, or liquid nuclear fuels can enter processing columns, they must be extracted and routed through physical piping networks.

### 2.1 Pressurized Block-Pipes & Pumps
- **Block-Based Piping Infrastructure:** Fluids and gases travel through dedicated pipe blocks supporting clean multi-way junctions, color/medium coding, and thermal/pressure ratings.
- **Extraction & Pressure Pumps:** Subterranean **Oil & Natural Gas Geysers** require surface wellheads and pumpjacks, while rivers and brine reservoirs feed intake pumps. Pumps establish line pressure (`bar`) required to overcome pipe distance and feed high-pressure reactors.
- **Contamination & Phase Safety:** Mixing incompatible fluids or routing unrefined sour gas into precision turbine lines causes blockages, corrosion, or efficiency penalties in Realism Mode.

### 2.2 Isolation & Proportional Control Valves
- **SCADA-Actuated Flow Control:** Valves act as the physical actuators of **Aether: SCADA** and **Aethernet (ANI)**. Engineers can toggle hard shutoff valves (`OPEN / CLOSED`) or modulate proportional valves (`0%–100%` aperture) to balance reactor coolant, distillation reflux, or fuel injection rates.
- **Hardware Interlocks:** Valves support physical mutual-exclusion pairing—ensuring mutually hazardous reactants (such as simultaneous $\text{AeD}_3$ and $\text{AeT}_3$ fusion injector feeds) cannot open concurrently even if control software fails.
- **Lifecycle Integration:** Triggering **Devalidate** on any connected multiblock Controller automatically commands boundary isolation valves to close before unlocking structure blocks.

---

## 3. Core Industrial Chemistry & Resource Refining
Aether: Production models complete, multi-stage chemical value chains built around real industrial process engineering.

### 3.1 Water Purification Cascade
Raw river or groundwater contains dissolved minerals and suspended solids unsuitable for high-pressure boilers, chemical synthesis, or electrolysis:
- **Multi-Stage Treatment:** Raw Water passes through **Mechanical Filtration** (removing sediment and trace tailings) $\rightarrow$ **Reverse Osmosis (RO)** $\rightarrow$ **Electrodeionization (EDI)** to yield **Ultrapure Water**.
- **Heavy Water & Deuterium Extraction:** Routing purified water through an electrolysis and distillation cascade isolates natural **Deuterium (`33 g` per `1,000 L` of water)** to supply **AetherGrid: Fusion**.

### 3.2 Air Separation Unit (ASU) & Cryogenic Gases
- **Atmospheric Fractionation:** Compresses, cools, and fractionates ambient air into pure **Nitrogen ($\text{N}_2$)**, **Oxygen ($\text{O}_2$)**, and noble trace gases.
- **Cross-Chain Utility:** Oxygen drives dirty Aetherium recovery and oxy-fuel processes, while Nitrogen feeds ammonia synthesis and inert safety purging across volatile chemical lines.

### 3.3 Petrochemical Refining & Gas Processing
Extracted crude oil and raw natural gas undergo full fractionated upgrading:
- **Primary Separation & Gas Scrubbing:** Raw wellhead output separates into crude liquid cuts, raw gas, and **Aetherium-rich Tailings**. Amine scrubbing strips acidic impurities to produce clean **Natural Gas / Methane** for *AetherGrid: Advanced* turbines.
- **Fractional Distillation & Steam Cracking:** Crude oil separates into naphtha, light fuel oil, and heavy residues. **Ethane/Naphtha Steam Crackers** split longer hydrocarbons into **Ethylene/Propylene** (polymers & MTO synthesis) and high-purity **Hydrogen ($\text{H}_2$)**, while heavy bottoms coke into **Petroleum Coke** for solid-fuel boilers.

### 3.4 Nuclear & Fusion Isotope Processing
All radiological fuel preparation occurs inside specialized Aether: Production separation units before entering *AetherGrid* reactors:
- **Uranium Enrichment (`143 → 1 + 142`):** Centrifugal/chemical separation splits `143` units of natural uranium into `1` unit of **U-235** and `142` units of **Depleted Uranium (U-238)**—feeding the `5%` Liquid Fission Fuel (`1 + 19`), `Pu-239` MOX blending (`1 + 99`), and cast **DU Shielding Blocks**.
- **Lithium Isotope Separation (`Li-6` vs. `Li-7`):** Splits refined lithium salts into **Lithium-6** (shipped to the *AetherGrid: Fusion* Tokamak breeding blanket for in-situ Tritium generation) and **Lithium-7** (routed back to *AetherGrid: Basic* for high-capacity battery manufacturing).

---

## 4. Five-Tier Ore Multiplication (`1×` to `16×`)
Rather than scaling ore output through repetitive "Tier 1–5 crusher boxes," Aether: Production multiplies ingot yield by progressively removing gangue, sulfides, and silicate bindings through distinct physical and chemical stages:

| Tier | Processing Chain | Ingot Yield | Required Infrastructure & Media |
| :--- | :--- | :--- | :--- |
| **Tier 1** | Smelting | **1×** | Standard furnace baseline (no beneficiation) |
| **Tier 2** | Crushing $\rightarrow$ Sieving $\rightarrow$ Smelting | **2×** | Mechanical liberation & dry size separation (LV/MV power) |
| **Tier 3** | Crushing $\rightarrow$ Sieving $\rightarrow$ Washing $\rightarrow$ Drying $\rightarrow$ Smelting | **4×** | Water loops, hydro-washers & thermal dryers (outputs mineral tailings) |
| **Tier 4** | Crushing $\rightarrow$ Sieving $\rightarrow$ Washing $\rightarrow$ Drying $\rightarrow$ **Chemical Leaching** $\rightarrow$ Smelting | **8×** | Acid/solvent reactors & ultrapure water stripping metallic impurities |
| **Tier 5** | Crushing $\rightarrow$ Sieving $\rightarrow$ Washing $\rightarrow$ Drying $\rightarrow$ Chemical Leaching $\rightarrow$ **Aethering** $\rightarrow$ Smelting | **16×** | High-pressure $\text{Ae}_3\text{H}$ silicate extraction yielding ~99% pure concentrate |

---

## 5. Aetherium (`Ae`) Geochemistry & Applications
Aetherium is a fine, inert **purple powder** native to Hytale's world chemistry. It cannot be mined directly as a metallic vein; instead, its behavior emerges from one core stereochemical rule: **Aetherium is strongly metallophobic and prefers clustering three `Ae` nuclei around a single hydrogen proton ($\text{Ae}_3\text{H}$), whereas forcing three hydrogen isotopes onto one `Ae` atom ($\text{AeX}_3$) creates extreme steric instability.**

### 5.1 Geochemical Occurrence (Tailings Extraction)
- **Metallophobic Migration:** Because Aetherium repels metallic lattices, ore-washing tailings contain virtually zero Aetherium.
- **Organic & Aqueous Concentration:** Instead, Aetherium accumulates inside hydrocarbon reservoirs and natural water basins—making **Crude Oil & Natural Gas Separator Tailings** (primary source) and **Water Treatment Filter Tailings** (secondary source) the essential feedstocks for Aetherium extraction.

### 5.2 Closed-Loop Ore "Aethering" (`Ae₃H` Cycle)
- **1. Triaetherium Hydride Synthesis ($\text{Ae}_3\text{H}$):** Elemental Aetherium powder is chemically sluggish on its own. Under moderate pressure and mild heat with **Hydrogen ($\text{H}_2$)**, three Aetherium nuclei readily form a stable, symmetric cage around one hydrogen atom ($\text{Ae}_3\text{H}$).
- **2. High-Pressure Silicate Extraction ("Aethering"):** Under high pressure and high temperature, $\text{Ae}_3\text{H}$ reacts with Tier-4 chemically leached ore concentrate—binding stubborn residual **silicates and non-metallic gangue** while leaving behind **~99% pure metal concentrate** that smelts into **16 ingots**.
- **3. Oxygen Regeneration & Recovery:** Silicate-laden ("dirty") $\text{Ae}_3\text{H}$ is treated with pure **Oxygen ($\text{O}_2$)** from the Air Separation Unit. Because the **hydrogen-oxygen bond affinity exceeds the Aetherium-hydrogen bond**, water forms, silicates precipitate out, and secondary tailings remain—allowing engineers to recover most of the Aetherium with only a minor per-cycle recovery deficit that keeps fresh oil/gas tailings permanently valuable.

### 5.3 High-Pressure Aether-Diamonds (Late-Game Storage Media)
- **Crystal Lattice Synthesis:** Compressing pure carbon (from refined **Petroleum Coke** or graphite) with elemental **Aetherium powder** in an extreme-pressure/high-temperature press forms doped **Aether-Diamonds**.
- **Aethernet & SCADA Memory Integration:** Used to craft ultra-high-capacity Memory Modules for **Aethernet** 1×2 Storage Racks and **Aether: SCADA** data loggers. While offering massive 3D crystal-lattice density, writing into the rigid doped lattice introduces higher per-byte wear variance (`0.90x–1.40x` TBW multiplier vs. `0.85x–1.20x` on standard modules)—rewarding engineers who use standard drives for high-frequency write caches and Aether-Diamonds for high-capacity archival storage.

### 5.4 Metastable Aetherium-Hydride Fusion Injectors (`AeX₃`)
Reversing the stable $\text{Ae}_3\text{H}$ ratio by forcing three hydrogen-isotope atoms onto a single Aetherium atom produces short-lived, high-energy carrier fluids for **AetherGrid: Fusion**:
- **Aetherium Hydride ($\text{AeH}_3$):** Synthesized from Aetherium + light Hydrogen ($\text{H}_2$). Short half-life requires just-in-time synthesis prior to reactor startup; exothermic hydrogen release upon injection drastically lowers Tokamak plasma ignition energy.
- **Aetherium Deuteride ($\text{AeD}_3$):** Synthesized from Aetherium + Deuterium. Maximizes fusion reaction density—ideal for rapid neutron generation and **Lithium-6** Tritium breeding cycles.
- **Aetherium Tritide ($\text{AeT}_3$):** Synthesized from Aetherium + Tritium. Maximizes thermal energy output per fusion cycle for peak grid generation.
- **Mutual-Exclusion Hazard:** Injecting $\text{AeD}_3$ and $\text{AeT}_3$ simultaneously triggers an exponential power runaway beyond any SCADA valve response curve—requiring physical valve interlocks in Aether: Production.

---

## 6. Multiblock Lifecycle & Ecosystem Integration
All large process units (Distillation Columns, Steam Crackers, Air Separation Units, Leaching Vats, and High-Pressure Aetherium Reactors) use the unified Controller validation framework if necessary. not defined yet if a single block unit iks enough.

- **Staged Terminal Validation:** Clicking **Validate** executes coordinate bounds checks, chamber volume calculations, pressure/thermal rating serialization, and **Aether: SCADA** endpoint binding across staggered server ticks with live diagnostic log output (`Validating column stages...`, `Computing vessel volume...`, `Binding SCADA valve hooks...`).
- **Dismantle Protection (`multiblock_protection`):** Active structures lock blocks against accidental breaking until **Devalidate** safely isolates valves, flushes volatile buffers, and releases the JSON structure.

```json
{
  "multiblock_id": "aetherprod:aethering_reactor_01",
  "controller_pos": [88, 62, -214],
  "state": "FORMED",
  "static_parameters": {
    "chamber_volume_l": 16000,
    "max_pressure_bar": 250.0,
    "max_temperature_k": 1150.0,
    "ae_recovery_efficiency": 0.94
  },
  "bound_coordinates": [
    [88, 62, -214],
    [89, 62, -214],
    [88, 63, -214]
  ]
}
```