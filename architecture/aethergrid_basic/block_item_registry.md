# AetherGrid: Basic — Block & Item Registry

## 1. Placeable Blocks

### 1.1 Power Generation (Renewables & Compact Starter Plant)
| Registry ID | Display Name | Category | Multiblock / Role | Functional Description |
| :--- | :--- | :--- | :--- | :--- |
| `aethergrid:solar_panel_lv` | Solar Panel (LV) | Standalone Block | DC Generator | Generates DC power based on sun angle, weather, and altitude; accumulates biome-dependent surface soiling over time. |
| `aethergrid:panel_cleaner_sprayer` | Automated Surface Sprayer | Standalone Block | Utility / Maintenance | Consumes water to wash adjacent solar panels and restore peak conversion efficiency (SCADA-triggerable). |
| `aethergrid:wind_turbine_nacelle` | Wind Turbine Nacelle | Standalone Block | AC Generator Hub | Core wind generator block; output scales with elevation, biome wind exposure, and wake-turbulence spacing. |
| `aethergrid:wind_tower_mast` | Reinforced Turbine Mast | Structural Block | Wind Tower | Structural tower block used to elevate nacelles into higher laminar wind layers. |
| `aethergrid:compact_coal_controller` | Compact Coal Plant Controller | Multiblock Controller | Compact Coal Plant | Validates the all-in-one starter coal plant, streams staged terminal logs, and locks structure blocks (`FORMED`). |
| `aethergrid:compact_coal_casing` | Reinforced Boiler Casing | Multiblock Casing | Compact Coal Plant | Outer structural shell for the starter coal power plant. |
| `aethergrid:compact_coal_firebox` | Integrated Grate Block | Multiblock Core | Compact Coal Plant | Internal combustion core determining baseline solid-fuel burn rate. |
| `aethergrid:compact_coal_port` | Compact Plant I/O Port | Multiblock Port | Compact Coal Plant | Unified interface for solid fuel input, ash output, raw water intake, and LV/MV power tap. |

---

### 1.2 Modular Rankine Steam Cycle (Custom Multi-Stage Plant)
| Registry ID | Display Name | Category | Multiblock / Role | Functional Description |
| :--- | :--- | :--- | :--- | :--- |
| `aethergrid:firebox_controller` | Industrial Firebox Controller | Multiblock Controller | Firebox Multiblock | Validates the modular combustion chamber and tracks thermal output (`°C / MW_th`). |
| `aethergrid:refractory_brick_casing` | Refractory Brick Casing | Multiblock Casing | Firebox Multiblock | Heat-resistant brick housing containing high-temperature solid-fuel combustion. |
| `aethergrid:burner_grate_block` | Combustion Grate | Multiblock Core | Firebox Multiblock | Internal grate floor scaling maximum fuel throughput (coal, charcoal, biomass, petcoke). |
| `aethergrid:thermal_transfer_plate` | Thermal Interface Plate | Multiblock Interface | Firebox ↔ Boiler | Conducts thermal energy from the firebox directly into an adjacent Steam Boiler structure. |
| `aethergrid:steam_boiler_controller` | Steam Boiler Controller | Multiblock Controller | Steam Boiler | Validates pressurized boiler volume, water level safety, and steam generation parameters. |
| `aethergrid:pressure_vessel_casing` | Pressurized Boiler Casing | Multiblock Casing | Steam Boiler | High-pressure containment shell for saturated and superheated steam generation. |
| `aethergrid:boiler_heating_tube` | Heat Exchanger Tube Block | Multiblock Core | Steam Boiler | Internal tube bundle scaling water-to-steam conversion rate per tick. |
| `aethergrid:steam_turbine_controller` | Steam Turbine Controller | Multiblock Controller | Steam Turbine | Validates rotor stages, calculates nominal power (`MW`) and rotational inertia constant. |
| `aethergrid:turbine_housing_casing` | Turbine Steel Casing | Multiblock Casing | Steam Turbine | Outer containment housing for multi-stage steam expansion. |
| `aethergrid:turbine_rotor_core` | Multi-Stage Rotor Core | Multiblock Core | Steam Turbine | Central shaft block scaling turbine expansion stages and thermodynamic efficiency. |
| `aethergrid:synchronous_alternator` | Synchronous Alternator Block | Multiblock Core | Steam Turbine | Converts mechanical shaft torque into grid-synchronized `50.00 Hz` AC power. |
| `aethergrid:condenser_unit` | Steam Condenser Unit | Multiblock Core | Cooling Loop | Condenses low-pressure exhaust steam back into liquid feedwater using external cooling water. |
| `aethergrid:cooling_tower_casing` | Cooling Tower Casing | Multiblock Casing | Cooling Tower | Structural shell for closed-loop evaporative/radiative cooling towers. |
| `aethergrid:economizer_block` | Feedwater Preheater (Economizer) | Multiblock Core | Heat Recovery | Recovers residual flue/condenser waste heat to pre-warm returning boiler feedwater. |

---

### 1.3 Universal Multiblock Ports
| Registry ID | Display Name | Category | Multiblock / Role | Functional Description |
| :--- | :--- | :--- | :--- | :--- |
| `aethergrid:multiblock_item_port` | Industrial Item Hatch | Multiblock Port | Universal I/O | Inserts solid fuels and extracts combustion ash across validated multiblocks. |
| `aethergrid:multiblock_fluid_port` | Industrial Fluid/Steam Hatch | Multiblock Port | Universal I/O | Bridges feedwater, steam, and cooling loops with **Aether: Production** block-pipes. |
| `aethergrid:multiblock_power_tap` | Generator Power Tap | Multiblock Port | Universal Power Out | Outputs generated AC power onto LV, MV, or HV grid conductors. |
| `aethergrid:multiblock_scada_port` | Telemetry & ANI Data Port | Multiblock Port | SCADA / Aethernet | Exposes real-time temperature, pressure, RPM, and control hooks to **Aethernet** and **Aether: SCADA**. |

---

### 1.4 Grid Infrastructure, Transformers & Switchgear
| Registry ID | Display Name | Category | Voltage Tier / Role | Functional Description |
| :--- | :--- | :--- | :--- | :--- |
| `aethergrid:cable_anchor_lv` | LV Wall/Ceiling Cable Anchor | Waypoint Block | LV (`230V / 400V`) | Physical routing anchor for insulated low-voltage copper JSON-spline cables. |
| `aethergrid:utility_pole_mv` | MV Utility Pole | Pole Block | MV (`10 kV / 20 kV`) | Medium-voltage distribution pole supporting overhead armored/insulated MV runs. |
| `aethergrid:hv_transmission_pylon` | HV Lattice Transmission Pylon | Pylon Structure | HV (`110 kV+`) | Long-distance overland tower suspending uninsulated high-voltage conductors. |
| `aethergrid:inverter_dc_ac` | Bidirectional DC/AC Inverter | Converter Block | DC ↔ AC (`LV/MV`) | Synchronizes DC sources (Solar Panels, Battery Banks) with the `50 Hz` AC grid. |
| `aethergrid:transformer_lv_mv` | Distribution Transformer (LV ↔ MV) | Transformer Block | `LV ↔ MV` | Steps voltage up or down within a rated `kVA` thermal load limit. |
| `aethergrid:transformer_mv_hv` | Substation Power Transformer (MV ↔ HV) | Transformer Block | `MV ↔ HV` | High-capacity substation unit linking facility trunks to overland HV transmission lines. |
| `aethergrid:substation_switchgear` | Substation Switchgear Cabinet | Switchgear Block | Distribution / SCADA | Splits trunk feeders into protected branch circuits with live telemetry reporting. |
| `aethergrid:circuit_breaker_block` | Automated Circuit Breaker | Protection Block | Fault / Load Shedding | Trips on overcurrent or executes SCADA-driven load shedding when frequency drops below `49.2 Hz`. |

---

### 1.5 Energy Storage & Grid Stabilization
| Registry ID | Display Name | Category | Storage Timescale | Functional Description |
| :--- | :--- | :--- | :--- | :--- |
| `aethergrid:flywheel_unit` | Vacuum Flywheel Unit | Standalone / Stackable | Milliseconds–Seconds | Stores kinetic rotational inertia to absorb sudden inrush load spikes and stabilize `50 Hz` frequency. |
| `aethergrid:battery_rack_basic` | Electrochemical Battery Bank | Standalone Block | Minutes–Hours (DC) | Modular DC energy storage; higher-tier cells utilize **Lithium-7** from *Aether: Production*. |
| `aethergrid:pumped_hydro_controller` | Pumped-Storage Hydro Controller | Multiblock Controller | Hours–Days (Bulk) | Validates upper/lower reservoirs, elevation head $\Delta y$, and water volume $V$. |
| `aethergrid:reversible_pump_turbine` | Reversible Pump-Turbine Unit | Multiblock Core | Pumped Hydro | Pumps water uphill during power surplus and generates megawatt AC power during peak demand. |
| `aethergrid:dam_intake_grate` | Reservoir Intake / Outflow Grate | Multiblock Port | Pumped Hydro | Water interface connecting penstock flow to upper and lower terrain reservoirs. |

---

## 2. Non-Placeable Items (Cables, Tools & Components)

### 2.1 Conductor Spools (JSON-Spline Wiring Items)
| Registry ID | Display Name | Category | Voltage Tier | Functional Description |
| :--- | :--- | :--- | :--- | :--- |
| `aethergrid:lv_copper_coil` | Insulated LV Copper Cable Spool | Conductor Item | LV (`230V / 400V`) | Connects LV anchors and machines; suffers steep resistive drop over long distances. |
| `aethergrid:mv_armored_coil` | Armored MV Distribution Cable Spool | Conductor Item | MV (`10 kV / 20 kV`) | Connects MV poles and facility substations with low medium-range losses. |
| `aethergrid:hv_acsr_conductor` | Uninsulated HV ACSR Conductor Spool | Conductor Item | HV (`110 kV+`) | Spans between HV pylons for long-range transport; deals severe shock damage on bare contact. |

### 2.2 Engineering Tools & Maintenance Items
| Registry ID | Display Name | Category | Slot / Usage | Functional Description |
| :--- | :--- | :--- | :--- | :--- |
| `aethergrid:multimeter_tool` | Industrial Grid Multimeter | Handheld Tool | Right-Click Inspection | Reads live line voltage, current load, `50 Hz` grid frequency, transformer heat, and solar soiling `%`. |
| `aethergrid:phase_wrench` | Insulated Phase Wrench | Handheld Tool | Configuration / Dismantle | Configures port I/O directions, toggles manual breakers, and safely rotates unlocked components. |
| `aethergrid:cleaning_brush_kit` | Photovoltaic Cleaning Brush | Maintenance Tool | Manual Cleaning | Manually removes dust, sand, or snow buildup from solar panels in early-game outposts. |
| `aethergrid:insulating_gloves` | High-Voltage Insulating Gloves | Protective Gear | Off-Hand / Equipment | Protects engineers from electrical shock when working near live switchgear or HV lines. |

### 2.3 Crafting Components & Sub-Assemblies
| Registry ID | Display Name | Category | Used In | Functional Description |
| :--- | :--- | :--- | :--- | :--- |
| `aethergrid:photovoltaic_wafer` | Photovoltaic Silicon Wafer | Crafting Component | `solar_panel_lv` | Core light-converting cell array required to assemble LV solar panels. |
| `aethergrid:copper_stator_winding` | Copper Stator Winding | Crafting Component | Alternators, Turbines, Inverters | Heavy electromagnetic coil assembly for generators, flywheels, and transformers. |
| `aethergrid:turbine_blade_assembly` | Steel Turbine Blade Stage | Crafting Component | `turbine_rotor_core` | Precision-balanced rotor blades used to craft and scale steam turbine stages. |
| `aethergrid:hv_ceramic_insulator` | High-Voltage Ceramic Insulator | Crafting Component | `hv_transmission_pylon`, Transformers | Dielectric isolation bell preventing arc flashovers on MV/HV hardware. |
| `aethergrid:li7_battery_cell` | Lithium-7 Electrochemical Cell | Crafting Component | `battery_rack_basic` | High-density rechargeable cell crafted using **Lithium-7** byproduct from *Aether: Production*. |