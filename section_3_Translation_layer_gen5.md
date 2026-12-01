# Section 3: Transaction Layer (Gen 5)

## Lecture 13: Transaction Layer Overview

### Where the transaction layer sits

The transaction layer sits directly below the **software layer**. The software layer hands it the information for a request: the **address, transaction type and data** (header and payload).

The slide shows the layers of a PCIe Gen 5 device in **Non-Flit Mode (NFM)**. The Gen 5 link uses 8b/10b or 128b/130b encoding.

![PCIe Gen 5 device layer details, Non-Flit Mode](images/section3_txn_layer_gen5/lecture13/PCIe_device_layer_details_gen5_non_flir_mode.png)

| Layer | Transmit side | Receive side |
|---|---|---|
| **Software** | Sends memory, I/O, configuration, message requests or completions | Receives them |
| **Transaction** | Builds the TLP core: optional **prefix(es)**, **header**, **data payload**, optional **ECRC**. Maps TC to VC, queues in transmit buffers (VCs), does VC arbitration. Flow control, virtual channel management and ordering are handled here | Receive buffers (VCs), VC arbitration, strips the TLP core back to header and data |
| **Data link** | Adds **sequence number** and **LCRC** to the TLP. Keeps a **retry buffer**. Also generates DLLPs (type + CRC). A mux merges TLPs and DLLPs | Does the **TLP error check** (sequence number and LCRC), de-muxes TLPs from DLLPs |
| **Physical** | Frames the packet with **start** and **end**. Mixes in ordered sets. Scrambling, encoding, parallel-to-serial, differential transmit (NRZ). Link training runs here | Reverse path |

### TLP assembly and disassembly

![TLP assembly and disassembly between device A and device B](images/section3_txn_layer_gen5/lecture13/TLP_assembly_and_disassembly.png)

**Transmit (device A):**

1. The **software layer** sends the header (HDR) and data.
2. The **transaction layer** adds the **digest**, which is the **end-to-end CRC (ECRC)**. It also adds any prefix.
3. The **data link layer** adds the **sequence number** and **LCRC**.
4. The **physical layer** adds the **STP** (start) and **END** framing symbols.

**Receive (device B), in reverse:**

1. The physical layer removes **STP** and **END**.
2. The data link layer checks the sequence number and LCRC. If both are correct, it removes them and the packet is acknowledged.
3. The transaction layer removes the **digest** (ECRC).
4. The header and data go up to the software layer.

| Added by | Field |
|---|---|
| Transaction layer | Prefix (optional), digest / ECRC (optional) |
| Data link layer | Sequence number, LCRC |
| Physical layer | STP, END |

### Transaction types

The transaction layer handles four kinds of transaction:

- **Memory** transactions
- **I/O** transactions
- **Configuration** transactions
- **Atomic operation** transactions

Plus **messages**.

### Posted and non-posted transactions

- **Posted:** a single TLP is sent to the completer and **no response is expected**.
- **Non-posted:** the transaction is split. A **request TLP** is answered later by one or more **completion TLPs**.

| Transaction type | Posted or non-posted |
|---|---|
| Memory Read | Non-posted |
| Memory Write | **Posted** |
| Memory Read Lock | Non-posted |
| I/O Read | Non-posted |
| I/O Write | Non-posted |
| Configuration Read (Type 0 and 1) | Non-posted |
| Configuration Write (Type 0 and 1) | Non-posted |
| Message | **Posted** |
| AtomicOp | Non-posted |

Only **memory write** and **message** are posted. Everything else expects a completion.

![Posted and non-posted transactions](images/section3_txn_layer_gen5/lecture13/posted_and_non-posted_transactions.png)

### Transaction layer packet types

1. **Memory request** TLP
2. **Completion** TLP
3. **Configuration** TLP
4. **I/O request** TLP
5. **Message** TLP (including vendor-defined messages)

![Transaction layer packets](images/section3_txn_layer_gen5/lecture13/transaction_layer_packets.png)

> Transcript fixes: "PCA five" is PCIe Gen 5, "TLB" is TLP, and "extra CRC" is the end-to-end CRC (ECRC). The lecture says the sequence number is checked when the packet is "acknowledged". That check is done by the data link layer.


---

## Lecture 14: Memory Request TLP

A memory request TLP uses either a **3DW header** (32-bit address) or a **4DW header** (64-bit address). One **DW (double word) = 4 bytes**. This lecture walks through the 3DW header field by field.

### TLP on the link

Order on the wire: **STP**, **sequence number**, **header**, **data**, **digest (ECRC)**, **LCRC**, **END**.

![TLP header format, brief](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_brief.png)

The 3DW header is DW0, DW1 and DW2, each with Byte 0 to Byte 3.

![3DW header with byte and bit positions](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_brief_detailed.png)

### 3DW memory request header layout

| DW | Fields |
|---|---|
| **DW0** | Fmt, Type, T9, TC, T8, Attr (ID-based ordering), LN, TH, TD, EP, Attr (relaxed ordering, no snoop), AT, Length |
| **DW1** | Requester ID, Tag, Last BE, 1st BE |
| **DW2** | Address [31:2], PH |

### DW0

#### Fmt and Type

![Fmt and Type fields](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_type_and_format.png)

**Fmt (3 bits):**

| Encoding | Meaning |
|---|---|
| `000` | 3DW header, no data (for example memory read) |
| `001` | 4DW header, no data (memory read, 64-bit address) |
| `010` | 3DW header, with data (memory write) |
| `011` | 4DW header, with data (memory write, 64-bit address) |
| `100` | Prefix DW |

**Type (5 bits):**

| Encoding | Meaning |
|---|---|
| `00000` | Memory request |
| `00001` | Memory read lock request |
| `11011` | Deferrable memory write request |
| `00010` | I/O request |
| `00100` | Configuration Type 0 request |
| `00101` | Configuration Type 1 request |
| `10rrr` | Message request |
| `01010` | Completion |
| `01011` | Completion lock |
| `01100` | AtomicOp: Fetch and Add |
| `01101` | AtomicOp: Unconditional Swap |
| `01110` | AtomicOp: Compare and Swap |

For a memory request, Type is `00000`. Fmt then selects read or write and 3DW or 4DW.

#### TH (TLP hint) and PH (processing hint)

TH is a single bit. When **TH = 1**, the **PH** field (the two low bits of DW2) carries a hint to the root complex/CPU. The hint helps the CPU and drivers decide where to place or cache the data.

![Processing hints](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_processing_hints.png)

| PH | Meaning | Example from the lecture |
|---|---|---|
| `00` | **Bi-directional data**: frequent reads and writes by both device and host | Network card that keeps receiving and sending Ethernet packets |
| `01` | **Requester**: frequent reads and writes by the device | |
| `10` | **Target**: frequent reads and writes by the host | |
| `11` | **Target with priority**: frequent reads and writes by the host, high temporal locality | |

#### LN (lightweight notification)

An optional feature. An endpoint can ask to be notified when a registered cache line changes (lightweight cache coherency). It is valid only for memory reads, writes and completions. `0` = not an LN transaction, `1` = LN read, LN write or LN completion. The lecture says it is removed in Gen 6.

![Lightweight notification](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Lightweight_Notification.png)

#### Attr (attributes, 3 bits)

Attr sets the ordering rules for the TLP. Ordering is covered in a later lecture.

![Attribute field](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_attribute.png)

| Bit | Name | 0 | 1 |
|---|---|---|---|
| Byte 1, bit 2 | **ID-based ordering** | Not used when routing this TLP | Used when routing this TLP |
| Byte 2, bit 5 | **Relaxed ordering** | PCI strong ordering | PCI-X relaxed ordering |
| Byte 2, bit 4 | **No snoop** | Snoop required | No snoop required |

#### TC (traffic class)

![Traffic class](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Traffic_Class.png)

- 3 bits, `000` (TC0, default) to `111` (TC7).
- Only memory, AtomicOp and their completions use these TCs.
- The lecture says TC7 is processed fastest. TC is mapped to a virtual channel (VC), so the priority depends on that mapping and on VC arbitration.

#### Tag (T8, T9 and the DW1 tag)

Each request carries a **tag** so the requester can match the returning completions to the request.

![Tag field](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Tag.png)

| Tag size | Notes |
|---|---|
| 5-bit | Base feature |
| 10-bit | Uses T8 and T9 from DW0 plus the 8-bit Tag in DW1 |
| 8-, 11- or 13-bit | With phantom functions, per the slide |

#### Length

![Length field](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Length.png)

- 10 bits, in **DWs**.
- `00 0000 0001` = 1 DW, `11 1111 1111` = 1023 DW, and `00 0000 0000` = **1024 DW**.
- Maximum payload per request: 1024 DW x 4 bytes = **4096 bytes (4 KB)**.
- Address plus length must **not cross a 4 KB boundary**. Larger transfers need separate requests.

![Length and the 4 KB boundary](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Length_boundary.png)

#### AT (address translation, 2 bits)

![Address translation field](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Address_Translation.png)

| AT | Meaning |
|---|---|
| `00` | Default (untranslated) |
| `01` | Address translation request |
| `10` | Address is translated |
| `11` | Reserved |

#### EP (error poisoned)

![Error poisoned bit](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Error_Poisoned.png)

- `0`: the TLP data is valid.
- `1`: the TLP data is poisoned (known to be corrupt). Example from the lecture: the sender finds a problem part-way through a packet but the packet is already going out, so it sets EP and the receiver treats the data as bad.
- Transmitter support is optional. Receiver support is required.

#### TD (TLP digest)

![TLP digest bit](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_TLP_Digest.png)

`1` means a digest (ECRC) is added at the end of the TLP. `0` means no ECRC.

### DW1

#### Requester ID

![Requester ID](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Requester_ID.png)

| Bits | Field | Size |
|---|---|---|
| 15:8 | Bus number | 8 bits (256) |
| 7:3 | Device number | 5 bits (32) |
| 2:0 | Function number | 3 bits (8) |

A memory request is **address routed**, so the switch does not use the requester ID to route the request. It identifies who sent the request, so the completion can be routed back.

#### Byte enables (1st BE and Last BE)

![Byte enable fields](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Byte_Enable.png)

- **1st BE** qualifies bytes 3:0 of the **first DW**.
- **Last BE** qualifies bytes 3:0 of the **last DW**.
- Bit 3 maps to byte 3 and bit 0 maps to byte 0. A `1` means the byte is valid.
- The middle DWs are always fully valid.

**Example 1: send 10 bytes starting at address 0x3**

![Byte enable example 1](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Byte_Enable_example1.png)

| DW | Bytes | Valid |
|---|---|---|
| DW0 | 0x3 0x2 0x1 0x0 | Only 0x3 |
| DW1 | 0x7 0x6 0x5 0x4 | All |
| DW2 | 0xB 0xA 0x9 0x8 | All |
| DW3 | 0xF 0xE 0xD 0xC | Only 0xC |

Bytes 0x3 to 0xC are 10 bytes, spread over 4 DWs. **1st BE = `1000`**, **Last BE = `0001`**.

**Example 2: length = 10 DW, 1st BE = `1100`, Last BE = `0011`. How many bytes are transferred?**

![Byte enable example 2](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Byte_Enable_example2.png)

- 10 DW = 40 bytes.
- First DW: `1100` enables 2 of 4 bytes, so 2 bytes are ignored.
- Last DW: `0011` enables 2 of 4 bytes, so 2 bytes are ignored.
- Transferred: 40 - 4 = **36 bytes** (8 x 4 + 2 + 2).

### DW2: address

![Address field](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_Address_Field.png)

- Address [31:2]. Memory addresses are always **DW aligned**, so bits 1:0 are not sent. The low bits of DW2 hold PH.
- A 32-bit address reaches 2^32 = **4 GB**.
- Above 4 GB the **4DW header** is used (Fmt `x1`). DW2 holds Address [63:32] and DW3 holds Address [31:2] plus PH. The lecture quotes the 64-bit maximum as 8 exabytes.
- A memory TLP that targets an address below 4 GB **must** use the 3DW header.

![32-bit and 64-bit address headers against the system memory map](images/section3_txn_layer_gen5/lecture14_Memory_Request_TLP/TLP_header_format_memory_map.png)

> Transcript fixes: "DLP" and "TLB" are TLP, "dwarfs" and "DWT" are DW, "lost byte enable" is Last BE, "t h" is TH. The lecture says "100 and 11101" for config types and "1010" for completion. The slide gives `00100`, `00101` and `01010`. The lecture says up to "1023 DW" and "4023" for the maximum length. The maximum is 1024 DW (length field `0`), and 1023 is the largest non-zero encoding. For "Requester ID", the lecture implies it is ignored. It is not used for routing a memory request, but completions use it. The lecture says "01 translates" for AT. On the slide `01` is a translation request and `10` marks an already translated address.


---

## Lecture 15: Completion TLP

A **completion TLP** is returned by the completer for a **non-posted** request. It travels from an endpoint to the root complex or the other way round. It uses a **3DW header**, followed by data if the request was a read.

The **DW0** fields (Fmt, Type, TC, Attr, LN, TH, TD, EP, AT, Length) are the same as in the memory request TLP from Lecture 14. For a completion, Type is `01010`. Only DW1 and DW2 differ.

### Completion header layout

| DW | Fields |
|---|---|
| **DW0** | Fmt, Type, T9, TC, T8, Attr, LN, TH, TD, EP, Attr, AT, Length |
| **DW1** | Completer ID, Compl. Status, BCM, Byte Count |
| **DW2** | Requester ID, Tag, R (reserved), Lower Address |

### Completer ID

The bus, device and function number (BDF) of the device **returning the completion**. The completer fills it in.

![Completer ID](images/section3_txn_layer_gen5/lecture15/TLP_header_format_completer_ID.png)

### Completion status (3 bits)

The completion reports whether the request succeeded.

![Completion status code field](images/section3_txn_layer_gen5/lecture15/TLP_header_format_Completer_Status_Code_Field.png)

| Code | Name | Meaning |
|---|---|---|
| `000` | **SC**, Successful Completion | The request completed |
| `001` | **UR**, Unsupported Request | Called **master abort** in PCI |
| `010` | **CRS**, Configuration Request Retry Status | The device is not ready yet. The host does not treat it as an error, so enumeration continues and retries later |
| `100` | **CA**, Completer Abort | Called **target abort** in PCI |
| Others | Reserved | |

The lecture says the reasons for each failure status come in later lectures.

### Byte count (12 bits)

The number of bytes **remaining** to satisfy the requested transfer, **including the payload of this completion**. A request can be split into several completions. Each one reports how much is still left.

![Byte count field](images/section3_txn_layer_gen5/lecture15/TLP_header_format_Byte_Count_Field.png)

### Byte count modified (BCM, 1 bit)

![Byte count modified field](images/section3_txn_layer_gen5/lecture15/TLP_header_format_Byte_Count_Modified_Field.png)

- Set only by **PCI-X completers or bridges**. It is allowed only in the first completion of a multi-completion sequence.
- `1`: Byte Count was modified and holds the count for **this completion only**.
- `0`: Byte Count was not modified and holds the **total bytes remaining**.

### DW2

Requester ID and Tag are copied from the request. The requester ID routes the completion back to the requester, and the tag lets the requester match it to the original request. The lecture does not cover DW2. The names are read from the slides.

> Transcript fixes: "TLB" is TLP, "W0, w1, w2" are DW0, DW1, DW2, "a VM" is BCM, and "completed abort" is Completer Abort. The lecture says the CRS code is "010" and the CA code is "100". The slide gives `010b` and `100b` for them, and `001b` for UR. The lecture words the byte count as "remaining ... to satisfy the request". The slide adds that it includes the current payload.


---

## Lecture 16: Configuration Request TLP

A configuration request TLP has a **3DW header**. DW0 and DW1 use the same fields as the memory request TLP (Lecture 14). DW2 is different: it names the target function and the register to access.

![Configuration request TLP header](images/section3_txn_layer_gen5/lecture16/TLP_header_format_configuration_Request_TLP.png)

### Header layout

| DW | Fields |
|---|---|
| **DW0** | Fmt, Type, T9, TC, T8, Attr, LN, TH, TD, EP, Attr, AT, Length |
| **DW1** | Requester ID, Tag, Last BE, 1st BE |
| **DW2** | Bus Number, Device, Function, R, Ext Reg No., Register No., R |

### DW2: target and register

- **Bus number, device number and function number** are always present. The request is **ID routed**: it must name the exact bus, device and function it configures.
- **Register number** (with the extended register number) is the **offset** into the function's configuration space. For example, to read the Vendor ID or Device ID, the register number selects that offset.
- R bits are reserved.

### Fmt and Type

| Name | Fmt | Type | Description |
|---|---|---|---|
| CfgRd0 | `000` | `00100` | Config Read Type 0 request |
| CfgWr0 | `010` | `00100` | Config Write Type 0 request |
| CfgRd1 | `000` | `00101` | Config Read Type 1 request |
| CfgWr1 | `010` | `00101` | Config Write Type 1 request |

Reads use Fmt `000` (3DW, no data). Writes use Fmt `010` (3DW, with data).

### Length

The maximum configuration request size is **1 DW**. A configuration request reads or writes **one register at a time**, so Length is always 1.

> Transcript fixes: "TLB" is TLP, and "W1, w2, w3" are DW0, DW1, DW2. The lecture says CfgRd0 is Fmt `000` and Type `00100`. This matches the slide. The slide also gives CfgWr0 as `010`/`00100`, CfgRd1 as `000`/`00101` and CfgWr1 as `010`/`00101`. The lecture only says "similarly", so I took those from the slide. The lecture does not name the Ext Reg No. field. I read it from the slide.


---

## Lecture 17: I/O Request TLP

The I/O request TLP exists for **legacy PCI** compatibility. The lecture says it is supported only for legacy use. It has a **3DW header**, and most fields match the memory request TLP (Lecture 14).

![I/O request TLP header](images/section3_txn_layer_gen5/lecture17/TLP_header_format_IO_request_TLP.png)

### Header layout

| DW | Fields |
|---|---|
| **DW0** | Fmt, Type, T9, TC, T8, Attr, LN, TH, TD, EP, Attr, AT, Length |
| **DW1** | Requester ID, Tag, Last BE, 1st BE |
| **DW2** | Address [31:2], R (reserved) |

### Key points

- **Max size is 1 DW.** Length is at most 1 DW.
- **Routed by address.** DW2 holds the I/O address.
- **32-bit I/O address space.** PCIe supports a maximum I/O address space of 32 bits. This is why I/O requests only use a 3DW header, with no 4DW form.
- Type is `00010` (I/O request). A read has no data (Fmt `000`). A write carries data (Fmt `010`).
- I/O reads and writes are **non-posted**, so both get a completion (see Lecture 13).

> Transcript fixes: "DLP" is TLP, "PCA" is PCI/PCIe, and "W0, w1, w2" are DW0, DW1, DW2. The lecture's sentence "either request or input output request or output based on the addresses" is garbled. The slide says I/O requests are routed based on address. The Fmt/Type values and the posted/non-posted line are not on this slide. I took them from Lectures 13 and 14.


---

## Lecture 18: Message TLP and Vendor-Defined Message TLP

A message TLP has a **4DW header**. DW0 has the same fields as the other TLPs. DW1 holds a **Message Code** in place of the byte enables. DW2 holds a **Vendor ID**. DW3 is for vendor definition.

![Vendor-defined message TLP header](images/section3_txn_layer_gen5/lecture18/TLP_header_format_Vendor_defined_Message_TLP.png)

### Header layout

| DW | Fields |
|---|---|
| **DW0** | Fmt, Type, T9, TC, T8, Attr, LN, TH, TD, EP, Attr, AT, Length |
| **DW1** | Requester ID, Tag, **Message Code** |
| **DW2** | Target BDF (only if ID routing is used, otherwise reserved), **Vendor ID** |
| **DW3** | For vendor definition (the PCI-SIG uses the top byte as the **Subtype**) |

### Message transactions

- Messages are **posted** and consist of a **request only**. No completion comes back.
- A message **may or may not carry a data payload**.

### Type field and routing

The Type field is `10rrr`. The top two bits `10` mark a message TLP. The three low bits **rrr** are the **message routing sub-field**.

![Message TLP type field](images/section3_txn_layer_gen5/lecture18/TLP_header_format_Message_TLP_type_field.png)

| rrr | Routing |
|---|---|
| `000` | Route to Root Complex (implicit) |
| `001` | Route by address (uses the address fields) |
| `010` | Route by ID (uses the requester ID field) |
| `011` | Broadcast by Root Complex (implicit) |
| `100` | Local, terminate at receiver (implicit) |
| `101` | Gather and route to Root Complex (implicit) |
| Others | Reserved |

For vendor-defined messages, only these routings are allowed: route to Root (`000`), route by ID (`010`), broadcast by Root (`011`) and local (`100`).

### Message code (8 bits)

The message code says what the message is.

![Message code field](images/section3_txn_layer_gen5/lecture18/TLP_header_format_Message_TLP_Message_code_field.png)

| Message code | Message | If the completer does not support it |
|---|---|---|
| `0111 1110` | **Type 0** vendor-defined message | Treated as **Unsupported Request (UR)** |
| `0111 1111` | **Type 1** vendor-defined message | **Silently dropped**, no error |

The lecture also lists other message categories: Unlock, Latency Tolerance Reporting (LTR), Optimized Buffer Flush/Fill (OBFF), power management messages, legacy interrupt (INTx) messages, error messages and ignored messages. These have their own message codes. The vendor-defined messages are the two codes above.

### Vendor ID and Subtype

![Vendor ID and subtype](images/section3_txn_layer_gen5/lecture18/TLP_header_format_Message_TLP_vendor_ID_and_Subtype.png)

The PCI-SIG defines its own messages using a **Type 1 vendor-defined message** with Vendor ID `0001h` (PCI-SIG). The **Subtype** field in DW3 picks the message:

| Subtype | Message |
|---|---|
| `0000 0000` | Lightweight Notification (LN) |
| `0000 1000` | Device Readiness Status (DRS) |
| `0000 1001` | Function Readiness Status (FRS) |

### Summary of the TLP header formats

The lecture ends by listing the TLP types that appear on the bus:

| TLP | Header |
|---|---|
| Memory request (read or write) | 3DW (32-bit address) or 4DW (64-bit address) |
| I/O request | 3DW |
| Configuration request | 3DW |
| Completion | 3DW |
| Message / vendor-defined message | 4DW |

A memory read carries no data. A memory write carries the number of DWs given in Length.

![Summary of the TLP header formats](images/section3_txn_layer_gen5/lecture18/TLP_header_format_summary.png)

> Transcript fixes: "DLP" is TLP, "DW" and "DWT" are DW, and "route complex" is Root Complex. The lecture says the message code is "represented in this three by three", which is garbled. The slides give the 8-bit message code and the 3-bit routing sub-field in Type. The lecture says that if the message is Type 1 there is no error if not supported, and Type 0 gives an unsupported request. That matches the slide. The lecture says the memory read "length can be zero DW". A read has no data payload, but its Length field still gives the number of DWs requested (see Lecture 14). The message code values, the routing table, the header layout and the subtype table come from the slides. The summary table's header sizes combine the slide with Lectures 14 to 17.


---

## Lecture 19: Flow Control Mechanism

PCIe flow control is **credit based**. A transmitter sends a TLP only when the receiver has advertised enough buffer space (credits) for it. Without credits, the TLP waits. The counters live in the **transaction layer**. The **data link layer** carries the credit values between the two ends using DLLPs.

### Credit units

![Credit units](images/section3_txn_layer_gen5/lecture19/Credit_units.png)

| Credit | Size |
|---|---|
| 1 **data** credit | 4 DW = **16 bytes** |
| 1 **header** credit, request (posted and non-posted) | 5 DW = **20 bytes** (maximum header of 4 DW plus the optional 1 DW digest) |
| 1 **header** credit, completion | 4 DW = **16 bytes** (3 DW header plus digest) |

- A TLP type without enough credits cannot be sent. Other TLP types can still be sent if they have enough credits.
- A TLP with data (a write, or a completion with data) needs credits for **both header and data**.

### Six credit types and receiver buffers

Each virtual channel (VC) has three TLP categories, and each has a header and a data credit:

| Category | Header credit | Data credit |
|---|---|---|
| Posted | PH | PD |
| Non-posted | NPH | NPD |
| Completion | CPLH | CPLD |

The receiver keeps a separate buffer for each of the six. The transmitter keeps the matching flow control counters. The lecture uses VC0 for the examples. A device can have VC0 to VC7.

![Flow control buffer organization](images/section3_txn_layer_gen5/lecture19/flow_control_buffer_organization.png)

### Where the logic sits

![Location of flow control logic](images/section3_txn_layer_gen5/lecture19/location_of_flow_control_logic.png)

The FC counters and receive buffers are in the transaction layer. The data link layer passes credit information between the two devices (the link path in the slide) and TLPs flow the other way.

### Preparing the link: LTSSM and DLCMSM

![Preparing the link for TLP transmission](images/section3_txn_layer_gen5/lecture19/preparing_link_for_TLP_transmission.png)

After reset, two state machines work together:

- **LTSSM** (Link Training and Status State Machine, physical layer) trains and initializes the link.
- **DLCMSM** (Data Link Control and Management State Machine, data link layer) tracks the link state and initializes flow control for VC0.

#### DLCMSM states

![DLCMSM diagram](images/section3_txn_layer_gen5/lecture19/DLCMSM_diagram.png)

| State | What happens |
|---|---|
| **DL_Inactive** | State after reset. Moves on when the physical link is up and the link is enabled |
| **DL_Feature** | Entered if link feature exchange is enabled. Sends **Data Link Feature DLLPs**. Leaves on successful exchange or when InitFC1 is received |
| **DL_Init** | **FC_Init1**: send InitFC1 DLLPs. **FC_Init2**: send InitFC2 DLLPs |
| **DL_Active** | Entered when FC initialization is complete. The link is up for TLPs |

DL_Inactive, DL_Feature and DL_Init together are **DL_Down**. DL_Active is **DL_Up**. If the physical link goes down (Phy LinkUp = 0), the state machine returns to DL_Inactive.

### DLLP types

![DLL packet formats](images/section3_txn_layer_gen5/lecture19/DLL_packet_format.png)

The DLLP formats are Ack/Nak, **flow control**, **data link feature**, power management and vendor specific. Each is framed by SDP and END and protected by a 16-bit CRC. This lecture covers flow control and data link feature DLLPs.

### Data link feature DLLP

![Data link feature DLLP](images/section3_txn_layer_gen5/lecture19/Data_Link_Feature_DLLPs.png)

It carries a **Feature Acknowledge (FA)** bit and **Link Feature Support** bits. One support bit is **Scaled Flow Control**. Scaled flow control is only supported from Gen 3 onward, so the devices first exchange this DLLP to find out whether both ends support it.

### Flow control DLLP

![Flow control DLLP type field](images/section3_txn_layer_gen5/lecture19/Flow_control_DLLPs_Type.png)

A flow control DLLP carries the DLLP type (with the VC ID), **Hdr Scale**, **Header FC Credits**, **Data Scale** and **Data FC Credits**.

| DLLP type | Name | Use |
|---|---|---|
| `0100 0VVV` | InitFC1-P | FC initialization |
| `0101 0VVV` | InitFC1-NP | FC initialization |
| `0110 0VVV` | InitFC1-Cpl | FC initialization |
| `1100 0VVV` | InitFC2-P | FC initialization |
| `1101 0VVV` | InitFC2-NP | FC initialization |
| `1110 0VVV` | InitFC2-Cpl | FC initialization |
| `1000 0VVV` | UpdateFC-P | Sent periodically at run time |
| `1001 0VVV` | UpdateFC-NP | Sent periodically at run time |
| `1010 0VVV` | UpdateFC-Cpl | Sent periodically at run time |

`VVV` is the VC ID.

![Header scale and data scale](images/section3_txn_layer_gen5/lecture19/flow_control_DLLPs_headerScale_dataScale.png)

| Scale field | Meaning |
|---|---|
| `00` | Scale 1, legacy, no scaled flow control |
| `01` | Scale 1, scaled flow control |
| `10` | Scale 4, scaled flow control |
| `11` | Scale 16, scaled flow control |

### Flow control initialization

![Flow control initialization sequence](images/section3_txn_layer_gen5/lecture19/flow_control_Init_sequence.png)

- **VC0** is initialized automatically after link training, because VC0 cannot be disabled. Software can enable other VCs later, and that triggers FC initialization for those channels.
- **FC_INIT1**: the two ends exchange credits.
- **FC_INIT2**: the credit exchange is confirmed.

Each end sends InitFC1 for P, NP and Cpl. Each DLLP carries the header credits and data credits that end can accept.

![InitFC1 exchange](images/section3_txn_layer_gen5/lecture19/InitFC1_DLLP_exchange.png)

![InitFC2 exchange](images/section3_txn_layer_gen5/lecture19/InitFC2_DLLP_exchange.png)

In the InitFC2 slide, DL_Up from the LTSSM tells the DLCMSM that the physical link is up.

#### Infinite buffer advertisement

![Infinite buffer advertisement](images/section3_txn_layer_gen5/lecture19/infinite_buffer_advertisement.png)

- Advertising a credit value of **0** in InitFC1 and InitFC2 means **infinite credits**. The transmitter can send any number of TLPs without checking credits.
- No UpdateFC DLLPs are needed if the receiver advertised infinite header **and** data credits.

### Flow control elements

![Flow control elements in the DLL](images/section3_txn_layer_gen5/lecture19/flow_control_elements_in_DLL.png)

| Device | Counter | Meaning |
|---|---|---|
| A (transmitter) | **CC**, Credits Consumed | Credits used so far |
| A | **PTLP**, Pending TLP | Credits needed for the TLP waiting to go |
| A | **CR**, Credits Required | CC + PTLP |
| A | **CL**, Credit Limit | Latest value advertised by the receiver |
| B (receiver) | **CrAl**, Credits Allocated | Buffer credits B has made available. Hardware initializes it to the largest credit value the receive buffer supports |
| B | **CrRcv**, Credits Received | Credits of the TLPs received (optional counter, used for the overflow check) |

![FC initialization in the DLL](images/section3_txn_layer_gen5/lecture19/FC_initialization_in_DLL.png)

Device B sends its Credits Allocated value in an FC DLLP. Device A stores it in its Credit Limit counter. InitFC1 and InitFC2 DLLPs are used during initialization. UpdateFC DLLPs are used at run time.

![Flow control after initialization](images/section3_txn_layer_gen5/lecture19/Flow_Control_after_Initialization.png)

Before sending a TLP, the transmitter checks Credits Required (CR) against the Credit Limit (CL). CR is the sum of CC and the credits the pending TLP needs.

### The transmit check (two's complement)

![Two's complement check before Tx](images/section3_txn_layer_gen5/lecture19/twos_compliment_check_before_Tx.png)

The transmitter may send only if the difference between CL and CR does not exceed half the counter range:

- Header credits: `[CL - (CC + PTLP)] mod 256 <= 128`
- Data credits: `[CL - (CC + PTLP)] mod 4096 <= 2048`

These values are for scale factor 1 (8-bit header counter, 12-bit data counter).

### Worked example (scale factor 1, VC0, NP header credits)

All values are in hex. `66h` = 102 credits.

**Stage 1: initialization complete.** Device B advertises CrAl = 66h. Device A sets CL = 66h and CC = 00h. B has CrRcv = 00h.

![Stage 1](images/section3_txn_layer_gen5/lecture19/example_stage1_initialization_complete.png)

**Stage 2: first TLP sent.** A sends a TLP, so CC becomes 01h. B receives it, so CrRcv becomes 01h.

![Stage 2](images/section3_txn_layer_gen5/lecture19/example_stage2_FC_first_TLP_sent.png)

**Stage 3: receive buffer fills up.** A keeps sending until CC = CL = 66h. A has no credits left. B has CrRcv = CrAl = 66h, so its receive buffer is full.

![Stage 3](images/section3_txn_layer_gen5/lecture19/example_stage3_Rx_FC_buffer_fills_up.png)

**Stage 4: buffer overflow check.** If another TLP arrived, CrRcv would exceed CrAl. B's optional check flags this as an **error** (buffer overflow).

![Stage 4](images/section3_txn_layer_gen5/lecture19/example_stage4_buffer_overflow_check.png)

**Stage 5: FC update.** B consumes 3 headers and removes them from its buffer. CrAl increments from 66h to 69h. B sends an **UpdateFC DLLP**, and A updates CL to 69h. The next check for sending a TLP succeeds.

![Stage 5](images/section3_txn_layer_gen5/lecture19/example_stage5_FC_update.png)

### Counter rollover

The counters wrap around. The available credit is still CL - CR, computed with two's complement.

![FC counter rollover](images/section3_txn_layer_gen5/lecture19/FC_Counter_Rollover.png)

| Case | CL | CR | Available credit |
|---|---|---|---|
| Before CL rolls over | F8h | E8h | 10h (16 credits) |
| After CL rolls over | 08h | F8h | 10h (16 credits) |

After rollover, the available credit is the sum of the part above CR and the part below CL, and the two's complement subtraction gives the same result.

#### Rollover problem

![FC counter rollover problem](images/section3_txn_layer_gen5/lecture19/FC_Counter_Rollover_Problem.png)

The counters cannot tell whether CL stayed ahead of CR as it should, or CR passed CL by mistake. If that happened, the subtraction result would be a large value. To catch this, it is an **error** if the difference ever exceeds **half the counter value**. So the largest buffer a receiver can advertise is **half the counter maximum**.

### Scaled flow control

![Scaled FC credit calculation](images/section3_txn_layer_gen5/lecture19/scaled_FC_credit_Calculation.png)

- Scaled flow control changes the **value advertised** in the flow control DLLPs (InitFC1, InitFC2, UpdateFC).
- The meaning of a credit inside a device **does not change**: 1 data credit is always 16 bytes, and 1 header credit is always 16 or 20 bytes depending on the header type.
- It **does change the counter size** in the devices. Larger counters allow more credits to be advertised.

| Scale factor | Header credit counter | Data credit counter |
|---|---|---|
| 1 | 8-bit | 12-bit |
| 4 | 10-bit | 14-bit |
| 16 | 12-bit | 16-bit |

#### Maximum advertised receive buffer size

![Max advertised receive buffer size](images/section3_txn_layer_gen5/lecture19/mac_advertised_Receive_Buffer_size.png)

Because of the half-counter rule, a receiver can advertise at most half the counter range:

| Scale factor | Max header credits | Max data credits |
|---|---|---|
| 1 | 127 | 2047 |
| 4 | 508 | 8188 |
| 16 | 2032 | 32752 |

### Minimum initial advertisement

A receiver must advertise at least these credits at scale factor 1:

![Minimum initial flow control advertisement](images/section3_txn_layer_gen5/lecture19/minimum_initial_flow_control_advertisement.png)

| Credit type | Minimum advertisement |
|---|---|
| Posted header (PH) | 1 credit (4 DW header + 1 DW digest = 5 DW) |
| Posted data (PD) | Enough for the largest Max_Payload_Size of all functions in the device. For 1024 bytes: 1024 / 16 = **64 credits** |
| Non-posted header (NPH) | 1 credit (5 DW) |
| Non-posted data (NPD) | 1 credit, or 2 credits if AtomicOps are supported |
| Completion header (CPLH) | 1 credit (3 DW header + 1 DW digest = 4 DW) for switch ports and root ports that support peer-to-peer. **Infinite** (advertise 0) for endpoints and root ports without peer-to-peer |
| Completion data (CPLD) | Same as PD for switch ports and root ports with peer-to-peer. **Infinite** for endpoints and root ports without peer-to-peer |

For scale factors 4 and 16:

![Minimum initial flow control advertisement, scale factors 4 and 16](images/section3_txn_layer_gen5/lecture19/minimum_initial_flow_control_advertisement_continued.png)

| Credit type | Scale 4 | Scale 16 |
|---|---|---|
| PH | 1 credit (4 units) | 1 credit (16 units) |
| PD (Max_Payload_Size 1024 B) | 1024 / (16 x 4) + 1 = **17** | 1024 / (16 x 16) + 1 = **5** |
| NPH | 1 credit (4 units) | 1 credit (16 units) |
| NPD | 1 credit (4 units), or 2 credits (8 units) with AtomicOps | 1 credit (16 units), or 2 credits (32 units) with AtomicOps |
| CPLH | 1 credit (4 units) for switch ports and root ports with peer-to-peer. 0 (infinite) for endpoints and root ports without peer-to-peer | 1 credit (16 units). 0 (infinite) for endpoints and root ports without peer-to-peer |
| CPLD | Same as PD, or 0 (infinite) for endpoints and root ports without peer-to-peer | Same as PD, or 0 (infinite) for endpoints and root ports without peer-to-peer |

"Units" is the term the slide uses for the credits counted inside the device.

### UpdateFC frequency

![Update FC frequency](images/section3_txn_layer_gen5/lecture19/Update_FC_Frequency.png)

- An UpdateFC DLLP for each packet type (P, NP, Cpl) must normally be scheduled **within every 30 us** (-0% / +50%).
- If the link is in a state other than **L0 or L0s**, no updates are sent.
- If the **Extended Sync** bit (in the Link Control register) is set, the limit becomes **120 us** (-0% / +50%).
- The spec recommends sending UpdateFC at the rate given by `((Max_Payload_Size + TLP overhead) x UpdateFactor + internal delay) / link width`. This is a recommendation, not a requirement.

### Transmitter check for FC updates

![Transmitter checks for FC updates](images/section3_txn_layer_gen5/lecture19/Transmitter_Checks_for_FC_Updates.png)

- A transmitter **may optionally** check that FC updates arrive at least every 30 us.
- It only checks when the link is in **L0 or L0s**.
- It uses a timer with a **200 us** limit (-0% / +50%).
- The timer resets when an FC DLLP, or any DLLP, is received.
- If the timer expires, the physical layer retrains the link through the **LTSSM Recovery** state.
- The timeout mechanism is **disabled** when infinite credits were advertised.

### Posted request acceptance rule

A device must not hold a posted request for more than **10 us**. It must either process the received posted request and return flow control credits within 10 us, or rely on a restricted programming model that ensures a posted request is never sent when the device cannot service it in time. The 10 us limit does not apply in some conditions, for example just after a reset. This rule is from the lecture. It is not on the slides.

> Transcript fixes: "DLP" is DLLP when the lecture talks about flow control packets, and "TLB" is TLP. "init fc one" is InitFC1, "credit received" in the condition CL - CR is Credits Required, and "2.8 by two" or "two over eight divided by two" is 2^8 / 2. The lecture says "44 096" for the data check. The slide says mod 4096 <= 2048. The lecture says the header scale `00` is "no scale" and `01` is "scaled", which matches the slide. The lecture quotes 124 for the scale 1 max header credits and 2038 for scale 16. The slide says 127 and 2032, and the notes use the slide values. The lecture says 5 DW for a request header credit, which is the 4 DW maximum header plus 1 DW digest. The lecture says "100 buffers, only 50 usable" as an example of the half-counter rule. The rule is half the counter range, not half the actual buffer. The lecture calls the 66 credits "66". On the slides it is 66h (102 decimal), so I kept the hex values. On the rollover slide, the result is labelled 0Fh, but the binary shown is `00010000`, which is 10h, so the notes use 10h.


---

## Lecture 20: Transaction Ordering

PCIe defines which TLPs may pass other TLPs. The rules prevent **stale data** (producer/consumer problems) and **deadlock**.

### Ordering rules table

![PCI ordering rules](images/section3_txn_layer_gen5/lecture20/PCI_ordering_rules.png)

The table asks: **can the row packet pass the column packet?**

| Row (can it pass...) | Posted: memory write or message (col 2) | Read request (col 3) | I/O or Cfg write request (col 4) | Read completion (col 5) | I/O or Cfg write completion (col 6) |
|---|---|---|---|---|---|
| **A**: Posted request (memory write) | **No** | **Yes** | **Yes** | Y/N | Y/N |
| **B**: Read request | **No** | Y/N | Y/N | Y/N | Y/N |
| **C**: I/O or Cfg write request | **No** | Y/N | Y/N | Y/N | Y/N |
| **D**: Read completion | **No** | **Yes** | **Yes** | Y/N (see below) | Y/N |
| **E**: I/O or Cfg write completion | Y/N | **Yes** | **Yes** | Y/N | Y/N |

- **No**: the row packet must not pass the column packet.
- **Yes**: the row packet must be allowed to pass.
- **Y/N**: passing is allowed but not required (the receiver may or may not reorder).

The main rules:

1. A **posted write cannot pass another posted write** (A vs column 2). Writes arrive in the order they were issued.
2. **No non-posted request or completion (rows B, C, D) can pass a posted write** (column 2).
3. A **posted write may pass a read request** (A vs column 3).
4. A **completion must be allowed to pass a non-posted request** (D and E vs columns 3 and 4). This prevents deadlock.

### Rule 1: posted writes stay in order (stale data example)

The scenario: Device A writes data to Device B (**posted B1**) and then writes a flag to Device C (**posted C1**) to say that B's data is valid. Both go through a bridge.

![Device A has two posted writes](images/section3_txn_layer_gen5/lecture20/ordering_violation_example.png)

1. A sends posted B1 and posted C1. B1 reaches the bridge, and the bridge puts it into the queue for Device B.

   ![B1 reaches the bridge](images/section3_txn_layer_gen5/lecture20/ordering_violation_example_posted_B1.png)

2. C1 reaches the bridge, and the bridge puts it into the queue for Device C.

   ![C1 reaches the bridge](images/section3_txn_layer_gen5/lecture20/ordering_violation_example_posted_C1.png)

3. The write to B is **blocked** for some reason, for example B is full, or the bus is in a low-power state or lacks credits.

   ![Write to Device B is blocked](images/section3_txn_layer_gen5/lecture20/write_to_agentB_is_blocked.png)

4. If the bridge lets C1 pass, **the write to C succeeds** while B1 is still stuck.

   ![Write to Device C succeeds](images/section3_txn_layer_gen5/lecture20/C1_posted_successfully.png)

5. Device C sees the flag and reads from Device B. B has not received the new data yet, so it returns **stale data**.

   ![Device C reads stale data from Device B](images/section3_txn_layer_gen5/lecture20/DeviceC_reads_from_deviceB.png)

The fix is rule 1: the bridge must **not let C1 pass B1**. The bridge keeps posted writes in order. This is the posted-write-passes-posted-write "No" in the table.

### Deadlock avoidance

![Deadlock avoidance](images/section3_txn_layer_gen5/lecture20/deadlock_avoidance.png)

A **deadlock** happens when two or more agents will not finish outstanding transactions until their own earlier transactions complete. It takes **two agents** to break the rule. If only one agent breaks it, there is no deadlock.

The strict rule: **if you cannot do a read or non-posted write, you must allow posted and completion cycles behind it to pass.** For example, an agent does not want to generate a completion for another agent's request until its own outstanding request is serviced. If both agents do this, the link deadlocks.

**Example: both devices send non-posted requests to each other**

1. Each device has two non-posted requests (A1 and A2, B1 and B2), all aimed at the other device.

   ![Each agent has two non-posted transactions for the other](images/section3_txn_layer_gen5/lecture20/deadlock_example.png)

2. Each device sends its first request (A1 to B, B1 to A).

   ![First non-posted transactions sent](images/section3_txn_layer_gen5/lecture20/deadlock_example_first_transaction.png)

3. Each device completes the first request it received and places the **completion behind its own second non-posted request** (A2 in front of Comp B1 in A's transmitter, B2 in front of Comp A1 in B's).

   ![Completion placed behind a non-posted transaction](images/section3_txn_layer_gen5/lecture20/deadlock_example_placing_completion_behind_nonposted_transaction.png)

4. Device B will not take A's second non-posted request, because it is still waiting for the completion of B1. In PCIe this means B does not give a **credit update for non-posted** TLPs. A's transmitter is stuck, and Comp B1 is stuck behind A2.

   ![Device B cannot proceed](images/section3_txn_layer_gen5/lecture20/deadlock_example_DeviceB_cannot_proceed_with_NP_transaction.png)

5. The same happens in the other direction: Device A will not take B's second non-posted request, because it is waiting for the completion of A1.

   ![Device A cannot proceed](images/section3_txn_layer_gen5/lecture20/deadlock_example_DeviceA_cannot_proceed_with_NP_transaction.png)

Both agents refuse more transactions while they wait for completions that are stuck behind those same transactions. This is a **classic deadlock**. The lecture says the system hangs and only a reset recovers it.

The fix is the table: **a completion must be able to pass a non-posted request.** Then Comp B1 passes A2, and A1's completion passes B2.

### Completion association

![Completion association](images/section3_txn_layer_gen5/lecture20/completion_association.png)

- **Completions for different requests can return out of order.** Each completion is matched to its request by the **transaction ID** (requester ID plus tag, see Lecture 14). Example: requests 7, 8 and 9 can complete as Cpl:8, Cpl:7 and Cpl:9.
- **Multiple completions for one request return in order.** A request larger than the Max_Payload_Size is split into several completions with the same transaction ID. Example: Packet 10 is split into Cpl:1, Cpl:2 and Cpl:3. These must arrive in that order, or the data cannot be reassembled.

This is the "read completion passing read completion" entry in the table. It is allowed for completions of different requests, and not allowed for completions of the same request.

### Modified ordering attributes

![Modified ordering attributes](images/section3_txn_layer_gen5/lecture20/modified_ordering_attributes.png)

The strict ordering can be loosened in two ways:

- **Per transaction: relaxed ordering.** The Relaxed Ordering attribute bit in the TLP header (Lecture 14) says data ordering is not needed for this transaction. The lecture says the ordering still has to be maintained inside the endpoint.
- **Per stream: virtual channels.** TCs (8 of them) are mapped to VCs. **Ordering is kept inside a VC, and there is no ordering between VCs.**

Using virtual channels:

- Supports **QoS**.
- Helps avoid deadlock where two types of streams depend on each other. If one channel is busy or stuck, the other can still make progress.
- More buffer space in a channel can add latency, because the buffer has to be searched. The lecture says to use smaller buffers when implementing VCs. It is a trade-off between size, speed and performance.

> Transcript fixes: "PCA" is PCI/PCIe, "pause" and "pass" are used loosely for "pass", "TLB" is TLP, and "fruit complex" is root complex. The lecture says "posted request can pass the read request, yes", which matches the table (row A, columns 3 and 4). The lecture's explanation of the stale-data example is hard to follow. The notes follow the slide sequence (A writes B1 then C1, C1 reaches C first, C reads stale B1). The lecture says a read completion cannot pass another read completion. The table shows Y/N for column 5, and the lecture and the "completion association" slide give the actual rule: completions of the same request stay in order, completions of different requests may be reordered. The Y/N meaning ("allowed, not required") and the exact bridge behavior in rule 1 are my reading of the table and the lecture. They are not stated this way on the slides.

**Next:** the Gen 6 transaction layer.
