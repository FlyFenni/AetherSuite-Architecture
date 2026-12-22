# Aethernet
## 1. Introduction & Design Philosophy
AetherNet is an industrial logistics and compute mod for Hytale grounded in real-world networking and systems engineering principles. Rather than teleporting items across invisible dimensions or controlling entire factory complexes through single-block magic, AetherNet requires true physical infrastructure.

### Core Principles
* **No Magic:** All things are restricted to physical laws - in a matter that Qouality of Life is more important than realism.
* **No P2P Teleportation:** Every data packet - whether a digitized ore block, a crafting command, or a status message—travels physically across laid cables, active switches, and transceivers from node to node. This means no energy transfer or any other form of transportation besides the storage system. (*It's Data, not magic*)
* **Form Follows Function:** Every machine, cable, and rack has a clearly readable purpose and a tangible physical footprint in the world. Scaling up a factory means planning cable ducts, sub-distributors, and server rooms like an actual systems engineer.
* **Scalable Complexity:** In the early game, simple point-to-point copper connections get the job done. As a base grows, natural bottlenecks in bandwidth and distance emerge, rewarding the transition to fiber-optic backbones, redundant RAID storage arrays, and decentralized caching nodes.
* **Physical Security (Dead-Locking):** Infrastructure is tangible and protected. Connected cables and active hardware mechanically lock based on ownership permissions to prevent accidental dismantling or unauthorized tampering.

## 2. Matter-to-Data Conversion (I/O Interfaces)
Before items can be transported, stored, or processed within AetherNet, they must be translated from physical matter into digital data packets at the network edge—and reconstructed back into matter at their destination. Two specialized endcpoints handle this boundary: the Digitizer and the Materializer.

Both of them are only endpoints of the network but they are not any terminal. This is a seperated Block.

### The (Mini-) Digitalizer
The Digitizer is the gateway into the network. It captures physical items from the world or adjacent inventories, deconstructs them at a molecular level, and converts them into routable data packets. It is the key device you need to insert any world material, whether it´s some cobblestone or a sword

* **Gameplay Role:** Serves as a central intake point—for instance as a stand alone device or as a minidevice directly added to an third device.

* **Operation:** Once an item enters the intake buffer, the deconstruction cycle begins. A visible scanning and disassembly animation displays real-time progress on the block. Complex items carrying heavy metadata (such as enchanted tools or filled containers) generate larger data packets than raw resource blocks.

* **Module Scaling:** The base unit uses a single standardized chassis but scales via each three tiers of Modules.
    * **Stack Upgrade**: Higher-tier modules increases the amnount of bloccks digitalized within a cycle, while increasing the necessary bandwith
    * **Compression Upgrade** : Reduces the size oif a digitalized stack per operation significantly regarding to their Tier.

* **Connectivity & Uplink:** Features a direct copper port alongside an SFP Transceiver Slot. A standard copper line suffices for small outposts, whereas high-throughput Digitizers running Tier 3 Stack modules require an SFP transceiver and a fiber-optic uplink to prevent packet backpressure.

*  **Backpressure Handling:** If the target storage array is full or the uplink is saturated, the Digitizer cleanly pauses its cycle without destroying or dropping items.

* **Mini Variant:** The Mini Variant is a smart attached to any inventory and does only allow one upgrade and has no internal storage.

### The (Mini-) Materializer 
The Materializer is the physical counterpart to the Digitizer. It receives requested data packets from the network and reassembles the encoded matter back into tangible items at the destination.

* **Gameplay Role:** Delivers requested gear, building materials, or crafting ingredients precisely where needed—from a personal terminal beside your bed to the material intake of a smelter.

* **Operation:** Upon receiving a data packet, the unit reconstructs the item via a matching assembly animation, outputting it into the physical world or directly into an adjacent target inventory (such as a chest or machine input).

* **Module Scaling:** The base unit uses a single standardized chassis but scales via each three tiers of Modules.
    * **Stack Upgrade**: Higher-tier modules increases the amnount of blocks materialized within a cycle, while increasing the necessary bandwith and energy.


* **Connectivity & Bandwidth:** Also equipped with a native copper port and an SFP Transceiver Slot. When requesting entire loadouts or large build kits from a terminal, a high-bandwidth connection ensures packets arrive uninterrupted so the Materializer can run at full duty cycle.

* **Target Safety:** The Materializer verifies available space in the target inventory before initiating reconstruction, preventing item overflows or loose drops cluttering the factory floor.

* **Mini Variant:** The Mini Variant is a smart attached to any inventory and does only allow one upgrade and has no internal storage.

### The Terminal (Command & Control Interface)
The Terminal is the human-machine interface of AetherNet. Unlike the Digitizer or Materializer, the Terminal never touches, stores, or outputs physical matter itself—it acts purely as a control console for browsing network inventory, monitoring system telemetry, and dispatching logistics orders.

* **Gameplay Role:** Provides centralized access to everything stored across connected RAID arrays and ICM caches. Players can place Terminals in workshops, control rooms, or living quarters without needing physical item routing directly to the console. The only requirement is a wired connection to the Terminal itself.

* **Decoupled Order Routing:** Because a Terminal cannot materialize items on its own, every withdrawal or crafting request requires selecting a target Materializer from the network's available endpoints. A single control-room Terminal can dispatch materials to a Materializer right next to the player, or remotely supply a Materializer feeding an assembly line across the facility.

* **Operation & UI:** Displays live inventory counts, active network throughput, and storage health. When an order is placed, the Terminal generates a lightweight command packet—consuming negligible bandwidth—that instructs the source storage node to route the requested data packets directly to the chosen Materializer.

* **Connectivity:** Equipped with a standard copper port (and optional SFP slot for direct rack integration). Since it only transmits metadata queries and order instructions rather than heavy item payloads, even a basic Tier 1 copper connection is sufficient for responsive operation.

===

## 3. Physical Network Infrastructure (Cables, Transceivers & Switches)

In AetherNet, bandwidth and signal integrity are physical properties rather than abstract numbers or channales. Every connection between two devices requires an actual cable routed through the world, supported by cable anchors (waypoints) and active switching hardware.

Cables are Point-to-Point Conenction and don not support branching or any other conenction in between. Splitting needs a Switch in between.

### Copper Cables (RJ45 Last-Mile)
Copper is the foundational, plug-and-play networking medium. It connects directly into native RJ45 ports without requiring additional transceivers, making it ideal for early-game setups and short "last-mile" connections between local sub-distributors and machines.

* **Five Bandwidth Tiers:** Copper cables come in five distinct manufacturing tiers, each defining a hard ceiling on maximum throughput:
  * **Tier 1:** `64 Mbit/s`
  * **Tier 2:** `128 Mbit/s`
  * **Tier 3:** `256 Mbit/s`
  * **Tier 4:** `512 Mbit/s`
  * **Tier 5:** `1024 Mbit/s` (1 Gbit/s)

* **Waypoint Length & Attenuation:** Signal degradation is calculated along the *actual routed cable length* (measured across all placed cable anchors/waypoints), not straight-line distance. Routing cleanly along walls and ceilings adds realistic cable length.

* **Lossless Zone (~0–100 meters):** In between this length the bandwidth of the cable is 100%. Beyond that is a radical decreased bandwidth until it is complete 0 over the next few meters.
The range of the cable can be extended with additional repeaters. (*see 3.3*)

* **Physical Locking:** Once connected to active ports, copper cables mechanically lock to prevent accidental removal during factory remodeling or griefing.

* **Damping:** A cable has based on its tier and length a fixed damping value which causes the delay in transportation of an item.

### 3.2 Fiber-Optic Cables & SFP Transceivers (Backbone)
When factories scale across multiple halls or high-throughput machines saturate Tier 5 copper, infrastructure shifts to **Fiber-Optic** backbones.

* **Passive Medium:** Unlike copper, fiber-optic cable exists as a single standardized cable type. It carries light pulses rather than electrical signals, making it effectively immune to distance-based attenuation across standard base dimensions.

* **Mandatory SFP Transceivers:** A fiber cable alone cannot transmit data. Both ends of a fiber link must terminate in an **SFP Slot** populated with a matching **SFP Transceiver Module**. Without active transceivers on both sides, the connection remains dead (`LINK_DOWN`).

* **Non-Destructive Upgrades:** Fiber starts where top-tier copper ends (`1024 Mbit/s` / `1G` SFP) and scales upward through `2.5G`, `10G`, and `40G` modules. Once a fiber backbone is laid inside walls or ducts, upgrading network capacity requires only swapping the SFP transceivers at each endpoint—no rewiring needed. For the specific speed both ends should have the same Transceiver Tier. Otherwise the lower tiere defines the speed limit

* **Damping:** A cable has based on its tier and length a fixed damping value which causes the delay in transportation of an item. But it is significantly less than copper
---

### 3.3 Switches, Repeaters & Media Converters (Unified Fabric)
To branch connections, bridge long distances, or transition between fiber backbones and copper last-mile runs, AetherNet uses a unified family of active **Switching Hardware**. Rather than relying on separate logic systems, every distribution device shares the same core architecture and differentiates itself through port configuration and routing capability:

* **Copper Repeater (`2x RJ45`, Pass-Through):** A compact, single-line signal booster designed to sit inside wall ducts or ceiling trays. It acts as a segment endpoint that regenerates the electrical signal back to 100% strength, resetting the waypoint length counter for the next cable run without increasing the cable's maximum bandwidth cap.

* **Media Converter (`1x SFP + 1x RJ45`, Pass-Through):** A compact point-to-point bridge used at the edge of a fiber line. Ideal for connecting a remote standalone machine (such as a pump or quarry Digitizer) directly to a fiber backbone without building a full distribution cabinet.

* **Industrial Sub-Distributor (`8x–48x RJ45 + 2x–4x SFP`, Managed):** The backbone of real-world factory halls. Receives high-bandwidth fiber uplinks from the main server room via SFP ports and breaks them out into multiple short, lossless copper runs for local machines and I/O interfaces.

* **Core Backbone Switch (`16x–32x SFP`, Managed):** High-density rack-mounted switching hardware built for server rooms, interconnecting storage arrays, compute clusters, and hall sub-distributors at multi-gigabit speeds.
---

### 3.4 Switching Logic, Virtual Patching & Cable Aesthetics
Beyond physical link types, AetherNet models realistic packet switching, thermal limits, and non-destructive cable management without burdening server tick performance.

* **Hop-to-Hop Store-and-Forward Protocol:** Data packets do not teleport across multi-hop networks. At each hop, a switch checks downstream link capacity and local buffer availability, reserves the required bandwidth, and holds the packet in transit for the cable's calculated damping delay. Once dispatched onto a link, the payload logically resides inside the target switch—cutting a cable mid-transfer stalls routing rather than destroying items in flight.

* **Backpressure & Thermal Throttling:** When a downstream link or switch buffer is saturated, upstream nodes apply randomized tick backoff retries to prevent synchronized lag spikes. Sustained high utilization generates heat inside switching hardware; switches approaching 100% load suffer severe thermal throttling until traffic is rerouted or balanced. This is only a visual and audio acuistic information. Switches cant be damaged.

* **Managed Switches & Light SONiC:** While standard distribution switches operate plug-and-play (unmanaged), dedicated Managed Switches (8x–16x RJ45) support advanced VLAN segmentation, Quality-of-Service (QoS) priority queues, and failover routing. Inserting a Light SONiC USB Drive unlocks an interactive configuration console with direct JSON config export/import into the local mod directory.

* **Auto-Snap & Virtual Patching:** Routing a cable between two devices via cable anchors automatically binds the link to the next available ports (XYZ:1 to XYZ:2). Applying a Port Label unlocks a virtual patch-panel UI, allowing engineers to logically reassign port mappings or reorganize VLAN groups via drag-and-drop without physically re-laying cables.

* **Parametric Spline Aesthetics:** Because cables exist server-side as lightweight coordinate-and-parameter JSON objects, the client renderer supports customizable visual properties without extra block collisions—including adjustable cable slack/tension and biome-adaptive sheathing overlays (such as jungle vines, 1960s braided telephone cord, or armored industrial conduits).

## 4. Storage Architecture & Caching (1×2 Server Racks)
Rather than relying on tick-heavy multiblock structures or magical infinite drives, AetherNet houses all data storage, redundancy, and caching systems inside standardized 1×2 Server Chassis. Each rack unit functions as a single native multi-tile entity whose exact role is determined by the internal Interface Blade installed into it.


### 4.1 Modular Storage Cards (Three-Part Assembly)
Storage arrays do not accept pre-built drives. Instead, engineers assemble custom Storage Cards from three distinct hardware components, balancing capacity, write throughput, and hardware endurance:

* **Card Housing (Media Type):** Defines what kind of digitized matter the card can store - standard storage, deep bulk storage, fluids, gases, or custom resource types registered via the AetherNet API.

* **I/O Controller Module (Write Throughput):** Governs the card's maximum write speed (ingest rate) when receiving incoming packets from Digitizers or automation pipelines. **To preserve smooth gameplay and responsive order fulfillment, read speed is uncapped across all tiers.**

* **Memory Module (Capacity & TBW Endurance):** Determines raw storage capacity alongside the module's TBW (Total Bytes Written) rating. When Realism Mode is enabled, every written byte consumes durability modified by a slight per-byte wear variance (~0.85x to 1.2x). Once a module hits its TBW limit, it safely transitions into Read-Only Mode—preventing data loss while requiring hardware replacement.
---

### 4.2 Storage Server & RAID Controller
**A Storage Server Blade** provides hot-swappable drive bays for Storage Cards and exposes the array to the network via RJ45 or SFP uplinks. Upgrading the blade with a RAID Controller unlocks enterprise redundancy and performance striping across installed cards:

* **RAID 0 (Striping):** Aggregates the write I/O bandwidth of multiple cards for high-throughput quarry or factory intakes, at the cost of zero fault tolerance if a single module reaches Read-Only status.

* **RAID 1 (Mirroring):** Duplicates all incoming data across paired cards. If one memory module wears out into Read-Only mode, array operation continues uninterrupted and supports live hot-swap rebuilding directly inside the rack.

* **RAID 10 (Mirrored Stripe):** Combines striped write throughput with full mirrored redundancy—serving as the gold standard for mission-critical main storage clusters.

* **Single-Drive Migration:** Arrays operating without RAID redundancy cannot rebuild live. Recovering data from a Read-Only card requires extracting it and performing a manual byte-by-byte transfer onto a fresh card at a workbench, costing both time and external power.
---

### 4.3 Item Cache Memory (ICM)
For massive automated intake bursts that would otherwise saturate standard storage I/O or trigger upstream switch backpressure, AetherNet introduces the Item Cache Memory (ICM)m - a specialized 1×2 write-back cache server equipped with multiple high-speed inputs and outputs.

* **Hardware I/O Amplification:** The ICM features up to 10 module slots for paired I/O and Memory modules and natively boosts their effective throughput by roughly an order of magnitude (e.g., scaling a 256 MB/s Tier 1 I/O module up to 2.5 GB/s).

* **Burst Buffering:** Incoming data streams are absorbed at extreme speed, held in high-throughput cache memory, and drained asynchronously into persistent cold-storage RAID arrays at sustainable write rates.

* **Volatility Risk:** True to real-world high-speed cache hardware, the ICM is strictly volatile. Losing external power while uncommitted data remains buffered inside the ICM results in permanent data loss of all un-flushed items—making redundant power lines and dedicated backup batteries mandatory for safe operation.

---

## 5. Auto-Crafting & Distributed Orchestration
Traditional automation mods couple crafting logic directly to physical execution blocks, locking entire multiblock processors on single stalled jobs. AetherNet separates compute orchestration, recipe storage, and machine execution into distinct networked roles—mirroring modern cluster orchestration.
---
### 5.1 Compute Servers & Hypervisor Virtualization
Crafting jobs are planned and supervised inside 1×2 Compute Server Racks outfitted with modular compute hardware:
* **Bare-Metal Operation (CPU + RAM):** Installing a CPU Module and RAM Module creates a dedicated single-job orchestrator. The CPU governs tree-resolution speed and dispatch latency, while RAM limits the maximum depth and intermediate state complexity of the active crafting graph.

* **Hypervisor Virtualization:** Adding a Hypervisor Module transforms the bare-metal node into a multi-tenant host capable of orchestrating up to $X$ concurrent crafting jobs. Concurrency is bounded dynamically by both the Hypervisor's tier cap and the physical CPU/RAM budget shared across active virtual instances.

* **Pure Control Plane:** Compute servers never hold or assemble physical items. They resolve dependency trees, reserve inventory on storage arrays, dispatch transfer instructions across switches, and monitor completion states.
---

### 5.2 Centralized Recipe Server (Single Source of Truth)
Rather than storing encoded patterns inside individual machine interfaces, AetherNet centralizes all manufacturing definitions inside a dedicated **1×2 Recipe Server:**

* **Live Recipe Streaming:** Recipes are stored server-side as lightweight, parameter-rich JSON objects tagged with unique Job IDs and machine type classifications (`Typus`). When an order runs, the Recipe Server streams the required definitions over the network to active Compute Servers and target machine interfaces.

* **Local Interface Caching (RAM):** By default, machine endpoints stream recipe JSONs on demand. Installing a RAM Module directly into a crafting endpoint caches all recipe definitions associated with recurring Job IDs locally - reducing subsequent production cycles to lightweight Job-ID trigger packets. (*Note: Configuring high-volume recipes as single-item jobs rather than bulk batches bypasses batching efficiency and generates heavy control-plane traffic.*)
---

### 5.3 Promise-Based Execution & Fault Tolerance
To eliminate silent deadlocks caused by jammed machines or missing catalysts, every crafting step operates under an asynchronous Promise Lifecycle defined directly inside the recipe JSON:

* **Watchdog Timeouts & Retries:** Each recipe specifies a `retry_timeout`, `retry_count`, and optional `retry_item` (recovery or reset input). If an expected output fails to materialize within the timeout window, the Promise rejects cleanly, releases reserved compute resources, and automatically re-attempts the step—or aborts with an explicit diagnostic alert once retries are exhausted.

---
### 5.4 Execution Endpoints: Assembler & ANI
AetherNet deliberately leaves physical in-world item transport (belts, pipes, or sorters) to native Hytale mechanics or dedicated logistics mods, focusing strictly on digital endpoint integration:

* **AetherNet Assembler:** A dedicated crafting block built for standard workbench recipes, featuring native RJ45/SFP ports, a local RAM cache slot, and visual assembly feedback.
* **ANI (AetherNet Interface):** A universal machine adapter that bridges external blocks (furnaces, refineries, or third-party mod machines) into the network via soft-dependency API hooks:
    * **Native API Integration:** Mods implementing the AetherNet API expose static machine states (`PROCESSING`, `COMPLETED`, `FAILED`, `STALLED`), allowing the ANI to report deterministic real-time Promise feedback.
    * **Universal Fallback Mode:** On unintegrated blocks, engineers configure per-face I/O roles (Input, Output, Bidirectional) directly on the ANI, relying on the Promise watchdog timeout and output-slot verification to track job completion.

--- 

## 6. Security & Access Control (AAA Architecture)
In multiplayer environments, industrial infrastructure is vulnerable to accidental dismantling, unauthorized inventory withdrawals, and switch configuration tampering. AetherNet enforces security through a combination of centralized role policies and physical hardware locking.

### 6.1 Centralized Authentication Server (Policy Block)
Access control is governed by a dedicated Auth Server (available as a 1×2 Server Rack Blade or standalone security node) connected anywhere on the network:

* **Role & Permission Matrix:** Network administrators register authorized players and permission groups directly inside the Auth Server UI, defining granular privileges for Terminal access, VLAN routing visibility, Recipe Server modifications, and Light SONiC switch management.

* **Segmented Multi-User Access:** Combined with Managed Switch VLANs, an Auth Server allows safe public endpoints—such as an outpost trade Terminal restricted to an isolated Guest-VLAN—while keeping core storage arrays, compute clusters, and volatile ICM nodes completely inaccessible to unauthorized users.

* **Opt-In Enforcement:** When no Auth Server is present on a physical network segment, hardware operates in open standard mode; attaching an active Auth Server immediately enforces policy checks across all connected nodes.

### 6.2 Wired Hardware Dead-Locking
To ensure logical permissions cannot be bypassed by physically dismantling infrastructure, AetherNet applies automatic mechanical locking to active links:

* **Cable-Bound Protection:** Any network device, server rack, or endpoint physically connected via an active RJ45 or SFP link enters a locked state tied to the owning network's security policy.

* **Tamper Resistance:**  Unauthorized players cannot unplug cables, extract Storage Cards or Light SONiC USB drives, or break connected blocks until administrative clearance is granted or the upstream link is properly decommissioned by an authorized engineer.
