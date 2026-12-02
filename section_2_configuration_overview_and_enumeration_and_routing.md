# Section 2: Configuration Overview, Enumeration and Routing

## Configuration Overview

### What is the PCI configuration space?

The configuration space:

- Holds **device information** and can **identify the device**.
- Provides **key details** of the device.
- Is **accessed by address** (offset).
- Provides **additional features**, such as power saving and faster data handling.

Every **switch** and **endpoint** has its own configuration space. It is shown as a **C** box on each port in the figure.

![PCIe configuration space in the topology](<images/section2/PCIe_Configuration_space.png>)

There are two types of configuration header:

| Header | Used by | Notes |
|---|---|---|
| **Type 1** | Switch (bridge) | Has bus number and address range registers for routing |
| **Type 0** | Endpoint (non-bridge function) | Has up to 6 BARs |

![Type 1 header in switches and Type 0 header in endpoints](<images/section2/PCIe_configuration_space_with_header_examples.png>)

The next lectures cover what each header contains, how it is programmed, and how it is used.

### Prefetchable vs non-prefetchable memory

This is needed for the BAR discussion later.

- **Prefetchable memory:** the data can be **read ahead of time**, for example reading system memory into a cache and operating on the cache. Reading has no side effects.
- **Non-prefetchable memory:** you operate on the memory location directly. A read or write may change the state, so you cannot go back and regain the old value.

---

## Offset Layout of the Header

- The header is drawn as 32-bit rows (DWs). Each row has 4 bytes: byte 0 is bits 7:0, byte 1 is bits 15:8, byte 2 is bits 23:16 and byte 3 is bits 31:24.
- Offsets increase by 4 per DW, in hex: `00h, 04h, 08h, 0Ch, 10h, 14h, 18h, 1Ch, 20h, ...`
- The first 16 DWs (64 bytes) form the header.

---

## Type 0 Header (Endpoint)

![Type 0 configuration header](<images/section2/configuration_space_type_0_header.png>)

| Offset | Fields |
|---|---|
| 00h | Device ID, Vendor ID |
| 04h | Status Register, Command Register |
| 08h | Class Code, Revision ID |
| 0Ch | BIST, Header Type, Latency Timer, Cache Line Size |
| 10h to 24h | Base Address Registers BAR0 to BAR5 |
| 28h | CardBus CIS Pointer |
| 2Ch | Subsystem Device ID, Subsystem Vendor ID |
| 30h | Expansion ROM Base Address |
| 34h | Capabilities Pointer |
| 3Ch | Max_Lat, Min_Gnt, Interrupt Pin, Interrupt Line |

## Type 1 Header (Switch / Bridge)

![Type 1 configuration header](<images/section2/configuration_space_type_1_header.png>)

It is similar to Type 0, with these differences:

- Device ID, Vendor ID, Status, Command, Class Code, Revision ID and the header type fields are the same.
- Only **two BARs** (BAR0 and BAR1). Switches do not need much address space, so it fits within 64 bits.
- Adds **Primary Bus Number, Secondary Bus Number and Subordinate Bus Number**. These are used for routing and are covered later.
- Adds **Secondary Status**.
- Adds **I/O Base/Limit, Memory Base/Limit and Prefetchable Memory Base/Limit** (with upper 32-bit registers).
- Adds **Bridge Control**.
- BIST is not used much and is mostly relevant at manufacturing.

---

## Type 0 Header Fields

### Vendor ID and Device ID (offset 00h)

![Vendor ID and device ID examples](<images/section2/configuration_space_device_specification.png>)

- **Vendor ID** identifies the company. It is **assigned by PCI-SIG**. After a company's chip is tested, PCI-SIG assigns the vendor ID.
- **Device ID** identifies the specific device and is **assigned by the vendor** (any numbering scheme).
- Examples from the slide:

| Vendor ID | Device ID | Device |
|---|---|---|
| 0x8086 | 0x2922 | Intel SATA Controller (ICH9) |
| 0x10DE | 0x1DB6 | NVIDIA GPU (GeForce RTX series) |
| 0x1002 | 0x43D5 | AMD Radeon RX 5700 XT |
| 0x1022 | 0x145F | AMD Ryzen Processor Root Complex |
| 0x1AF4 | 0x0011 | Red Hat Virtio Network Device |
| 0x1D0F | 0x005D | Amazon Elastic Network Adapter (Nitro) |
| 0x144D | 0xA808 | Samsung NVMe SSD Controller |
| 0x104C | 0x8231 | Texas Instruments PCI-to-PCI Bridge |
| 0x10EC | 0x8168 | Realtek PCIe Gigabit Ethernet Adapter |
| 0x14E4 | 0x16F3 | Broadcom NetXtreme Ethernet Controller |

A different NVIDIA device (for example another GPU series) has a different device ID but the same vendor ID.

![Type 0 header device ID](<images/section2/type_0_header_device_ID.png>)

### Status Register (offset 04h, upper 16 bits)

![Status register](<images/section2/type_0_header_status_register.png>)

Bits are described by what they report:

| Bit | Field | Meaning |
|---|---|---|
| 0 | **Immediate Readiness** | The device is ready as soon as it is out of reset, so configuration requests can be sent at any time |
| 3 | **Interrupt Status** | Current state of the interrupt |
| 4 | **Capabilities List** | A capabilities list is available |
| 8 | **Master Data Parity Error** | Set on a parity error |
| 11 | **Signaled Target Abort** | Status bit set on the error |
| 12 | **Received Target Abort** | Status bit set on the error |
| 13 | **Received Master Abort** | Status bit set on the error |
| 14 | **Signaled System Error** | Status bit set on the error |
| 15 | **Detected Parity Error** | Set when a parity error is detected |

- Greyed-out fields (66 MHz capable, fast back-to-back capable, DEVSEL timing and others) are **not applicable from Gen 5 and above**. They exist for older PCI.
- The error bits are set to 1 when the corresponding error or abort occurs.

### Command Register (offset 04h, lower 16 bits)

![Command register](<images/section2/type_0_header_command_register.png>)

| Bit | Field | Meaning |
|---|---|---|
| 0 | **I/O Space Enable** | The root complex can do **I/O transactions** to this endpoint only when this is 1 |
| 1 | **Memory Space Enable** | The root complex can do **memory transactions** to this endpoint only when this is 1 |
| 2 | **Bus Master Enable** | The endpoint can **initiate transactions** (for example towards the root complex) |
| 6 | **Parity Error Response** | Enable or disable parity error response |
| 8 | **SERR# Enable** | Enable system error reporting |
| 10 | **Interrupt Disable** | Disable interrupts |

The other bits (special cycle, memory write and invalidate, VGA palette snoop, stepping and so on) are greyed out and not used in PCIe.

### Class Code (offset 08h)

The base class code is in bits 23:16. It describes what kind of device this is, so software can decide how to treat it and allocate resources.

![Base class code](<images/section2/type_0_header_class_code.png>)

| Base class | Device type |
|---|---|
| 00h | Device built before class code definitions were finalized |
| 01h | Mass storage controller |
| 02h | Network controller |
| 03h | Display controller |
| 04h | Multimedia device |
| 05h | Memory controller |
| 06h | Bridge device |
| 07h | Simple communication controller |
| 08h | Base system peripheral |
| 09h | Input device |
| 0Ah | Docking station |
| 0Bh | Processor |
| 0Ch | Serial bus controller |
| 0Dh | Wireless controller |
| 0Eh | Intelligent I/O controller |
| 0Fh | Satellite communication controller |
| 10h | Encryption/decryption controller |
| 11h | Data acquisition and signal processing controller |
| FFh | Device does not fit any defined class |

Examples:

- **0Dh, Wireless controller:** a WLAN card.
- **01h, Mass storage controller:** SSDs and NVMe drives, such as Kingston or Samsung parts on a motherboard.
- **02h, Network controller:** a network or USB/Ethernet card.
- **03h, Display controller:** a GPU.

![Class code 0Dh (wireless) and 01h (mass storage)](<images/section2/type_0_header_base_class_code_example_1.png>)

![Class code 01h (mass storage)](<images/section2/type_0_header_base_class_code_example_2.png>)

![Class code 02h (network) and 03h (display)](<images/section2/type_0_header_base_class_code_example_3.png>)

The **Revision ID** is also provided for each device.

### Header Type (offset 0Ch)

![Header type](<images/section2/type_0_header_header_type.png>)

- Identifies whether the function is a **bridge** or **non-bridge**:
  - `0000000b` = non-bridge function (**Type 0**, endpoints)
  - `0000001b` = PCI-to-PCI bridge (**Type 1**, switches)
  - `0000010b` = CardBus bridge (rarely used)
- **Bit 23 = Multi-function device.** `1b` means the device has multiple functions, `0b` means it does not. A device with Ethernet and several USB controllers on one chip is a multi-function device.
- Software reads the header type first to know how to interpret the rest of the header.

### Base Address Registers (offsets 10h to 24h)

A Type 0 header has **six BARs (BAR0 to BAR5)**. Each BAR carries:

![Base address register fields](<images/section2/type_0_header_base_address.png>)

| Bits | Field | Values |
|---|---|---|
| 0 | **Memory Space Indicator** | 0 = memory space, 1 = I/O |
| 2:1 | **Memory Type** | 00 = 32-bit wide, 10 = 64-bit wide, 01 = reserved |
| 3 | **Prefetchable** | 1 = prefetchable, 0 = non-prefetchable (I/O: reserved/0) |

### Expansion ROM Base Address (offset 30h)

![Expansion ROM base address register](<images/section2/type_0_header_expansion_ROM_base_address_register.png>)

Used when the device needs more space. It has an **Expansion ROM Enable** bit (bit 0), **Validation Status** and **Validation Details**.

### Capabilities Pointer (offset 34h)

![Capabilities pointer](<images/section2/type_0_header_capabilities_pointer.png>)

PCI has many optional features, such as error handling, power management and interrupt handling. They cannot all fit in the one header, so they are kept in a **linked list of capabilities**.

- The **Capabilities List bit** in the status register is set to 1.
- The **capabilities pointer** (offset 34h) points to the first capability.
- Each capability contains an **ID** and a **pointer to the next capability**. The last one has next pointer **00h**.

Example from the slide:

```
34h: A4h  ->  Capability X at A4h (next = 5Ch)
              ->  Capability Y at 5Ch (next = E0h)
                  ->  Capability Z at E0h (next = 00h, end)
```

Many capabilities exist by default. Custom capabilities can be added by the user.

---

## BAR Programming: the Three Steps

1. **Understand the size requirement**
2. **Allocate system memory**
3. **Write the system memory start address** back to the BAR

### Example device: NVIDIA H100 GPU

From the product specification (software specification table):

| BAR | Size | Use |
|---|---|---|
| BAR0 | 16 MiB | MMIO registers |
| BAR1 | 128 GiB | VRAM aperture |
| BAR3 | 32 MiB | Indirect memory access |

Physical and virtual function differences are ignored here. This is far more memory than a normal laptop or desktop, so this GPU is for **servers**.

A server typically has two processors and many memory modules that can be combined into terabytes. Each GPU can access a large amount of memory through these.

![Server memory modules](<images/section2/memory_modules_photo_image.png>)

![Multiple endpoints (GPUs) in a server](<images/section2/multiple_endpoints_example.png>)

### Why BAR2 is skipped

A 32-bit BAR can address only up to **4 GB**. Anything larger needs a **64-bit BAR**, which is made by using **two consecutive BAR registers** together. BAR1 is 128 GiB, so it uses **BAR1 and BAR2**. The next BAR used is **BAR3**. That is why BAR2 does not appear in the list.

### Step 1: Understand the size requirement

The size of a BAR is a power of two. The **lowest bit position** that can be set in the address bits gives the size:

| Bit | Size |
|---|---|
| 3 | 8 bytes |
| 4 | 16 bytes |
| 5 | 32 bytes |
| ... | ... |
| 13 | 8 KB |
| 24 | **16 MB** |
| 30 | 1 GB |
| 31 | 2 GB |

![Size requirement table](<images/section2/type_0_header_understand_the size_requirement.png>)

For BAR0 of the H100, 16 MB means bit 24 is the lowest settable bit.

**How software finds it:**

1. **Write all 1s** (`0xFFFFFFFF`) to the BAR.
2. **Read it back.** The bits that cannot be changed read as 0, so the lowest bit that reads 1 shows the size. The low flag bits (3:0) are masked out.
3. Compute the size: `size = (~bar_value) + 1` after masking.

![BAR size calculation by writing all 1s](<images/section2/BAR_calculation_example.png>)

Bit 24 = 2^24 = 2^4 x 2^10 x 2^10 = 16,777,216 bytes = **16 MB**.

### Step 2: Allocate system memory

The software scans the memory map to find a **free region** large enough. In the example it finds free space starting at **0xA9000000** and allocates **16 MB** for BAR0 of the GPU.

![Memory allocation](<images/section2/memory_allocation.png>)

### Step 3: Write the start address back to the BAR

The start address is written back to the BAR, with zeros in the lower bits.

![Writing the start address back](<images/section2/write_the_system_memory_start_address_allocated.png>)

BAR0 becomes `0xA9000000`. Only the upper bits (A9 for a 16 MB BAR) matter, and the lower bits remain 0 because they are fixed by the size.

![Address map of the PCI-based system](<images/section2/address_map_of_PCI-based_system.png>)

### Address calculation

```
Start address   = 0xA9000000
Size            = 16 MB = 16 x 1024 x 1024 = 16,777,216 bytes = 0x01000000
Last address    = Start + Size - 1
                = 0xA9000000 + 0x01000000 - 1
                = 0xAA000000 - 1
                = 0xA9FFFFFF
```

![Address calculation](<images/section2/address-calculation.png>)



### Memory mapping of several devices

Different devices get different BARs, all mapped into the address space:

- **GPU:** BAR0 = MMIO registers, BAR1 = VRAM aperture, BAR2/BAR3 = indirect memory access
- **NIC:** BAR0 = Tx/Rx buffers
- **NVMe SSD:** BAR0 = control registers

![Memory mapping of GPU, NIC and NVMe SSD](<images/section2/memory_mapping.png>)

---

## Type 1 Header Fields

### Bus numbers

- **Primary Bus Number:** the bus on the upstream side of the bridge.
- **Secondary Bus Number:** the bus directly downstream of the bridge.
- **Subordinate Bus Number:** the highest bus number downstream of the bridge.

These are used for routing and are covered in the routing lectures.

### Secondary Status Register

![Secondary status register](<images/section2/type_1_header_secondary_status_register.png>)

Same idea as the status register, but it reports the status of the **secondary (downstream) side**. Bits are set to 1 on a parity error, target abort, master abort, signaled system error or detected parity error.

### Address range registers

| Register | Meaning |
|---|---|
| I/O Base / I/O Limit | Start and end of the I/O address range behind the bridge |
| Memory Base / Memory Limit | Start and end of the non-prefetchable memory range |
| Prefetchable Memory Base / Limit | Start and end of the prefetchable memory range |
| Prefetchable Base / Limit Upper 32 bits | Upper bits for addresses above 4 GB |
| I/O Base / Limit Upper 16 bits | Upper bits for I/O addresses |

The base is the start address and the limit is the end address.

### Bridge Control Register

![Bridge control register](<images/section2/type_1_header_bridge_control_register.png>)

Fields include **Parity Error Response**, **SERR# Enable**, **ISA Enable**, **VGA Enable**, **VGA 16-bit Decode** and **Secondary Bus Reset**. Setting **Secondary Bus Reset** resets the bus below the bridge.

Capabilities pointer and expansion ROM base address work the same as in Type 0.

---

## Overall Configuration Space

![Configuration space layout](<images/section2/configuration_space_PCIe_capabilities_space.png>)

| Region | Size | Offset |
|---|---|---|
| PCI header | 16 DWs (64 bytes) | 000h |
| PCI device-specific and capability register sets | 48 DWs (192 bytes) | 040h |
| **PCI-compatible region total** | **256 bytes** | 000h to 0FFh |
| PCI Express extended configuration space | 960 DWs (3840 bytes) | 100h onward |

- The PCI Express capability structure must be implemented within the first 256 bytes.
- Extended capabilities (in the extended space) include **advanced error reporting, virtual channel, device serial number and power budgeting**.

**Total:** 16 + 48 + 960 = **1024 DWs** = 1024 x 4 = **4096 bytes (4 KB)**.

The offsets run from 0 to 4095, which is **0xFFF** in hex.

**Next:** the different configuration access mechanisms, which describe how the root complex initiates a configuration read or write.

---

## Configuration Access Mechanisms

CPUs can access **memory space** and **I/O space** directly. **Configuration space cannot be addressed directly.** Logic is needed to translate a CPU command into a configuration command. There are two mechanisms:

| Mechanism | Full name | Accessed through |
|---|---|---|
| **CAM** (legacy) | Configuration Access Mechanism | **I/O addresses** (indirect) |
| **ECAM** | Enhanced Configuration Access Mechanism | **Memory addresses** (indirect) |

![Configuration access mechanisms](<images/section2/configuration_mechanisms_intro.png>)

### CAM: Configuration Access Mechanism (legacy)

The processor reads and writes I/O addresses `0xCF8` and `0xCFC`. The host bridge converts these into configuration reads and writes.

- **`0xCF8`: Configuration Address Port** (address register). Occupies I/O addresses CF8h to CFBh.
- **`0xCFC`: Configuration Data Port** (data register). Occupies I/O addresses CFCh to CFFh.

![CAM (legacy) address and data ports](<images/section2/Configuration_Acess_Mechanism(Legacy).png>)

**Writing to CF8** with the target's location:

| Bits | Field |
|---|---|
| 31 | **Enable Configuration Space Mapping** (1 = enabled) |
| 30:24 | Reserved |
| 23:16 | **Bus Number** |
| 15:11 | **Device Number** |
| 10:8 | **Function Number** |
| 7:2 | **Doubleword** (register offset in DWs) |
| 1:0 | Should always be 0 |

**Config read flow:**

1. The CPU writes bus, device, function and offset to CF8, with the enable bit set.
2. The CPU understands this as the start of a **config read**.
3. After some time, the data appears in **CFC**.
4. Data in CFC means the read from the endpoint, switch or device has completed.

**Config write flow:** write the bus, device, function and offset to CF8, then write the data to CFC. This is converted into a config write, sent to the root complex, and then on to the target device.

This is called **indirect addressing**. The CPU does not reach the device directly. It writes to a register, and the hardware translates that into a configuration read or write.

**Advantage:** uses very little address space.

**Disadvantage:** it is a **two-step process** (write CF8, then read or write CFC), and it **allows multiple threads to interfere with each other**.

To find the offset of a register, check the specification. The slide lists, for example:

| Offset | Register |
|---|---|
| 00h | Vendor ID |
| 02h | Device ID |
| 04h | Command |
| 06h | Status |
| 08h | Revision ID |
| 09h | Class Code |
| 0Ch | Cache Line Size |
| 0Dh | Latency Timer |
| 0Eh | Header Type |
| 0Fh | BIST |
| 34h | Capabilities Pointer |
| 3Ch | Interrupt Line |
| 3Dh | Interrupt Pin |

![Type 0/1 common configuration space registers and the CF8 address register](<images/section2/CAM_Legacy_config_space.png>)

### The CAM bottleneck

Consider two CPUs in the system. Each has its own CF8 and CFC.

- A CPU writes CF8 to start a config read. CFC has no data yet, so the CPU **polls** until the data arrives.
- If another thread or CPU writes to CF8 in the meantime, the address changes and the two accesses **conflict**.

![CAM with two CPUs and the shared CF8/CFC registers](<images/section2/CAM_Legacy_topology.png>)

PCIe added the **Enhanced Configuration Access Mechanism (ECAM)** to avoid this.

### ECAM: Enhanced Configuration Access Mechanism

Configuration space is **mapped into system memory**. Each function (each switch, each endpoint) gets its own region of memory. When the CPU reads or writes that memory address:

- A **memory write** is converted to a **config write**.
- A **memory read** is converted to a **config read**.

So the CPU accesses a memory address, and that is indirectly converted into a configuration request. The **root complex (host bridge)** does this conversion. Each function is identified by its bus, device and function number, and every function gets its own address, so accesses to different functions do not collide.

![Enhanced Configuration Access Mechanism](<images/section2/Enhanced_Configuration_Access_Mechanism.png>)

From the slide:

- A **memory-mapped PCI configuration space base address** (**PCIEXBAR**) points to a **256 MB memory block** in the memory map.
- Each function gets a **4 KB** region (its full configuration space). The first 4 KB belongs to bus 0, device 0, function 0 (`0:0:0`).
- The slide annotates the address bits as **bus (255), device (31), function (7)**.

256 buses x 32 devices x 8 functions x 4 KB = **256 MB**.

---

## PCIe Connector Pinout (x1)

This is a one-lane (x1) connector. The slide shows the **A side** and the **B side**.

![PCIe x1 connector pinout, A side and B side](<images/section2/PCIe_x1_pinout.png>)

**A side**

| Signal | Meaning |
|---|---|
| GND | Ground |
| PRSNT#2 | Hot-plug detect |
| HSOp(0) / HSOn(0) | **Lane 0 transmit** (Txp, Txn) |
| RSVD | Reserved |
| WAKE# | Link reactivation |
| 3.3Vaux | 3.3 V auxiliary power |
| JTAG1 | TRST# |
| +3.3V | 3.3 V power |
| SMDAT / SMCLK | SMBus data and clock |
| +12V | 12 V power (several pins) |

**B side**

| Signal | Meaning |
|---|---|
| PRSNT#1 | Hot-plug present detect |
| +12V | 12 V power |
| JTAG2 to JTAG5 | TCK, TDI, TDO, TMS |
| +3.3V | 3.3 V power |
| PERST# | PCI Express reset signal |
| REFCLK+ / REFCLK- | Reference clock P and N |
| HSIp(0) / HSIn(0) | **Lane 0 receive** (Rxp, Rxn) |
| GND | Ground |

Takeaways:

- The **A side** carries the lane 0 **TX** pair, and the **B side** carries the lane 0 **RX** pair.
- Everything else is ground, power at 3.3 V, 3.3 V aux or 12 V, or sideband signals (reset, reference clock, JTAG, SMBus, wake).
- A one-lane connector uses **18 pins on the A side and 18 on the B side**.

---

## Topology and Bus Numbers

The topology contains a **root complex** (also called the **host / PCI bridge**). Inside it are **virtual bridges** that connect to **switches**, and the switches connect to **endpoints**.

![Topology with primary, secondary and subordinate bus numbers](<images/section2/typical_topology.png>)

Every bridge (root complex port or switch port) has three bus number registers in its Type 1 header:

| Register | Meaning |
|---|---|
| **Primary Bus** | The bus on the **upstream** side |
| **Secondary Bus** | The bus on the **downstream** side |
| **Subordinate Bus** | The **highest-numbered bus** below this bridge |

Examples from the slide:

| Bridge | Primary | Secondary | Subordinate |
|---|---|---|---|
| Root complex, host/PCI bridge | n/a (Bus 0 is behind it) | 0 | 9 |
| Root port, Device 0 | 0 | 1 | 4 |
| Root port, Device 1 | 0 | 5 | 9 |
| Switch upstream port (Bus 1, Device 0) | 1 | 2 | 4 |
| Switch downstream port to Bus 3 | 2 | 3 | 3 |
| Switch downstream port to Bus 4 | 2 | 4 | 4 |
| Switch upstream port (Bus 5, Device 0) | 5 | 6 | 9 |
| Switch downstream ports | 6 | 7, 8, 9 | 7, 8, 9 |

**On power-up**, the configuration software has not yet scanned the fabric. These numbers are not known, so the open question is how to obtain the bus numbers, and how to program the primary, secondary and subordinate registers.

---

## What is Enumeration?

**Enumeration** is the process of **scanning the PCIe fabric to discover its topology** and assign numbering.

It determines:

- Which functions are connected to the root complex, and how many.
- What each one is, so software knows how to treat it.
- How much memory each one needs, so software can allocate it.

Software knows in advance that there is a **host / PCI bridge**, and that **bus 0 is on the secondary side of that bridge**. The rest of the topology is still undiscovered and unnumbered.

![What is enumeration](<images/section2/what_is_enumeration.png>)

**Next:** the enumeration process step by step, including how bus numbers are assigned.

---

## Enumeration

**Enumeration** is the process of scanning the PCIe fabric to discover its topology. Before it runs, software does not know what is connected to the host bridge, how it is connected, or whether a device is single-function or multi-function.

- The **root complex always starts with bus 0**.
- The **CPU initiates** enumeration at power-on.
- It assigns each function an ID (**bus number, device number, function number**), and assigns **memory base and address ranges** to the peripherals.
- It reads each device's features (for example a network interface controller, GPU or display controller) and loads the matching **driver**.

Enumeration reads the **header type** to tell bridges from endpoints:

- **Type 1 header**: bridges (switch ports, root ports).
- **Type 0 header**: endpoints.

![Enumeration process overview](<images/section2/enumeration_process.png>)

Three situations have to be handled:

1. **Discovering a function**
2. **Device not present**
3. **Device not ready**

---

### 1. Discovering a Function

The CPU does a configuration read to a target. A config read is started by writing the target's location to **CF8** (the configuration address register), which is converted to a config read and sent downstream. The result appears in **CFC**.

![Discovering a function](<images/section2/discovering_a_function.png>)

![CF8 register layout](<images/section2/Configuration_Acess_Mechanism(Legacy).png>)

**Address limits** (from the CF8 field widths):

| Field | Bits | Count |
|---|---|---|
| Bus number | 8 | 2^8 = 256 buses (bus 0 is the root complex) |
| Device number | 5 | 2^5 = 32 devices per bus |
| Function number | 3 | 2^3 = **8 functions** per device |

> The lecture says "each device can support up to three functions". That is a slip. Three bits give **eight** functions.

**To discover a function:**

1. Start at **bus 0, device 0, function 0** (the root complex).
2. Read the **Vendor ID and Device ID** (offset 00h).
3. A **non-zero (valid) value** means a function is present on the downstream side of that port.

---

### 2. Device Not Present

If the CPU sends a config read to a port with no device connected:

- The bridge sends back a **completion with Unsupported Request (UR)**.
- The root complex returns **all 1s** to the CPU (for Vendor ID this reads as `FFFFh`).
- All 1s means no device is connected at that location.

![Device not present](<images/section2/device_not_present.png>)

---

### 3. Device Not Ready

The endpoint is connected but cannot respond yet. Possible reasons: buffers are not available, it is busy with something else, or the link has an issue.

- The device returns a **completion with Configuration Request Retry Status (CRS)**.
- The root complex **retries the config read**.
- This repeats until a **successful completion** arrives.

![Device not ready](<images/section2/device_not_ready.png>)

**Timing:**

| Generation | When software may start config requests |
|---|---|
| Gen 1 / Gen 2 | **100 ms** after the LTSSM reaches the Detect state |
| Gen 3 and above | **100 ms** after link training completes |

> LTSSM : Link Training and Status State Machine: It is the PCIe hardware state machine that brings a link up, trains it, and manages link operation and recovery.

- The first **20 ms** after reset is shown on the slide as the time to reach Detect.
- A device must complete initialization and process config requests within **1.0 second** of reset.
- Retries with CRS are expected to finish within **1 second**. Beyond that, behavior is implementation specific, and the driver or software decides whether to keep retrying or give up.

![Configuration retry status timeline](<images/section2/configuration_retry_status.png>)

---

## Config Read and Write Transaction Example

Config requests are **non-posted**, so a completion is expected.

| Class | Examples |
|---|---|
| **Posted** | Memory write, messages (no completion expected) |
| **Non-posted** | Config read/write, I/O write, AtomicOp, read request (completion expected) |

![Config read and write transaction trace](<images/section2/transaction_examples_for_config_read_and_config_write.png>)

**Trace walkthrough** (type 0, so the target is an endpoint):

| Step | Packet | Direction | Details |
|---|---|---|---|
| 1 | **CfgRd_0** | Down | Read 1 DW at register number 15, with a sequence number |
| 2 | **Ack** | Up | DLLP acknowledging the request |
| 3 | **CplD** | Up | Completion with data, 1 DW, `00000008`, **Successful Completion (SC)** |
| 4 | **Ack** | Down | The root complex acks the completion |
| 5 | **CfgRd_0** | Down | Another read of 1 DW at register 01 |
| 6 | **CplD** | Up | Completion with data `00000000`, SC |
| 7 | **CfgWr_0** | Down | Config write with data `79000003` |
| 8 | **Cpl** | Up | Completion without data (SC) |

Each TLP is followed by a data link layer **Ack** from the receiver. The length, register number, tag and sequence number fields can all be checked in the tracker.

---

## The Enumeration Process

### Rules for bridges

- A switch or bridge **consumes only Type 1 config reads and writes**.
- To reach an endpoint, the CPU still sends a **Type 1** request. The **switch converts Type 1 to Type 0** when it forwards the request out of its downstream port.
- The CPU sends the request indirectly: it writes **CF8** (bus, device, function, register) and reads or writes **CFC**. A write to CF8 followed by a read of CFC becomes a config read, and a write to CFC becomes a config write.

### Bus number registers

Each bridge has three bus number registers:

| Register | Meaning |
|---|---|
| **Primary** | The bus on the **upstream** side |
| **Secondary** | The bus on the **downstream** side |
| **Subordinate** | The **highest bus number** reachable below this bridge |

The root complex host bridge has no primary bus (it faces the CPU), so only secondary (bus 0) and subordinate are used.

### Algorithm

Enumeration is **depth first**: finish one whole branch before moving to the next.

> Fix: Device connected to Bus1 should have B:1, 
Root complex Sub should have been 13, afer evaluating the max number of bus.
![Enumeration process: bus numbers and depth-first order](<images/section2/enumeration_process_example.png>)

![Enumeration sequence between root complex, switch and endpoint](<images/section2/enum_process_long_graph.png>)

At each bridge:

1. The CPU issues a config read to **bus / device / function 0**, reading **Vendor ID** (valid means not `FFFFh`).
2. It reads the **Header Type** to learn if this is a bridge or endpoint, and whether it is multi-function.
3. For a **bridge**: write **Primary** = the upstream bus, **Secondary** = the next free bus number, and **Subordinate = 255** (temporary maximum), then go downstream.
4. For an **endpoint**: record its bus/device/function, read its BARs and assign them.
5. When a branch is finished, **go back** and write the real **Subordinate** value (the highest bus found below), then update the upstream bridges.
6. Continue with the next device on the bus.

The bus, device and function numbers of every function are kept by the software (the driver) in a **data structure**.

The root complex bridges (D1 to D5) have **hard-coded device numbers**, which the CPU knows by default.

![Enumeration process step by step (sequence diagram)](<images/section2/enum_process_long_graph.png>)

### Worked example

The CPU first reads bus 0, device 0, function 0 (the host bridge), which is already known. The temporary Subordinate for the root is 255.

| Step | Target | What is found | Primary | Secondary | Subordinate (final) |
|---|---|---|---|---|---|
| 1 | Bus 0, Dev 1 (D1) | Endpoint behind the root port | 0 | 1 | 1 |
| 2 | Bus 0, Dev 2 (D2) | Switch upstream port | 0 | 2 | 5 |
| 3 | Bus 2 | Switch internal bridge: first downstream port | 2 | 3 | 5 |
| 4 | Bus 3, port A | Downstream port to a **multi-function endpoint** | 3 | 4 | 4 |
| 5 | Bus 3, port B | Downstream port to an endpoint | 3 | 5 | 5 |
| 6 | Bus 0, Dev 3 (D3) | Root port with nothing connected | 0 | 6 | 6 |
| 7 | Bus 0, Dev 4 (D4) | Root port | 0 | 7 | 7 |
| 8 | Bus 0, Dev 5 (D5) | Switch upstream port | 0 | 8 | 13 |
| 9 | Bus 8 | Switch upstream port | 8 | 9 | 13 |
| 10 | Bus 9, port A | Endpoint | 9 | 10 | 10 |
| 11 | Bus 9, port B | Endpoint | 9 | 11 | 11 |
| 12 | Bus 9, port C | **PCIe-to-PCI bridge** | 9 | 12 | 13 |
| 13 | Bus 12 | Bridge to a PCI bus | 12 | 13 | 13 |

- Bus 13 holds **three devices**: `B:13 D:0 F:0`, `B:13 D:1 F:0`, `B:13 D:2 F:0`.
- The multi-function endpoint on bus 4 appears as `B:4 D:0 F:0` and `B:4 D:0 F:1`. Header type bit 23 (multi-function) tells software to also check the other function numbers.
- Final result: the root's **Subordinate = 13**, the highest bus found anywhere in the hierarchy.

![PCIe enumeration, full topology (Visio)](<images/section2/PCIe_enumberation_visio.png>)

The slide for D2 and D3 shows the same pattern: D2's subordinate stays at 255 until its whole subtree is done, then is lowered to 5.


---

## How a Request is Routed by Bus Number

When a bridge receives a Type 1 request for bus *N*, it checks the bus number registers:

```
Secondary Bus Number  <=  Target Bus Number  <=  Subordinate Bus Number
```

If both hold, the request goes **downstream through this bridge**. If the target bus equals the secondary bus, the Type 1 request is converted to **Type 0** and delivered to the device on that bus.

**Example: target bus 4, device 0, function 1**

| Bridge | Secondary | Subordinate | Check | Result |
|---|---|---|---|---|
| D1 | 1 | 1 | 1 <= 4 yes, 4 <= 1 no | Not this branch |
| D2 | 2 | 5 | 2 <= 4 yes, 4 <= 5 yes | Go in |
| Switch upstream (bus 2) | 3 | 5 | 3 <= 4 yes, 4 <= 5 yes | Go in |
| Port A | 4 | 4 | 4 <= 4 yes, 4 <= 4 yes | Match. Type 1 becomes Type 0 and is delivered |

Port B (secondary 5, subordinate 5) fails because 5 <= 4 is false.

![Enumeration encoding and decoding rule: SCBN <= bus number <= SBBN](<images/section2/enumeration_encoding.png>)

---

## Summary of the Flow

1. The CPU writes **CF8** with bus 0, device 0, function 0.
2. It reads **Vendor ID**, then **Header Type**.
3. It writes **Primary / Secondary / Subordinate** in the Type 1 header of each bridge.
4. It reads the endpoint's Vendor ID and Header Type, and assigns its **BARs**.
5. It continues **depth first**, and writes the final Subordinate numbers on the way back up.

**Next:** how base addresses (BARs) and the memory base/limit registers are programmed during enumeration, so that the CPU can address each device.


---

## Address Space and Transaction Routing

This lecture continues the enumeration process. During enumeration each function reports how much address space it needs through its BARs, and software then allocates that space from the system address map.

### Memory and I/O Address Map

Example topology: CPU, root complex, one switch, and two endpoints.

- A **legacy endpoint** (PCI). Only a legacy endpoint can use **I/O space**. It requests non-prefetchable memory (MMIO NP) and I/O.
- A **PCIe endpoint**. It requests prefetchable memory (MMIO P) and non-prefetchable memory (MMIO NP).

The system address map is split into regions: DFU bootloader, application data, I/O region, free non-prefetchable region (below 2^32), memory regions, free prefetchable region (above 4 GB), and a soft-device region at the top (2^64). Each function's BARs are carved out of the free regions.

![Memory and I/O space address maps](images/address_space_and_txn_routing/memory_and_IO_space_address_maps.png)

### Prefetchable vs Non-Prefetchable (recap)

- **Prefetchable:** safe to read ahead. A location can be read, the contents discarded, and the same content read again without problems.
- **Non-prefetchable:** reads have side effects. Once read, the data may be lost and cannot be read again.
- PCI transactions do not define a transfer size. A bridge has to guess the size on reads, so it benefits from knowing whether a range is prefetchable.
- Type 1 headers have **separate base/limit registers** for prefetchable and non-prefetchable memory. Switches mostly use the prefetchable range.

![Prefetchable and non-prefetchable memory in the Type 1 header](images/address_space_and_txn_routing/prefetchable_non_prefetchable_memory.png)

---

## BAR Programming Examples

All BARs follow the same three steps from earlier: **write all 1s, read back to get the size, write the allocated start address**. The size comes from the lowest bit that reads back as 1. The low four bits of a memory BAR are flags:

| Bit | Meaning |
|---|---|
| 0 | 0 = memory request, 1 = I/O request |
| 2:1 | 00 = 32-bit decoding, 10 = 64-bit decoding |
| 3 | 0 = non-prefetchable, 1 = prefetchable |

### Example 1: 32-bit non-prefetchable memory BAR

- Flags are `0000`, so this is 32-bit, non-prefetchable memory.
- After writing all 1s, the lowest bit that stays 1 is **bit 24**. Size = 2^24 = 2^4 x 2^10 x 2^10 = 16,777,216 bytes = **16 MB**.
- Software finds a free 16 MB region at `A900_0000h` and writes it back. The BAR reads `A900_0000h`.

![32-bit non-prefetchable memory BAR setup](images/address_space_and_txn_routing/32_bit_NP_memory_BAR_setup.png)

### Example 2: 64-bit prefetchable memory BAR

A 32-bit BAR addresses only up to 4 GB. For larger regions a **64-bit BAR** uses **two consecutive BARs** (BAR0 holds the lower 32 bits, BAR1 the upper 32 bits).

- BAR0 flags are `1100`: bit 3 = 1 (prefetchable), bits 2:1 = 10 (64-bit), bit 0 = 0 (memory).
- After writing all 1s to both registers, the lowest bit that stays 1 is **bit 34** (bit 2 of the upper register). Size = 2^34 = 2^4 x 2^10 x 2^10 x 2^10 = 17,179,869,184 bytes = **16 GB**.
- The start address must be aligned to 16 GB. Software writes the low dword to BAR0 and the upper dword to BAR1.

![64-bit prefetchable memory BAR setup](images/address_space_and_txn_routing/34_bit_P_memory_BAR_setup.png)

### Why 64-bit BARs

- A 32-bit address reaches at most 4 GB.
- Laptops and PCs usually have 8 to 16 GB of RAM. Servers often have 64 GB or more.
- A GPU such as the H100 asks for **128 GB** for one BAR, which needs 64-bit addressing.
- The maximum 64-bit address space is **8 exabytes** (as stated in the lecture).
- A 32-bit BAR covers up to 4 GB. A 64-bit BAR needs two BAR registers.

### Example 3: I/O BAR

Only legacy endpoints use I/O BARs.

- Bit 0 = 1 means an **I/O request**. The other low bits are reserved.
- After writing all 1s, the lowest bit that stays 1 is **bit 16**. Size = 2^16 = 2^6 x 2^10 = 65,536 bytes = **64 KB**.
- Software finds free I/O space and writes the start address back, as in the memory case.

![I/O BAR setup](images/address_space_and_txn_routing/IO_BAR_setup.png)

### Resizable BARs

A problem appears when system DRAM and function memory together need more addressable space than the platform can give. The result can be less space for system memory, or function memory that is not allocated, or is allocated at a sub-optimal size.

**Solution:** PCI-SIG added **resizable BARs**. New registers (in an extended capability structure) report several memory sizes that would work. Software reads that capability, chooses a size that fits, and continues. Only devices requesting large memory (such as GPUs) are likely to use it.

![Resizable BARs motivation](images/address_space_and_txn_routing/resizable_BAR_motivation.png)

### The H100 example

![H100 BAR specification](images/address_space_and_txn_routing/configuration_space_device_specification_GPU_BAR_example.png)

Using the endpoint as the H100 GPU:

| BAR | Size | Slide address | Notes |
|---|---|---|---|
| BAR0 | 16 MB | `A900_0000h` to `A90F_FFFFh` | Non-prefetchable MMIO, 32-bit |
| BAR1 | 128 GB | lower 32 bits `0000_0000h` | Non-prefetchable MMIO, 64-bit (uses BAR1 and BAR2) |
| BAR2 | | upper 32 bits `2400_0000h` | Upper half of the BAR1 address |
| BAR3 | 32 MB | `C900_0000h` to `C91F_FFFFh` | Prefetchable MMIO, 32-bit |

BAR2 does not appear as a separate BAR because it holds the upper dword of BAR1. BAR3 value is `C900_0000h`, so it starts with C9 followed by zeros.

> The slide writes the BAR1/BAR2 range as `2400_0000_0000_0000h` to `2400_1FFF_FFFF_FFFFh`. That span is far larger than 128 GB (128 GB is `20_0000_0000h`). I kept the lower/upper register values and did not copy that range. The lecture's own wording also calls BAR3 "prefetchable" and the slide labels BAR1 as non-prefetchable, so check against the slide if you need exact flags.

![Example topology for base/limit setup](images/address_space_and_txn_routing/example_topology_for_Base_limit_setup.png)

---

## Base and Limit Registers in the Type 1 Header

A bridge (switch or root port) has **base/limit registers** for I/O, non-prefetchable memory, and prefetchable memory. Software programs them so the bridge knows which addresses lie below it. The ranges have fixed granularity, set by the spec (PCI Express Bridge Spec 5.1.2.8):

- The bridge assumes the **lower 20 bits of the memory base address are 0**.
- The bridge assumes the **lower 20 bits of the memory limit address are `F_FFFFh`**.
- So the range is aligned to a **1 MB boundary**, and the top of the range is one byte below a 1 MB boundary.

### I/O base and limit

- The register holds only address bits 15:12 (bits 7:4 of the register). The **lower 12 bits** are assumed to be 0 for the base and FFFh for the limit.
- Low nibble of the register: 0h = 16-bit I/O addressing, 1h = 32-bit (read only).
- Example: base `4000h`, limit `4FFFh`. **I/O range = 4000h to 4FFFh.**

![I/O base and limit setup](images/address_space_and_txn_routing/example_IO_base_limit_setup_type_1.png)

> The lecture says "the first 12 bits should be zero". It means the lower 12 address bits.

### Non-prefetchable memory base and limit

- The 16-bit register holds address bits 31:20 (register bits 15:4). Register bits 3:0 are read only and must be 0.
- Example: register value `F90`. Base `F900_0000h`, limit `F90F_FFFFh`. **Non-prefetchable range = F900_0000h to F90F_FFFFh** (1 MB).
- Only the 32-bit address space is available for non-prefetchable memory.

![Non-prefetchable memory base and limit](images/address_space_and_txn_routing/example_non_prefetch_mem_base_limit_setup_type_1.png)

### Prefetchable memory base and limit

- The 16-bit register holds address bits 31:20 and its low nibble says **0h = 32-bit, 1h = 64-bit**. When it is 1h, the **Upper 32 Bits** registers (offsets 28h and 2Ch) carry address bits 63:32.
- Example: register `F001` and upper 32 bits `0000_000Fh`.
  - Base = `0000_000F_F000_0000h` (lower 20 bits assumed 0)
  - Limit = `0000_000F_F00F_FFFFh` (lower 20 bits assumed F_FFFFh)

![Prefetchable memory base setup](images/address_space_and_txn_routing/example_prefetch_mem_base_setup_type_1.png)

![Prefetchable memory limit setup](images/address_space_and_txn_routing/example_prefetch_mem_limit_setup_type_1.png)

![Prefetchable memory range in the address map](images/address_space_and_txn_routing/example_prefetch_mem_base_limit_setup_memory_range.png)

> The slide labels this range 14.67 MB. Base to limit as written is 1 MB (`F000_0000h` to `F00F_FFFFh`). The lecture also describes it as "slightly above 4 GB". The addresses themselves are above 4 GB, but I would trust the register values over the size label.

---

## Allocating Memory Across the Topology

Every endpoint and switch needs some address space. Software reads each BAR size, finds free space in the system map, and programs the BAR. The ranges must **nest**:

- The **root complex downstream port** covers the full range available to the topology below it.
- The **switch upstream port** claims the subset needed by everything below the switch.
- Each **switch downstream port** claims a subset of the upstream port's range, and the downstream ports **must not overlap** each other.
- Each **endpoint** BAR must fall inside the range of the port it connects to.
- A range that is not used is set so that base > limit.

![Example register setup, address map](images/address_space_and_txn_routing/example_register_setup.png)

![Example register setup, switch upstream port ranges](images/address_space_and_txn_routing/example_register_setup_extended_image.png)

### Example register values

| Port or device | BARs | I/O range | Non-prefetchable range | Prefetchable range |
|---|---|---|---|---|
| Root complex downstream port | not used | `4000h` to `5FFFh` | `F900_0000h` to `F90F_FFFFh` | `2_3E00_0000h` to `2_440F_FFFFh` |
| Switch upstream port (A) | BAR0-1: prefetchable, 1 KB, `2_3E00_0000h` to `2_3E00_03FFh` | `4000h` to `5FFFh` | `F900_0000h` to `F90F_FFFFh` | `2_3E00_0000h` to `2_440F_FFFFh` |
| Switch downstream port (B) | not used | `4000h` to `4FFFh` | `F900_0000h` to `F90F_FFFFh` | `2_4000_0000h` to `2_43FF_FFFFh` |
| Switch downstream port (C) | not used | `4000h` to `5FFFh` on this slide (`5000h` to `5FFFh` on the memory-map slide) | not used (base > limit) | `2_4400_0000h` to `2_440F_FFFFh` |
| Endpoint 1 | BAR0: non-prefetchable 4 KB `F900_0000h` to `F900_0FFFh`; BAR1-2: prefetchable 64 MB `2_4000_0000h` to `2_43FF_FFFFh`; BAR3: I/O 256 bytes `4000h` to `40FFh`; BAR4-5 unused | | | |
| Endpoint 2 | BAR0-1: prefetchable 4 KB `2_4400_0000h`; BAR2-4 unused; BAR5: I/O 4 bytes `5000h` to `5003h` | | | |

Notes:

- Only the **switch upstream port** has a BAR. Downstream ports need none.
- The slide shows Endpoint 2's 4 KB BAR ending at `2_4400_1FFFh`. A 4 KB region starting at `2_4400_0000h` ends at `2_4400_0FFFh`.

![Example register setup with BAR and range annotations](images/address_space_and_txn_routing/example_register_setup_with_addr.png)

### How the ranges nest in the memory map

- The switch upstream port takes a slice at the top and a slice at the bottom of the root complex range, plus part of the non-prefetchable and I/O ranges.
- Each downstream port range sits inside the upstream port range, and the two downstream ports do not conflict.
- Endpoint 1 uses addresses within Port B's range. Endpoint 2 uses addresses within Port C's range.
- An endpoint cannot use addresses outside the range of the port it hangs from.

![Memory map ranges across root complex, switch ports, and endpoints](images/address_space_and_txn_routing/example_IO_base_limit_setup_mem_region.png)

Once all BARs and base/limit registers are programmed, **enumeration is complete**. The next question is how a packet finds its way to the right endpoint.

---

## Transaction Routing

### Switch routing

A switch has **ingress** and **egress** ports. A link carries three traffic types:

- Physical layer **ordered sets**
- **DLLPs** (data link layer packets)
- **TLPs** (transaction layer packets)

![Switch routing, ingress and egress ports](images/address_space_and_txn_routing/switch_routing.png)

**Only TLPs are routed.** DLLPs and ordered sets are used to manage the local link, so they are **never forwarded to another link**. A switch passes a TLP from an ingress port to the right egress port according to its address or ID.

![Link traffic routed through the fabric](images/address_space_and_txn_routing/link_traffic_routed_through_fabric.png)

### Non-posted (split) transactions

A non-posted request, such as a memory read, goes from the requester to the completer as a request TLP. The completer sends back a **completion TLP with data** along the reverse path. The switch only forwards both packets.

![Non-posted (split) transaction routing](images/address_space_and_txn_routing/NP_split_transaction_routing.png)

A TLP on the link is framed as: **STP** (start of TLP), **SEQ** (2-byte sequence number), **HDR** (3DW or 4DW header), **LCRC** (4 bytes), **END**. The receiver recognizes the STP symbol as the start of a TLP.

### Four transaction types

1. Memory
2. I/O
3. Configuration
4. Message

**Switches are not permitted to split a large packet into smaller ones.** A root complex that supports peer-to-peer traffic may split packets according to the packet format rules.

![Four transaction types](images/address_space_and_txn_routing/four_transaction_types.png)

### Three routing methods

Every TLP is routed by one of: **address routing**, **ID routing**, or **implicit routing**.

| Packet type | Routing method |
|---|---|
| MRd, MRdLk, MWr | Address |
| IORd, IOWr | Address |
| CfgRd0, CfgWr0, CfgRd1, CfgWr1 | ID |
| Cpl, CplD, CplLk | ID |
| Msg, MsgD | Implicit, address or ID |
| FetchAdd, Swap, CAS (AtomicOps) | Address |

![Three methods of packet routing](images/address_space_and_txn_routing/three_methods_of_packet_routing.png)

---

## Method 1: ID Routing

Used by configuration requests and completions. The target is identified by **bus, device, function (BDF)**. The TLP header carries the bus number, device number and function number (plus the register number for configuration requests).

**Config Type 0 request, 3DW header:** DW2 holds Bus Number, Device, Function, Ext Reg No. and Register No.

![ID routing, 3DW configuration request](images/address_space_and_txn_routing/routing_method1_ID_routing_3DW.png)

**4DW header:** the same fields in DW2, with DW3 holding the extra bytes (12 to 15).

![ID routing, 4DW configuration request](images/address_space_and_txn_routing/routing_method1_ID_routing_4DW.png)

### Switch check

For each incoming ID-routed TLP the switch asks two questions, using the Type 1 header bus number registers:

1. **Is the packet for me?** Does the target bus/device/function match this port?
2. **Is the packet for someone beneath me?** Check the bus number range.

The condition (bus number of the target):

```
Secondary Bus Number  <=  Target Bus Number  <=  Subordinate Bus Number
```

If it holds, the switch forwards the packet out of that downstream port.

![ID routing, switch check with Type 1 header](images/address_space_and_txn_routing/routing_method_1_ID_routing_switch_check.png)

> The lecture states this condition backwards ("secondary greater than, subordinate less than"). The slide shows `SBBN >= Bus Number && SCBN <= Bus Number`, which is the same as the range check above.

### Example

The topology uses buses 0 to 9 (same as the bus number table earlier in this section). The host bridge has Bus 0, Sub 9. Device 0 has Pri 0, Sec 1, Sub 4. Device 1 has Pri 0, Sec 5, Sub 9. A request for bus 3 or bus 4 goes through Device 0, then the switch. A request for bus 7 or bus 9 goes through Device 1, then the switch on bus 6.

![ID routing example](images/address_space_and_txn_routing/routing_method1_ID_routing_example.png)

---

## Method 2: Address Routing

Used by **memory, I/O, and AtomicOp** requests (and some messages). The TLP carries an address.

- **32-bit address:** 3DW header, address in DW2 `[31:2]`. Reaches up to **4 GB**.
- **64-bit address:** 4DW header. Reaches up to **8 exabytes** (as stated in the lecture).

![Address routing, memory request header](images/address_space_and_txn_routing/routing_method2_address_routing.png)

### Switch check

For each address-routed TLP the switch checks:

1. **Is the packet for me?** Does the address match one of the switch's own BARs?
2. **Is it an I/O packet for someone beneath me?** Is the address within **I/O base/limit**?
3. **Is it a memory packet for someone beneath me?** Is the address within **non-prefetchable base/limit** or **prefetchable base/limit**?

![Address routing, switch check with Type 1 header](images/address_space_and_txn_routing/routing_method2_address_routing_switch_check.png)

### Endpoint check

At an endpoint, the TLP address must **match a BAR within the function** (Type 0 header, BAR0 to BAR5). If it matches, the endpoint accepts the packet.

![Address routing, target endpoint check](images/address_space_and_txn_routing/routing_method2_address_routing_target_endpoint.png)

---

## Method 3: Implicit Routing

Used by **messages**. The message TLP type field is `10rrr`b. The three `rrr` bits give the routing:

| rrr | Routing |
|---|---|
| 000b | Implicit: route to **root complex** |
| 001b | Route by **address** (uses the address fields) |
| 010b | Route by **ID** (uses the requester ID field) |
| 011b | Implicit: **broadcast from root complex** |
| 100b | Implicit: **local, terminate at receiver** |
| 101b | Implicit: **gather and route to root complex** |
| other | Reserved |

![Implicit routing, message type and routing bits](images/address_space_and_txn_routing/routing_method3_implicit_routing.png)

In implicit routing a device decides from the routing code whether it is the intended recipient. Examples: the root complex accepts a message with routing code 000b, and endpoints accept a broadcast with code 011b. No address or ID lookup is needed.

![Implicit routing in the topology](images/address_space_and_txn_routing/routing_method3_implicit_routing_topology.png)

---

**Next:** the transaction layer in more detail.
