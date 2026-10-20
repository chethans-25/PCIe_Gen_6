# PCIe Protocol Introduction

## PCI and PCI Express

**PCI (Peripheral Component Interconnect)** is a computer bus used to connect peripheral devices to a computer system. Traditional PCI transfers multiple bits simultaneously over a shared set of **parallel signal lines**.

**PCI Express (PCIe)** is the serial, packet-based successor to PCI. Unlike PCI's shared parallel bus, PCIe uses dedicated **point-to-point serial links** between connected devices.

![Overview of PCI Express features and a bidirectional point-to-point link](images/pcie-introduction-overview.png)

*Figure 1: PCIe uses packet-based, point-to-point links with independent paths in both directions.*

## Serial Lanes in PCIe

A PCIe link consists of one or more **lanes**. Each lane contains:

- One differential pair for transmitting data
- One differential pair for receiving data

Because transmit and receive paths are separate, a lane can carry data in both directions at the same time. This is called **full-duplex communication**.

![PCIe link width and the differential transmit and receive pairs in one lane](images/pcie-link-width-and-lane.png)

*Figure 2: A single PCIe lane contains separate differential transmit and receive paths.*

Multiple lanes may be combined to increase link bandwidth. A link width is written as **x1, x2, x4, x8, x16,** and so on, where the number indicates how many lanes make up the link.

> **Key distinction:** PCI operates as a shared parallel bus, whereas PCIe communicates through point-to-point serial lanes.

# PCIe Architecture Overview

PCIe uses a **layered architecture** composed of a software interface and three protocol layers:

1. **Transaction Layer**
2. **Data Link Layer**
3. **Physical Layer**

This separation makes the architecture:

- **Scalable:** link width and performance can evolve without redesigning the entire stack.
- **Modular:** each layer has a defined responsibility and interface.
- **Reusable:** common layer functions can be reused across Root Complexes, switches, and endpoints.
- **Understandable:** dividing protocol behavior into layers simplifies implementation and debugging.

![PCIe software, Transaction, Data Link, and Physical layers](images/pcie-layered-architecture.png)

*Figure 3: The PCIe layered architecture. The Physical Layer contains Logical PHY and Analog/Electrical PHY functions.*

## End-to-End Layered Communication

On the transmitting side, information moves down the stack:

**Software → Transaction Layer → Data Link Layer → Physical Layer → Link**

At the receiving device, the process is reversed:

**Link → Physical Layer → Data Link Layer → Transaction Layer → Software**

Each layer communicates logically with its corresponding peer layer while using the services of the layer below it. The Physical Layer converts the protocol information into signals for transmission and reconstructs the received information at the other end.

![Two PCIe layered devices communicating across a physical link](images/pcie-end-to-end-layered-link.png)

*Figure 4: Data moves down the transmitting stack, crosses the link, and moves up the receiving stack.*

## Layers in PCIe Devices and Switches

PCIe components—including Root Complexes, endpoints, and switch ports—implement the Transaction, Data Link, and Physical Layer functions needed for communication. A switch receives traffic on one port, determines the correct destination, and forwards it through another port. The packet therefore passes through the relevant layer functions at each hop.

![PCIe protocol layers implemented in endpoints and switch ports](images/pcie-layers-in-devices-and-switches.png)

*Figure 5: Endpoints and switch ports contain PCIe protocol-layer functionality.*

## Software View

The software layer is responsible for system-level management of the PCIe hierarchy. Its main activities include:

- **Topology discovery:** finding the PCIe tree beneath the Root Complex.
- **Device enumeration:** assigning identifiers and resources to discovered devices and functions.
- **Device programming model:** configuring devices through their configuration space and registers.
- **Capability discovery:** determining which standard and extended PCIe capabilities a device supports.

![Software responsibilities in the PCIe layered architecture](images/pcie-software-layer-responsibilities.png)

*Figure 6: Software discovers, enumerates, configures, and queries PCIe devices.*

## Transaction Layer

The Transaction Layer provides the primary request-and-completion protocol used by PCIe. Its responsibilities include:

- Defining the basic transaction protocol.
- Supporting transaction types and services, such as Memory, I/O, Configuration, and Message transactions.
- Creating and processing **Transaction Layer Packets (TLPs)**.
- Supporting the producer-consumer communication model.
- Applying transaction ordering rules.
- Supporting traffic classes and Quality of Service (QoS).

QoS determines how traffic is prioritized; protocol error detection and recovery responsibilities are distributed across the PCIe layers.

![Transaction Layer responsibilities in PCIe](images/pcie-transaction-layer-responsibilities.png)

*Figure 7: The Transaction Layer defines transaction types, ordering, services, and QoS behavior.*

## PCIe 6.0 FLIT Mode Overview

PCIe 6.0 introduces **Flow Control Unit (FLIT) mode** for operation at 64 GT/s. The protocol still uses the same high-level layered model, but packets are organized into fixed-size **256-byte FLITs** before transmission.

A simplified transmit path is:

1. **Software** initiates a request or provides data through the device programming model.
2. The **Transaction Layer** creates TLPs containing fields such as prefixes, headers, optional Orthogonal Header Content (OHC), payload, and trailer information as applicable.
3. Transaction-layer content is packed into the TLP portion of a FLIT.
4. The **Data Link Layer** supplies Data Link Layer Packet (DLP) information and manages flow control, acknowledgments, integrity checks, and replay behavior.
5. The **Physical Layer** completes the FLIT with protection information, including CRC and Forward Error Correction (FEC), then scrambles, encodes, and transmits it using PAM4 signaling.

On reception, these operations occur in reverse. The receiver checks the protected FLIT, extracts Data Link and Transaction Layer information, and forwards valid transactions toward the destination software or device logic.

A 256-byte PCIe 6.0 FLIT is organized as shown in the diagram: **236 bytes of TLP content, 6 bytes of DLP information, 8 bytes of CRC, and 6 bytes of FEC protection**.

![PCIe 6.0 transmit and receive architecture in FLIT mode](images/pcie-6-flit-mode-architecture.png)

*Figure 8: PCIe 6.0 FLIT-mode processing across the Transaction, Data Link, and Physical Layers.*

> **Terminology note:** The correct term is **FLIT** (Flow Control Unit), not “fleet.” The Physical Layer subdivisions are commonly described as the **Logical PHY** and **Electrical/Analog PHY**.
