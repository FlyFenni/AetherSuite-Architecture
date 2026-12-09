# Aethernet
## Introduction & Design Philosophy
AetherNet is an industrial logistics and compute mod for Hytale grounded in real-world networking and systems engineering principles. Rather than teleporting items across invisible dimensions or controlling entire factory complexes through single-block magic, AetherNet requires true physical infrastructure.

### Core Principles
* No Magic 
* No P2P Teleportation: Every data packet - whether a digitized ore block, a crafting command, or a status message—travels physically across laid cables, active switches, and transceivers from node to node. This means no energy transfer or any other form of transportation besides the storage system.

Form Follows Function: Every machine, cable, and rack has a clearly readable purpose and a tangible physical footprint in the world. Scaling up a factory means planning cable ducts, sub-distributors, and server rooms like an actual systems engineer.

Scalable Complexity: In the early game, simple point-to-point copper connections get the job done. As a base grows, natural bottlenecks in bandwidth and distance emerge, rewarding the transition to fiber-optic backbones, redundant RAID storage arrays, and decentralized caching nodes.

Physical Security (Dead-Locking): Infrastructure is tangible and protected. Connected cables and active hardware mechanically lock based on ownership permissions to prevent accidental dismantling or unauthorized tampering.

## Matter-to-Data Conversion (I/O Interfaces)
Before items can be transported, stored, or processed within AetherNet, they must be translated from physical matter into digital data packets at the network edge—and reconstructed back into matter at their destination. Two specialized endcpoints handle this boundary: the Digitizer and the Materializer.

Both of them are only endpoints of the network but they are not any terminal. This is a seperated Block.

### The (Mini-) Digitalizer
The Digitizer is the gateway into the network. It captures physical items from the world or adjacent inventories, deconstructs them at a molecular level, and converts them into routable data packets. It is the key device you need to insert any world material, whether it´s some cobblestone or a sword

* <b> Gameplay Role: </b> Serves as a central intake point—for instance as a stand alone device or as a minidevice directly added to an third device.
* <b>Operation: </b> Once an item enters the intake buffer, the deconstruction cycle begins. A visible scanning and disassembly animation displays real-time progress on the block. Complex items carrying heavy metadata (such as enchanted tools or filled containers) generate larger data packets than raw resource blocks.
* <b> Module Scaling: </b> The base unit uses a single standardized chassis but scales via three tiers of Speed Modules. Higher-tier modules reduce the time required to complete each digitization cycle while increasing demand on the connected network uplink. The higher the speed the more data per tick.
* <b> Connectivity & Uplink: </b> Features a direct copper port alongside an SFP Transceiver Slot. A standard copper line suffices for small outposts, whereas high-throughput Digitizers running Tier 3 modules require an SFP transceiver and a fiber-optic uplink to prevent packet backpressure.
*  <b>Backpressure Handling: </b> If the target storage array is full or the uplink is saturated, the Digitizer cleanly pauses its cycle without destroying or dropping items.

### The (Mini-) Materializer 
The Materializer is the physical counterpart to the Digitizer. It receives requested data packets from the network and reassembles the encoded matter back into tangible items at the destination.

* <b>Gameplay Role:</b> Delivers requested gear, building materials, or crafting ingredients precisely where needed—from a personal terminal beside your bed to the material intake of a smelter.

* <b>Operation: </b> Upon receiving a data packet, the unit reconstructs the item via a matching assembly animation, outputting it into the physical world or directly into an adjacent target inventory (such as a chest or machine input).

* <b>Module Scaling:</b> Mirroring the Digitizer, an installable Speed Module (Tier 1 to Tier 3) governs how rapidly incoming packets are rematerialized. Without a module installed, the unit operates at a reliable but modest baseline speed.

* <b>Connectivity & Bandwidth:</b> Also equipped with a native copper port and an SFP Transceiver Slot. When requesting entire loadouts or large build kits from a terminal, a high-bandwidth connection ensures packets arrive uninterrupted so the Materializer can run at full duty cycle.

* <b>Target Safety: </b> The Materializer verifies available space in the target inventory before initiating reconstruction, preventing item overflows or loose drops cluttering the factory floor.