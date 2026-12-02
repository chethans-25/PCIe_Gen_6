# Section 1: Introduction and Overview

## PCI Express Protocol Introduction

### What is PCI?

- **PCI** = Peripheral Component Interconnect. It connects multiple peripherals to the computer motherboard.
- **PCI Express (PCIe)** is the name for the technology known as **3GIO** (Third Generation Input/Output).
- PCIe is **scalable** to x1, x2, x4, x8, x12, x16 and x32 lanes.
- Lanes are **symmetric** (same number of TX and RX paths) and form a **dual-simplex** connection.
- Speed roughly **doubles every generation**: 2.5, 5, 8, 16, 32, 64 GT/s and so on.
- It is a **packet-based** protocol.
- Software is **backward compatible** with PCI and PCI-X.

| | PCI (older) | PCI Express (newer) |
|---|---|---|
| Signaling | Parallel | Serial lanes |

Device A and Device B are connected through TX and RX lanes. The link can be anywhere from 1 to 32 lanes wide.

---

## Link Width and Lanes

- A **lane** contains one **TX path** and one **RX path**.
- A **link** is the connection between two devices. It is made of one or more lanes.
- Data is **serialized** before it is sent and **deserialized** on the receiving side, because PCIe is a serial protocol.

![One lane: a transmitter and receiver pair in each direction](<images/section1/Lane.png>)

*One lane = one TX/RX pair in each direction (dual simplex).*

![Two lane example showing PCS and PMA blocks](<images/section1/two_lanes_example.png>)

*A 2-lane example. Each lane has its own serializer/deserializer (PMA) and encoder/decoder (PCS).*

---

## PCIe Speed and Throughput

| Gen | Introduced | Encoding | Transfer rate per lane |
|---|---|---|---|
| 1 | 2003 | 8b/10b | 2.5 GT/s |
| 2 | 2007 | 8b/10b | 5.0 GT/s |
| 3 | 2010 | 128b/130b | 8.0 GT/s |
| 4 | 2017 | 128b/130b | 16.0 GT/s |
| 5 | 2019 | 128b/130b | 32.0 GT/s |
| 6 | 2022 | PAM-4, FLIT mode (242B/256B FLIT, FEC) | 64.0 GT/s |
| 7 | 2025 (planned) | PAM-4, FLIT mode (242B/256B FLIT, FEC) | 128.0 GT/s |

### Encoding overhead

- **Gen 1 and Gen 2 (8b/10b):** every 8 bits of data become 10 bits. 2 bits are overhead.
- **Gen 3 to Gen 5 (128b/130b):** every 128 bits of data get 2 extra bits, giving 130 bits.
- **Gen 6 (FLIT mode):** data moves in FLITs. For now, treat it as **242 useful bytes out of every 256 bytes**. FLITs are covered later in the course.

![PCIe throughput table and bandwidth formula](<images/section1/pcie_throughput.png>)

### Bandwidth formula

```
Total Aggregate Bandwidth = (Bandwidth x Overhead x Number of Lanes) / Bits per Byte
```

- **Bandwidth** = transfer rate (GT/s)
- **Overhead** = encoding efficiency (for example 128/130)
- **Bits per Byte** = 8

**Example, Gen 5, x1:**

```
32 GT/s x (128/130) x 1 / 8 = 3.938 GB/s
```

**Example, Gen 6, x1:**

```
64 GT/s x (242/256) x 1 / 8 = 7.5625 GB/s
```

### Units

- **GT** = Giga-Transfers
- **Gb** = Gigabits
- **GB** = Gigabytes

**Analogy:** think of cars carrying people. The transfer rate is the number of cars sent. What matters is how many people (useful data) arrive at the other end. The formula above calculates the useful data.

---

## PCIe Topology

![PCIe topology](<images/section1/topology.png>)

### Components

- **CPU** connects to the **Root Complex**.
- **Root Complex (RC)** (also called the host bridge):
  - Connects the CPU and the memory module (DRAM, DDR or LPDDR) to the rest of the topology.
  - Can connect directly to endpoints, to switches, and to PCIe-to-PCI/PCI-X bridges.
- **Switch:**
  - Provides **fan-out** and **aggregation**.
  - Routes packets to the correct device.
  - Contains virtual PCI bridges internally.
- **Bridge:** connects two different buses, for example PCIe to PCIe, or PCI/PCI-X to PCIe (older to newer).
- **Endpoint:** a function in the topology that acts as a device. Examples are a GPU, a network interface card, an accelerator, or a keyboard or mouse.

### Key points

- A device resides on a bus.
- A device has one or more functions.
- Each function is stand-alone.

### Request types

1. Configuration
2. Memory
3. Input/Output (I/O)
4. Message

### Legacy vs native endpoints

- **Legacy endpoints:**
  - May support I/O transactions and locked transactions.
  - Do not require memory addressing above 32 bits.
- **Native PCIe endpoints:** support **64-bit addressing**.

---

## Upstream vs Downstream

![Upstream vs downstream](<images/section1/upstream_vs_downstream.png>)

- The device closer to the **Root Complex** (top) is the **upstream** device. The device or endpoint below it is the **downstream** device.
- Port naming depends on the direction the port faces:
  - A Root Complex port connected to a switch faces **downstream**, so it is a **downstream port**.
  - The switch port connected to the Root Complex faces **upstream**, so it is an **upstream port**.
  - A switch port connected to an endpoint faces **downstream**, so it is a **downstream port**.
  - The endpoint port faces **upstream**, so it is an **upstream port**.

**Next lecture:** continues from here.


---

## PCIe Architecture Overview

PCIe is a **layered architecture**:

1. Software layer
2. Transaction layer
3. Data link layer
4. Physical layer

Benefits of the layered approach:

- **Scalability**
- **Modularity**
- **Reuse**
- **Understandability**

![Layered architecture](<images/section1/layered_architecture.png>)

### How the layers communicate

- Software talks to the transaction layer, the transaction layer talks to the data link layer, and the data link layer talks to the physical layer.
- The **physical layer** has two parts:
  - **Logical PHY**
  - **Analog PHY**
- **Transmit side:** the analog PHY drives the signal onto the link.
- **Receive side:** the analog PHY on the other end receives the signal. The logical PHY converts it as required, and it moves up through the data link layer and transaction layer to the software layer.

![PCI Express layers on two connected devices](<images/section1/pcie_express_layers.png>)

### Layers in PCIe devices

- Every device, whether an endpoint, a switch or the root complex, implements three layers: **transaction layer, data link layer and physical layer**.
- When a packet goes from one device to another, it passes through **all of these layers** at each end. In a switch, the switch core sits between the layer stacks of the ports.

![Layers in PCIe devices](<images/section1/layers_in_pcie_devices.png>)

---

## Software Layer

![Software view](<images/section1/software_view.png>)

The software layer is responsible for:

- PCIe tree **topology discovery**
- **Device enumeration**
- **Device programming model**
- **Device capabilities discovery**

---

## Transaction Layer

![Transaction layer](<images/section1/transaction_layer.png>)

The transaction layer handles:

- **Basic protocol:** what the protocol needs.
- **Transaction types and services:** the types of transactions and the services provided.
- **Producer-consumer model:** the ordering of transactions.
- **Ordering rules**
- **Quality of Service (QoS):** how traffic is serviced, including when there is an error.

---

## PCIe Gen 6 Architecture (Flit Mode)

Gen 6 in Flit Mode (FM, 1b/1b encoding) has the same four layers as earlier generations.

![PCIe 6.0 architecture in Flit Mode](<images/section1/pcie_gen6_Flit_Mode_architecture.png>)

### Transmit flow

1. **Software layer:** the device driver is the source or destination of most data movement. It issues memory, I/O and configuration read/write requests, message requests and completions.
2. **Transaction layer:** builds the **TLP (Transaction Layer Packet)**. Its fields are:
   - Local prefix(es)
   - Header base
   - OHC (Orthogonal Header Content)
   - Data payload
   - TLP trailer

   The transaction layer also does TC/VC mapping, VC arbitration, flow control checking and ordering. TLPs are then placed into a **flit**. The TLP portion of a flit is 236 bytes.
3. **Data link layer:** adds its own information. The flit carries the TLP (236 bytes) plus a DLP (6 bytes), which gives a **242-byte DLL payload**. A transmit replay buffer keeps copies for retry, and DLPs (Nop, ACK/NAK and similar) are multiplexed in.
4. **Physical layer:** adds **CRC (8 bytes)** and **ECC (6 bytes)**, which completes the **256-byte flit**. The flit then passes through byte striping, scrambling, encoding and PAM4 transmission over the differential drivers onto the link. Ordered sets and link training are handled here.

### Receive flow

- The flit is received and checked (CRC/ECC, TLP integrity check) against the expected result.
- If the check passes, the TLPs are extracted from the flit and forwarded up to the transaction layer and then to the software layer.

| Layer | Adds | Result |
|---|---|---|
| Transaction | TLP content | TLP (236 B per flit) |
| Data link | DLP (6 B) | 242 B DLL payload |
| Physical | CRC (8 B) + ECC (6 B) | 256 B flit |

This is where the 242 useful bytes out of 256 bytes used in the Gen 6 bandwidth calculation comes from.

**Coming up in the course:** the different TLP formats, how a TLP carries data, how flits are formed, and the different types of transaction layer and physical layer elements.


---

## Transaction Layer Overview

The transaction layer provides:

- The **basic protocol** with the various **transaction types**.
- The **producer-consumer model** and the **ordering rules**.
- **Quality of Service** and **flow control** mechanisms (covered from the next lecture).

![Transaction layer](<images/section1/transaction_layer.png>)

### TLP in Gen 6 (Flit Mode)

In Gen 6 Flit Mode the software layer hands data to the transaction layer, which builds the **Transaction Layer Packet (TLP)**:

- Local prefix(es)
- **Header base**
- **OHC** (Orthogonal Header Content)
- **Data payload**
- **TLP trailer**

On the transmit side the TLPs go through buffers (VCs). On the receive side they are received into buffers, decoded back into header base, OHC, data payload and TLP trailer, and passed to the software layer. Flits are covered in later lectures.

![PCIe 6.0 architecture in Flit Mode](<images/section1/pcie_gen6_Flit_Mode_architecture.png>)

The TLP format and the TLP assembly/disassembly shown below apply to all encodings: 1b/1b (Gen 6 Flit Mode), 8b/10b and 128b/130b.

### TLP is an end-to-end packet

- A TLP travels **end to end**, between a **requester** and a **completer**. For example, if the root complex sends a request to an endpoint, the endpoint must respond with a **completion**.
- Example: an endpoint sends a request to a switch, the switch forwards it to the root complex, the root complex accepts it and sends a completion to the switch, and the switch routes the completion back to the endpoint.
- The **link protocol** (data link layer) works hop by hop between neighbouring devices. The **end-to-end transaction protocol** works between requester and completer.

![End-to-end transaction protocol vs link protocol](<images/section1/request_and_completion_packet.png>)

---

## Transaction Types

- Backward compatibility with PCI is kept by using the same **memory, I/O and configuration** address spaces.
- PCIe adds one new transaction type: **Messages**.

![Transaction types](<images/section1/transaction_layer_transaction_types.png>)

| Transaction type | Posted / Non-posted | Completion needed? |
|---|---|---|
| Memory Read | Non-posted | Yes |
| Memory Write | **Posted** | No |
| Memory Read Lock | Non-posted | Yes |
| I/O Read | Non-posted | Yes |
| I/O Write | Non-posted | Yes |
| Configuration Read (Type 0 and 1) | Non-posted | Yes |
| Configuration Write (Type 0 and 1) | Non-posted | Yes |
| Message | **Posted** | No |
| AtomicOp | Non-posted | Yes |

- **Posted:** no completion is returned. Memory Write and Message are posted.
- **Non-posted:** the requester expects a **completion** from the other end.

### Abbreviations

| Abbreviation | Meaning |
|---|---|
| MRd | Memory Read Request |
| MRdLk | Memory Read Request, Locked access |
| MWr | Memory Write Request |
| IORd / IOWr | I/O Read / Write Request |
| CfgRd0 / CfgRd1 | Configuration Read, Type 0 / Type 1 |
| CfgWr0 / CfgWr1 | Configuration Write, Type 0 / Type 1 |
| Msg | Message Request without data |
| MsgD | Message Request with data |
| Cpl | Completion without data |
| CplD | Completion with data |
| CplLk | Completion for locked request without data |
| CplDLk | Completion for locked request with data |
| AtomicOp (FetchAdd, Swap, CAS) | Atomic operations |

### Address spaces and basic usage

![Transaction types for different address spaces](<images/section1/transaction_types_for_different_address_types.png>)

| Address space | Transaction types | Basic usage |
|---|---|---|
| Memory | Read, Write | Transfer data to/from a memory-mapped location |
| I/O | Read, Write | Transfer data to/from an I/O-mapped function |
| Configuration | Read, Write | Device function configuration/setup. For example, a root complex reads the configuration of a GPU connected to it. |
| Message | Baseline (including vendor defined) | From event signaling to general-purpose messaging |

---

## TLP Assembly and Disassembly

![TLP assembly and disassembly](<images/section1/TLP_assembly_and_disassembly.png>)

**Transmit side (Device A):**

1. **Software layer** forms the data packet and sends it to the transaction layer.
2. **Transaction layer** adds the **header (HDR)** and the **digest** (optional ECRC).
3. **Data link layer** adds the **sequence number** and the **LCRC**.
4. **Physical layer** adds the **STP** (start of packet) and **End** framing, then the packet is sent over the link.

**Receive side (Device B):** the steps are reversed. The physical layer removes STP and End, the data link layer removes the sequence number and LCRC, and the transaction layer hands the header, data and digest to the software layer.

---

## TLP Core Structure

![TLP core structure](<images/section1/TLP_core_structure.png>)

A TLP consists of a **header**, an optional **data payload** and an optional **ECRC**.

- **Header** (3 or 4 DWs). It can include:
  - Address, requester ID, tag, transaction type, transfer size
  - Completer ID, byte enables
  - No-snoop bit, relaxed ordering bit, traffic class bits, and so on
- **Data payload** (if present):
  - Present for write requests and completions with data.
  - Contains **1 to 1024 DWs** of data.
- **ECRC / digest** (optional): a **32-bit** end-to-end CRC used for end-to-end error checking, if enabled.

---

## TLP Header Formats

A **DW (double word)** is 4 bytes (byte 0 to byte 3). Each header field, such as Fmt, Type and TC (traffic class), is a set of bits within these bytes. For example, a specific Fmt/Type combination identifies a memory read. Each field is covered in detail in later lectures.

![TLP header formats](<images/section1/TLP_Header_Format.png>)

### Memory request

- **3DW header:** carries a **32-bit** address.
- **4DW header:** carries a **64-bit** address (the extra DW holds Address[63:32]).
- Choose 3DW for 32-bit memory addressing and 4DW for 64-bit memory addressing.

![Memory request headers](<images/section1/memory_request.png>)

### I/O request

A **3DW** header with a 32-bit address.

![I/O request header](<images/section1/I_O_Request.png>)

### Configuration request

A **3DW** header. DW2 carries the target **Bus number, Device, Function, Extended register number and Register number**.

![Configuration request header](<images/section1/configuration_Request.png>)

### Message request

A **4DW** header. The example shown is the vendor-defined message header, with a Message Code, Vendor ID and a target BDF if ID routing is used.

![Message request header](<images/section1/Message_Request.png>)

Other headers include the **Completion TLP** header, which is shown in the header format figure above.

---

## Transaction Examples

All examples use the same topology. The root complex connects to Switch A and Switch C. Switch A connects to Switch B and an endpoint. Switch B connects to two endpoints.

### Memory Read (non-posted)

![Memory read example](<images/section1/eg_memory_read_non_posted.png>)

1. The **endpoint** (requester) sends **MRd** to Switch B.
2. Switch B routes it to Switch A, and Switch A routes it to the root complex.
3. The **root complex** (completer) reads the system memory at the given address.
4. It returns **CplD** (completion with data), which goes via Switch A and Switch B back to the endpoint.

### Memory Write (posted)

![Memory write example](<images/section1/eg_memory_write_posted.png>)

1. The **root complex** (requester) sends **MWr** to Switch A.
2. Switch A routes it to Switch B, and Switch B routes it to the endpoint.
3. The **endpoint** (completer) receives the write. **No completion** is returned because the write is posted.

### I/O Write (non-posted)

![I/O write example](<images/section1/eg_I_O_write.png>)

1. The **root complex** sends **IOWr** through Switch A and Switch B to the endpoint.
2. The **endpoint** performs the write.
3. The endpoint returns **Cpl** through Switch B and Switch A to the root complex.
4. The root complex receives the Cpl, which confirms the write completed successfully.

### Configuration Write (non-posted)

![Configuration write example](<images/section1/eg_config_write_non_posted.png>)

1. The **root complex** sends **CfgWr** through Switch A and Switch B to the target endpoint.
2. The **endpoint** performs the configuration write.
3. The endpoint returns **Cpl** through Switch B and Switch A to the root complex.
4. The root complex receives the Cpl, which confirms the write succeeded.

**Next lecture:** Quality of Service and flow control.


---

## Quality of Service (QoS) and Flow Control

### What is QoS?

**Quality of Service** is the ability to manage how data is prioritized between two linked devices. It is built from:

- **Traffic Classes (TC)**
- **Virtual Channels (VC)**
- **Arbitration** (VC arbitration and port arbitration)
- Support for **isochronous** and **asynchronous** (ordinary) traffic

![Quality of Service: channels, mux, demux and receive buffers](<images/section1/QoS.png>)

*Packets from several channels are multiplexed onto the link. The receiver demultiplexes them into per-channel receive buffers and returns credits to the transmitter.*

### Traffic Class (TC)

**Analogy:** an airport has 8 counters. A business class passenger is moved through the queue faster than an economy passenger. A VIP, such as a well-known cricketer, is allowed in immediately and taken to the gate. Traffic classes work the same way.

- There are **8 traffic classes: TC0 to TC7**. **TC7 has the highest priority**.
- The TC is a **3-bit field** in the TLP header (values 0 to 7). For a memory request it sits in DW0 of the header.
- The sender sets this field, and the traffic is processed according to it.

![TC field in the memory request header](<images/section1/QoS_handwritten.png>)

### Virtual Channel (VC)

- A **virtual channel** is like a counter or a buffer (queue).
- Each TC is **mapped to a VC** by the **TC/VC mapping** logic. For example, TC0 goes to VC0, TC1 goes to VC1, and so on up to TC7 to VC7.
- **Analogy:** security tells you which queue to go to based on your ticket class.
- At least **one VC (VC0)** must exist. Mapping TC0 to VC0 is the minimum configuration.
- On the transmit side, the arbitration logic chooses which VC's packet goes onto the link next.

![Virtual channel VC0 to VC7 mapping and arbitration](<images/section1/virtual_channel_mapping_and arbitration.png>)

### QoS example

Packets with higher priority get serviced faster. In this example, packets in **VC1 are transmitted at 3 times the rate of VC0**: for every one VC0 packet, three VC1 packets are sent. This means VC1 has higher priority than VC0.

![QoS example with VC1 at higher priority than VC0](<images/section1/QoS_example_VC1_higher_priority.png>)

### VC arbitration and port arbitration in a switch

A switch has many buffers (queues), each with its own priority.

1. **TC/VC mapping** places incoming packets into the VC buffers of the ingress port.
2. **Port arbitration:** when packets from different ingress ports go to the same egress port, the **port arbiter** decides which port wins.
3. **VC arbitration:** the winners compete by VC priority for the egress port (Port 3 in the figure).

![VC arbitration and port arbitration in a switch](<images/section1/VC_arbitration_and_port_arbitration.png>)

### Prioritized traffic example

Two endpoints send traffic at the same time. One sends ordinary traffic. The other sends **isochronous traffic**, for example from a USB device. The isochronous traffic gets the highest traffic class, so it is processed ahead of the ordinary traffic along its path to system memory.

![Prioritized traffic example](<images/section1/prioritized_traffic_example.png>)

### TC vs VC summary

| | Traffic Class (TC) | Virtual Channel (VC) |
|---|---|---|
| What it is | Priority label in the TLP header (3 bits, TC0 to TC7) | Buffer (queue) in the device, like a counter |
| Role | Says how important a packet is | Holds packets of the TC(s) mapped to it |
| Count | 8 | Up to 8. VC0 is mandatory |

### Ordering (overview)

When many packets arrive at a channel, an ordering mechanism decides how they are handled. There are three ordering types:

- **Strict ordering**
- **Relaxed ordering**
- **ID-based ordering**

These are covered in depth with the ordering rules in a later lecture.

---

## Flow Control

Flow control makes sure a device does not send a packet that the receiver has no space to hold. This avoids inefficiency and retries, and keeps packets moving smoothly across the link.

How it works:

1. Before sending, the transmitter must know whether the **receiver has buffer space** for the packet.
2. The receiver advertises its available buffer space (**credits**) using **Flow Control DLLPs (FCx)** sent from the data link layer.
3. If enough buffer space is available, the transmitter sends the TLP. If not, it **waits** and does not start the transaction.
4. As the receiver frees up buffer space, it **periodically sends Flow Control Update DLLPs** to return credits.

![Flow control example](<images/section1/flow_control_example.png>)

**Next lecture:** PCIe 6.0 overview.


---

## PCIe 6.0 Overview

In PCIe 6.0 Flit Mode, all packets are sent as **flits**.

### What is a flit?

A **flit** (flow control unit) is a fixed-size packet of **256 bytes**. It is new with PCIe 6.0.

![What is a flit](<images/section1/flit.png>)

| Part | Size | Meaning |
|---|---|---|
| TLP info | 236 bytes | Transaction Layer Packet content |
| DLP | 6 bytes | Data Link Layer Packet content |
| CRC | 8 bytes | Cyclic Redundancy Check |
| ECC | 6 bytes | Error Correction Code (FEC info) |
| **Total** | **256 bytes** | |

![Flit information](<images/section1/flit_info.png>)

Key points:

- Flit Mode is introduced with Gen 6. It can also be used at speeds **lower than Gen 6** if the device supports it.
- In Flit Mode the basic unit of transfer is no longer a TLP or a DLLP. They are all **packed into flits**.
- A flit is 256 bytes: 236 B TLP traffic, 6 B DLP traffic, 8 B flit CRC and 6 B flit ECC (FEC info).
- **One or more TLPs** can be packed in a flit. Some TLPs can **span multiple flits**, depending on the payload size.
- **No separate packet** is sent on the link. Every transfer goes inside a flit.
- **ACK/NAK and the retry mechanism apply at flit level**, not to individual TLPs.

### Flit assembly and disassembly

![Flit assembly and disassembly](<images/section1/flit_assenbly_disassembly.png>)

**Transmit side (Device A):**

1. **Software layer** sends the data. The **transaction layer** packs the TLPs together.
2. **Data link layer** adds the **DLP** information.
3. **Physical layer** adds the **CRC and ECC**.
4. The complete **256-byte flit** is sent across the link.

**Receive side (Device B):** the flit is received and decoded in reverse. The physical layer removes CRC and ECC, the data link layer removes the DLP, and only the TLPs are passed up to the software layer.

### Flit across a x16 link

![Flit represented across a x16 link](<images/section1/flit_represented_across_x16_lanes.png>)

On a x16 link, the 256 bytes are striped across the 16 lanes in order, 16 bytes per row:

- **Bytes 0 to 235** (236 bytes) carry **TLP traffic**.
- **6 bytes of DLP** (DLP0 to DLP5) follow the TLP bytes.
- **8 bytes of CRC** (CRC0 to CRC7).
- **6 bytes of ECC / FEC** (ECC0, ECC1, ECC2 for two groups).

236 bytes is the TLP size because the remaining 20 bytes (6 DLP + 8 CRC + 6 ECC) are reserved for the other fields.

### TLP structure in PCIe 6.0

This is one of the important changes made by PCI-SIG. Compare the non-flit mode (NFM, Gen 5 and earlier) TLP with the flit mode (FM) TLP.

![TLP structure in PCIe 6.0 flit mode](<images/section1/TLP_structure_PCIe_6_FM.png>)

| Non-flit mode (NFM) | Flit mode (FM) |
|---|---|
| Start and End framing | Not needed (the flit is fixed size) |
| Sequence number | Not a separate TLP field. The slide's arrow points it toward the OHC area. Sequencing is handled at flit level |
| TLP prefix(es) | **Local TLP prefix(es) only** |
| Header | **Header base** |
| (end-to-end prefix and extra header fields) | **OHC** (Orthogonal Header Content) |
| Data payload | Data payload |
| ECRC | **TLP trailer** |
| LCRC | Replaced by the flit CRC |

- **Only local prefixes** are allowed in FM.
- The **end-to-end prefix content** from NFM has moved into the **OHC**.
- **OHC:** the presence and format of the OHC depend on the TLP type and the features needed.

### New flit TLP structure (example)

A 4DW memory request header is compared in NFM and FM below. The key in the figure shows what is new, unchanged or modified.

![New flit TLP structure example](<images/section1/new_flit_TLP_structure_example.png>)

Major changes from non-flit mode to flit mode:

- **OHC** (Orthogonal Header Content) fields: OHC-A, OHC-B and OHC-C.
- **TS** (Trailer Size) field.
- **PV** and **HV** bits, among other fields.
- The **Tag** field is extended to 14 bits (Tag[13:0]).

Each of these fields is covered in later lectures.


---

## Data Link Layer

The data link layer sits next to (below) the transaction layer. It provides:

- **Point-to-point reliable communication** services
- **Flow control** mechanisms
- **Data integrity** methods
- **Link state protocol**

![Data link layer](<images/section1/data_link_layer.png>)

### DLLP packet format (non-flit mode)

Data Link Layer Packets (DLLPs) are the packets generated by the data link layer itself. The types are:

| DLLP type | Purpose |
|---|---|
| **Ack / Nak** | Acknowledge or reject received TLPs (carries a sequence number) |
| **Flow control** | Advertise buffer credits (header FC credits and data FC credits) |
| **Data link feature** | Exchange link feature support bits |
| **Power management** | Power state management |
| **Vendor specific** | Vendor-defined value |

Each DLLP has a **DLLP type** field, type-specific fields (for example sequence number, credits or link feature support bits) and a **16-bit CRC**. In the figure, green fields are the data link layer header and blue fields are the physical layer header (SDP and END framing).

![DLL packet formats](<images/section1/DLL_packet_format.png>)

---

## Data Link Layer in PCIe 6.0 (Flit Mode)

In Gen 6 Flit Mode, only flits are sent. The data link layer works as follows:

![Data link layer in the Gen 6 architecture](<images/section1/pcie_gen6_Flit_Mode_architecture.png>)

![Data link layer detail (transmit replay buffer, mux and demux)](<images/section1/DLL_Flit_Mode.png>)

- The data link layer **inserts the DLP portion** (6 bytes) of the flit.
- The **TLP portion** (236 bytes) of the flit is put into the **Tx retry buffer** (transmit replay buffer) **before** the flit is sent across the link.
- If an **ACK** comes back from the other side, the entries are **flushed (discarded)** from the retry buffer. Otherwise the flit is **retried from the retry buffer**.
- The data link layer also inserts **Nop flits**. These are needed when the transaction layer has nothing to fill into the TLP portion.
- The **DLP portion is not held** in the Rx or Tx buffers.

![Data link layer (Flit Mode) key points and diagram](<images/section1/DLL_FM_info.png>)

### DLLP format in Flit Mode

- The DLP is **6 bytes**. Byte 0 and byte 1 hold **flit info and the sequence number**. The remaining 4 bytes hold the **DLLP payload**.
- A DLLP can be packed into the DLP portion depending on the encoding field **DP**.
- Fields of bytes 0 and 1:
  - **Flit Type:** flit usage
  - **PF:** prior flit
  - **DP:** DLLP payload (Idle, Nop, Payload flit)
  - **Replay Cmd**
  - **Sequence Number (Seq#)**
- **Not all DLLP types from earlier generations are valid** as DLLP payload in Flit Mode. For example, **Ack and Nak DLLPs are not supported** in the DLLP payload.

![DLL packet format in Flit Mode](<images/section1/DLL_packet_format_FM.png>)

Each DLLP field is covered separately in the data link layer section later in the course.

**Next lecture:** the physical layer and how it operates.


---

## Physical Layer

Each device (Device A and Device B) has a software layer, transaction layer, data link layer and physical layer.

### Ordered sets

The physical layer **sends and receives ordered sets**. Ordered sets help determine whether the **link is up and ready** for communication or not available. Only when the link is up can TLPs and DLLPs from the transaction and data link layers be sent and received. Before that, the ordered sets must be exchanged.

![Ordered set origin and destination](<images/section1/ordered_set_origin_and_destination.png>)

*Ordered sets originate in the physical layer of one device and terminate in the physical layer of the other. They do not go up to the data link layer.*

### Framing in the physical layer (non-flit mode)

The data from the transaction layer or software layer gets a **sequence number and LCRC** in the data link layer. When it reaches the physical layer, the physical layer adds the **STP** (start) and **END** framing identifiers. The packet is then transmitted once the link is up. The receiver checks the data. If it is as expected, it removes STP and END and passes the packet up to the data link layer, transaction layer and software layer.

![TLP assembly and disassembly](<images/section1/TLP_assembly_and_disassembly.png>)

---

## What is a Link?

Before looking at transmission, we need to understand a link.

**Analogy:** a link is like a **road** between two points. If the link road is still under construction, you cannot travel from one point to the other. Once it is fully built, you can go and come back.

![Link analogy with a road](<images/section1/LINK_analogy_with_road.png>)

- The link must be **fully established** before communication starts (**link up**). Otherwise it is **link down**.

## What is a Lane?

One lane = **1 TX + 1 RX**.

| Link width | TX | RX |
|---|---|---|
| x1 | 1 | 1 |
| x2 | 2 | 2 |
| x4 | 4 | 4 |
| x16 | 16 | 16 |

![Lane analogy with roads: x1 and x2](<images/section1/LANE_analogy_with_roads_1.png>)

![Lane analogy with roads: x4 and x16](<images/section1/LANE_analogy_with_roads_2.png>)

### Lanes and link in the topology

A switch is connected to a PCIe card through a link made of one or more lanes.

- A x1 link has one lane (one send and one receive path).
- A x2 link has two lanes.
- The link is established **only once, and only if all lanes are ready**. Like a road, you can go and come back only when the whole road is built. The same holds for x4, x8, x16 and so on.

![Lanes and link topology](<images/section1/PHY_layer_Lane_topology.png>)

## Flits and Lanes

**Analogy:** a **flit is a truck**. Many cars (data) are packed into one truck and sent together. In Gen 6 each truck is **256 bytes**, and only flits are allowed on the lanes.

![Flit analogy with a truck on a road](<images/section1/FLITS_analogy_with_Truck_on_Road.png>)

---

## Physical Layer Architecture

![Physical layer](<images/section1/Physical_layer.png>)

The physical layer has two parts:

| Part | Sub-blocks | Responsibilities |
|---|---|---|
| **Logical PHY** | **MAC** (Media Access Layer) | Link training and status state machine (**LTSSM**), lane-to-lane deskew, 8b/10b or 128b/130b encode/decode, elastic buffer, RS-FEC encode/decode |
| **Analog PHY** (Analog Front End, AFE) | **PCS** (Physical Coding Sublayer) | Receiver detection, power sequencing |
| | **PMA** (Physical Media Attachment layer) | Analog buffers, SerDes (serializer/deserializer), 10-bit interface |

The analog blocks are designed by analog designers. Digital design and verification engineers usually don't work with analog behavior, but a basic understanding of it helps in understanding the protocol.

### MAC (logical PHY)

- Data from the data link layer is raw data. The MAC encodes it:
  - **Gen 1 and Gen 2:** 8b/10b
  - **Gen 3 to Gen 5:** 128b/130b
  - **Gen 6:** **RS-FEC** (Reed-Solomon Forward Error Correction) in flit mode
- The **LTSSM** (Link Training and Status State Machine) sits in the MAC.
- The **elastic buffer** and **lane-to-lane deskew** are handled here.

### PIPE interface

The MAC connects to the PCS and PMA through the **PHY/MAC interface, called PIPE**. It carries TxData, TxDataK, Command, RxData, RxDataK, Status, PCLK and CLK signals.

### PCS

- Detects whether an **endpoint or other device is connected** to the host or root complex (receiver detection).
- Handles **power sequencing** for the connected device.

### PMA

- Contains the **analog buffers** and the **SerDes**.
- The encoded data, for example 10-bit data, must be **serialized** and sent over the TX/RX lane. The SerDes in the PMA does this. On receive, it deserializes.
- The differential **Tx +/-** and **Rx +/-** signals leave from here.

![Physical layer: MAC, PCS and PMA in more detail](<images/section1/phy_layer_deeper.png>)

**Next:** the physical layer in more depth.
