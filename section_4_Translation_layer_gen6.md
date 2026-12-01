# Section 4: Transaction Layer (Gen 6)

## Lecture 21: Gen 6 Flit Mode TLP

### 1. Flit Assembly / Disassembly

![Flit assembly and disassembly](images/section4_txn_layer_gen6/lecture21/FLIT_assembly_disassembly.png)

Transmit side (Device A):

1. **Software layer** hands over header and data.
2. **Transaction layer** packs them into TLPs.
3. **Data link layer** adds the **DLP** (data link payload, 6 B).
4. **Physical layer** adds the **CRC** (8 B) and **ECC** (6 B). The finished packet is a **flit**.

Receive side (Device B), in reverse:

1. The physical layer checks the **CRC** (cyclic redundancy check).
2. It runs **FEC** (forward error correction, Reed-Solomon based) and corrects errors it finds.
3. The data link layer removes the DLP.
4. The transaction layer unpacks the TLPs and passes header and data to software.

> "DLP" here means the **Data Link Payload** in the flit. It is not the same thing as a TLP (transaction layer packet), even though the lecture sometimes says "DLP" for a TLP.

### 2. What is a Flit?

![What is a flit](images/section4_txn_layer_gen6/lecture21/what_is_FLIT.png)

A **flit** is the new basic unit of transfer in PCIe Gen 6. It is a fixed **256 bytes**:

| Part | Size | Added by |
|---|---|---|
| TLP info | 236 B | Transaction layer |
| DLP | 6 B | Data link layer |
| CRC | 8 B | Physical layer |
| ECC (FEC info) | 6 B | Physical layer |
| **Total** | **256 B** | |

Points from the slide:

- Flit mode can also be used at speeds below Gen 6 if the device supports it.
- In flit mode the basic unit is the flit, not the TLP or DLLP.
- One or more TLPs can sit in one flit. A TLP can **span multiple flits**, depending on payload size.
- ACK/NAK and retry work at **flit level**, not per TLP.

### 3. Architecture in Flit Mode

![PCIe Gen 6 architecture in flit mode](images/section4_txn_layer_gen6/lecture21/PCIe_gen6_architecture_FM_1b-1b.png)

- **Transaction layer:** a TLP has local prefix(es), header base, OHC, data payload and TLP trailer. TLPs are populated into the 236 B area of a flit.
- **Data link layer:** TLP (236 B) + DLP (6 B) = 242 B. It holds the transmit replay buffer.
- **Physical layer:** adds CRC (8 B) and ECC (6 B) to make 256 B. Then byte striping, scrambling, encoding and PAM4 Tx/Rx.

### 4. Non-Flit Mode (NFM) TLP vs Flit Mode (FM) TLP

![TLP structure NFM vs FM](images/section4_txn_layer_gen6/lecture21/TLP_structure_PCIe_6_FM.png)

| NFM TLP (Gen 5 and earlier) | FM TLP (Gen 6) |
|---|---|
| Start | (gone) |
| Sequence number | (gone; flit-level handling) |
| TLP prefix(es) | **Local** TLP prefix(es) only. End-to-end prefix content moved into OHC |
| Header | **Header base** + **OHC** |
| Data payload | Data payload |
| ECRC | **TLP trailer** |
| LCRC | (gone; flit CRC replaces it) |
| End | (gone) |

**OHC = Orthogonal Header Content.** The presence and format of an OHC depend on the TLP type and the features needed. "Orthogonal" means each OHC is independent of the base header and can be added in any combination.

### 5. Flit Format

![Flit format](images/section4_txn_layer_gen6/lecture21/FLIT_format.png)

- Flit = ECC (6 B) + CRC (8 B) + DLP (6 B) + TLPs (236 B).
- Each TLP is header (3 or 4 DW base, plus optional OHC DWs) followed by data. In the drawing the header DWs sit at the end of the TLP, next to the data.
- 1 DW = 4 bytes (Byte 0 to Byte 3). Each field is defined at bit level.
- Fields common to DW0: **Type, TC, OHC Presence, TS, Attr, Length**.

### 6. Type Field (DW0, Byte 0, 8 bits)

![Type field](images/section4_txn_layer_gen6/lecture21/FLIT_format_Type_field.png)

Each encoding selects a TLP type and fixes the header base size.

| Encoding | Description | Hdr base (DW) |
|---|---|---|
| 0000_0000b | NOP | 1 |
| 0000_0011b | Memory Read (32-bit) | 3 |
| 0010_0000b | Memory Read (64-bit) | 4 |
| 0100_0000b | Memory Write (32-bit) | 3 |
| 0110_0000b | Memory Write (64-bit) | 4 |
| 0000_0001b / 0010_0001b | Memory Read Lock (32 / 64-bit) | 3 / 4 |
| 0000_0010b / 0100_0010b | I/O Read / I/O Write | 3 |
| 0000_0100b / 0000_0101b | Config Read Type 0 / Type 1 | 3 |
| 0100_0100b / 0100_0101b | Config Write Type 0 / Type 1 | 3 |
| 0000_1010b / 0000_1011b | Completion / Completion Lock (no data) | 3 |
| 0100_1010b / 0100_1011b | Completion / Completion Lock (with data) | 3 |
| 0011_0rrrb | Message (no data) | 4 |
| 0111_0rrrb | Message (with data) | 4 |
| 0101_1011b / 0111_1011b | Deferrable Memory Write (32 / 64-bit) | 3 / 4 |
| 0100_1100b / 0110_1100b | AtomicOp Fetch and Add (32 / 64-bit) | 3 / 4 |
| 0100_1101b / 0110_1101b | AtomicOp Unconditional Swap (32 / 64-bit) | 3 / 4 |
| 0100_1110b / 0110_1110b | AtomicOp Compare and Swap (32 / 64-bit) | 3 / 4 |
| 1000_1101b | FM Local TLP Prefix | 1 |
| 1000_1110b / 1000_1111b | Vendor Defined Local 0 / 1 | 1 |

- The two encodings **0000_0000b** and **0000_0011b** mean something different in FM and NFM. In NFM, 0000_0000b is Memory Read.
- Primary types are memory, I/O, configuration and message. The rest (completions, atomics, and so on) support them.

### 7. TC (Traffic Class), 3 bits

![Traffic class](images/section4_txn_layer_gen6/lecture21/FLIT_format_Traffic_Class.png)

| Encoding | Meaning |
|---|---|
| 000b | TC0: best effort, general purpose I/O, default TC |
| 001b to 110b | TC1 to TC6 |
| 111b | TC7: differentiated traffic class (weighted round robin and/or priority) |

Analogy from the lecture: business class gets preference over economy class. A higher TC gets higher preference on the link, and TC is mapped to a VC as in Gen 5.

### 8. OHC Presence Field (5 bits)

![OHC field](images/section4_txn_layer_gen6/lecture21/FLIT_format_OHC_field.png)

![OHC encodings](images/section4_txn_layer_gen6/lecture21/FLIT_format_OHC_description.png)

| Encoding | Meaning |
|---|---|
| 0_0000b | No OHC present |
| x_xxx1b | OHC-A present (several sub-types) |
| x_xx1xb | OHC-B present |
| x_x1xxb | OHC-C present |
| 0_1xxxb | OHC-E1 present |
| 1_0xxxb | OHC-E2 present |
| 1_1xxxb | OHC-E4 present |

- The field is a set of bits, so several OHCs can be present at once (A, B, C and E).
- There is no OHC-D.
- Each OHC is one more DW (E2 adds 2, E4 adds 4) appended after the base header DWs.
- Presence is signalled by this field in the header. The lecture says "writing to registers", which is not accurate.

### 9. OHC-A (A1 to A5)

Which OHC-A sub-type a TLP uses depends on its type (the table below is from the slide):

| OHC | Required for | Fields |
|---|---|---|
| **A1** | Memory requests with explicit byte enables and/or PASID. Translation requests, address-routed messages and route-to-root-complex messages with PASID | Byte enables, PV/PASID, PMR/ER, NW |
| **A2** | I/O requests | Byte enables |
| **A3** | Configuration requests | Byte enables, DSV/destination segment |
| **A4** | ID-routed messages needing a destination segment and/or PASID | PV/PASID, PMR, DSV/destination segment |
| **A5** | Unsuccessful completions, completions with lower address[1:0] not 00b, completions needing a destination segment | DSV/destination segment, completer segment, completion status, lower address |

Rules:

- OHC-A is optional for most types. For example, a memory request without A1 takes default values.
- A1 and A5 do not appear together (a TLP has one OHC-A sub-type).
- Some messages and some atomics can also use A1.
- With a 3 DW base, the OHC-A is **DW3**.

**OHC-A1** (memory requests)

![OHC-A1](images/section4_txn_layer_gen6/lecture21/FLIT_format_OHC_A1.png)

| Field | Meaning |
|---|---|
| First / Last Byte Enable | Which bytes of first and last DW are valid |
| PASID | Process Address Space ID |
| PV | PASID Valid. PASID counts only when this is 1 |
| PMR | Privileged Mode Requested |
| ER | Execute Requested |
| NW | No Write |

PASID, PMR and ER are used to communicate with the CPU side. For ordinary use the main fields are first and last byte enable.

**OHC-A2** (I/O requests)

![OHC-A2](images/section4_txn_layer_gen6/lecture21/FLIT_format_OHC_A2.png)

Only first and last byte enable. Everything else in DW3 is reserved.

**OHC-A3** (configuration requests)

![OHC-A3](images/section4_txn_layer_gen6/lecture21/FLIT_format_OHC_A3.png)

First/last byte enable, **destination segment** and **DSV** (Destination Segment Valid). The segment is used only when DSV = 1.

**OHC-A4** (ID-routed messages)

![OHC-A4](images/section4_txn_layer_gen6/lecture21/FLIT_format_OHC_A4.png)

PASID (split into [15:8], [19:16], [7:0]), PV, PMR, DSV and destination segment.

**OHC-A5** (completions)

![OHC-A5](images/section4_txn_layer_gen6/lecture21/FLIT_format_OHC_A5.png)

Destination segment, **completer segment**, DSV, **LA** (lower address) and **completion status** (success, unsupported request, and so on).

### 10. OHC-B and OHC-C

![OHC-B and OHC-C](images/section4_txn_layer_gen6/lecture21/FLIT_format_OHC_B_and_C.png)

**OHC-B** (extra processing information)

| Field | Meaning |
|---|---|
| Steering Tag [15:8], [7:0] | Steering tag, in addition to the normal tag |
| PH | Processing Hints |
| HV | Hints Valid (PH / steering tag are used only if 1) |
| AMA | ATS Memory Attributes |
| AV | AMA Valid (AMA is used only if 1) |

Processing hint example from the lecture: a device such as a mouse only writes to and reads from a host memory location and starts nothing else. That access pattern is passed to the CPU as a hint.

**OHC-C** (encrypted traffic, IDE: Integrity and Data Encryption, new in Gen 6)

| Field | Meaning |
|---|---|
| Requester Segment | Segment of the requester |
| PR Sent Counter | Count of packets sent |
| Stream ID / Sub-Stream | Identify the IDE stream |
| K | Key (toggles to change keys) |
| T | Trusted Execution Environment |

Use OHC-C when sending an encrypted packet that the receiver will decrypt.

### 11. OHC-E (vendor-defined messages)

![OHC-E](images/section4_txn_layer_gen6/lecture21/FLIT_format_OHC_E.png)

| OHC | Extra DWs | Layout |
|---|---|---|
| E1 | 1 (DW3) | EE DW, EE Prefix, Vendor Defined |
| E2 | 2 (DW3, DW4) | same, repeated |
| E4 | 4 (DW3 to DW6) | same, repeated |

OHC-E carries what NFM sent as end-to-end prefixes. It is an OHC, not a prefix.

### 12. Maximum Header Size

Several OHCs can be combined. Example: 4 DW base + A (1) + B (1) + C (1) + E4 (4) = **11 DW**.

### 13. Length Field (10 bits)

![Length field](images/section4_txn_layer_gen6/lecture21/FLIT_format_len_field.png)

| Encoding | Transfer length |
|---|---|
| 00_0000_0001b | 1 DW |
| ... | ... |
| 11_1111_1111b | 1023 DW |
| 00_0000_0000b | 1024 DW |

- The field counts DWs of data payload, so up to 1024 DW (4096 B).
- The lecture says the TLP is capped at 236 B. The slide on flits says a TLP **can span multiple flits**, so a large payload is split across flits. The 236 B is the room in a single flit.

### 14. Attr Field

![Attr field](images/section4_txn_layer_gen6/lecture21/FLIT_format_Attr_field.png)

| Bit | Meaning |
|---|---|
| Attr[0] | No Snoop |
| Attr[1] | Relaxed Ordering |
| Attr[2] | ID-based Ordering |

### 15. TS (Trailer Size) Field

![Trailer size field](images/section4_txn_layer_gen6/lecture21/FLIT_format_Trailer_Size_field.png)

| Encoding | Description |
|---|---|
| 000b | No trailer |
| 001b | 1 DW trailer with **ECRC** (end-to-end CRC) |
| 010b to 100b | 1 DW trailer, content reserved |
| 101b | 1 DW trailer. If OHC-C marks an IDE TLP, it holds the IDE MAC. Otherwise reserved |
| 110b | 4 DW trailer. For an IDE TLP: IDE MAC and PCRC. Otherwise reserved |
| 111b | 5 DW trailer, content reserved |

The lecture covered only 001b (ECRC). The other encodings are from the slide.

---

> Transcript fixes: "RSA, Read Solomon" is Reed-Solomon FEC. "Orthogonal header count" is Orthogonal Header Content. "Integrated device encryption" is IDE (Integrity and Data Encryption). "AA valid" is AMA Valid (AV). "Completed segment" is completer segment. "Prefix" for OHC-E is an OHC, not a prefix. "ncrc is the TLP trailer" is ECRC in the TLP trailer. OHC presence is a header field, not a register write.

---

## Lecture 22: Non-Flit Mode vs Flit Mode TLP Differences (Gen 5 vs Gen 6)

This lecture compares each request type side by side: NFM (non-flit mode, Gen 5 and earlier) against FM (flit mode, Gen 6).

### 1. Memory Request

![Memory request NFM vs FM](images/section4_txn_layer_gen6/lecture22/FLIT_format_memory_Request.png)

| Item | NFM (Gen 5) | FM (Gen 6) |
|---|---|---|
| LN (Lightweight Notification), the R bit in DW0 | Present | **Deprecated** |
| First / Last Byte Enable | DW1 | Moved to **OHC-A1** (DW3) |
| AT (address translation) | End of DW2 (with Res/PH) | Moved to a new location in **DW2** |
| PH / TH (processing hints) | PH in DW2, TH in DW0 | Moved to **OHC-B** |
| EP (error poisoned) | DW0 | Moved to **DW1** |
| TD (TLP digest) | DW0 | Merged into the **TLP trailer** (TS field) |
| Tag | 10 bits (Tag[9], Tag[8] in DW0, Tag[7:0] in DW1) | **14 bits**. Tag size is enabled through config space |

Byte-enable rules:

- To use byte enables in FM you need **OHC-A1**.
- A memory read received **without OHC-A1** is treated as having all byte enables = 1111b.
- Any memory access that is not DW aligned must use OHC-A1.
- OHC-A1 can be combined with other OHCs (for example OHC-C).

### 2. I/O Request

![I/O request NFM vs FM](images/section4_txn_layer_gen6/lecture22/FLIT_format_IO_Request.png)

- Last and first byte enable move from DW1 to a separate DW3 (**OHC-A2**), required for all I/O requests.
- DW1 is freed, so the tag is extended and EP moves into DW1.

### 3. Configuration Request

![Configuration request NFM vs FM](images/section4_txn_layer_gen6/lecture22/FLIT_format_Configuration_Requestion.png)

- Last and first byte enable move to DW3 (**OHC-A3**), required for all configuration requests.
- The tag is extended and EP moves into DW1.
- OHC-A3 adds **Destination Segment** and **DSV** (Destination Segment Valid).
- Destination BDF/ARI and Register Number stay in DW2.

### 4. Message Request

![Message request NFM vs FM](images/section4_txn_layer_gen6/lecture22/FLIT_mode_Message_Request.png)

- Most header content is the same as NFM. **OHC-E1, E2 and E4** can be added to carry vendor-defined content.
- The **tag is removed** in FM (reserved bits in DW1). A message is a posted request, and the tag is only used to steer completions.
- Most PCI-SIG defined messages have no OHC. Some may have OHC-A1 and others OHC-A4.
- DW2 and DW3 (bytes 8 to 15) vary with the Message Code field.

### 5. Completion

![Completion NFM vs FM](images/section4_txn_layer_gen6/lecture22/FLIT_mode_Completion.png)

- **BCM** (Byte Count Modified) is not supported in FM.
- In NFM the completion status and byte count are in DW1. In FM the completion status and lower address move into a new DW (**OHC-A5**).
- OHC-A5 holds: Completion Status, **LA** (lower address), DSV, Completer Segment and Destination Segment.
- Tag moves into DW1 with EP.

---

> Transcript fixes: "Oasis" and "OCB" are OHC-A1 and OHC-B. "Fleet / flight / split mode" is flit mode. "Oversee, overseas, over g e" is OHC or OHC-E. "KFI / CFC" is OHC-A5. "TLB digest / trailer" is TLP digest / TLP trailer. "PCI gen six" is PCIe Gen 6. The lecture says the tag is "seven bits" plus two more; the slide shows 10 bits (Tag[9:0]) in NFM. "Without" in the byte-enable sentence is "without OHC-A1". The memory request tag table row and the message "no tag" point come from the slides.

---

## Lecture 23: Flit Packing and Unpacking

### 1. Types of Flits

![Types of flits](images/section4_txn_layer_gen6/lecture23/types_of_FLITs.png)

| Flit type | TLP portion | DLP portion | When it is sent |
|---|---|---|---|
| **Idle flit** | All zeros | Sequence number 0 | Just before entering L0 (from config.idle and recovery.idle). In non-flit mode, logical idles are sent here. Flit mode sends idle flits instead |
| **NOP flit** | All zeros | Can be non-zero | Filler when there is no TLP to send |
| **Payload flit** | Non-zero (carries TLPs) | Non-zero sequence number | Normal traffic |

> The lecture says an idle flit has an all-zero TLP portion with a non-zero DLP. The slide says the idle flit's DLP has **sequence number 0**. The NOP flit is the one whose DLP can be non-zero.

### 2. Flit Packing

![Flit packing](images/section4_txn_layer_gen6/lecture23/FLIT_Packing.png)

The TLPs (header + data) from the transaction layer are packed in order into flits. Example: TLP1, TLP2, TLP3, a large TLP4, then TLP5 and TLP6.

- Payload flit 1: TLP1, TLP2, TLP3 and the first part of TLP4.
- Payload flits 2 and 3: the middle of TLP4.
- Payload flit 4: the end of TLP4, then TLP5, TLP6 and **NOP TLPs** as filler.
- Every flit ends with the DLP (green), CRC (yellow) and ECC (blue) bytes.

### 3. NOP TLPs and the Packing Rules

![Flit packing with NOP TLPs](images/section4_txn_layer_gen6/lecture23/FLIT_packing_NOP_TLPs.png)

- A **NOP TLP** is 4 bytes (1 DW), all zeros. NOPs must continue to a **16-byte (4 DW) boundary**.
- It is legal to **begin a flit with NOP TLPs**.
- There cannot be more than **8 valid TLPs, including a partial TLP, in each flit half**. If a half would have more, NOP TLPs fill the rest and the extra TLPs go to the other half.
- **Flit marker:** the DLP carries a flit marker. `01b` means the **last TLP of this flit is nullified** (invalid), and the receiver discards it. In the slide TLP3 in payload flit 1 is nullified.

### 4. Packing Example on 16 Lanes

![Flit packing example](images/section4_txn_layer_gen6/lecture23/FLIT_Packing_example.png)

- 16 lanes carry 16 bytes per row (T0 to T15), so one flit is 16 rows x 16 B = **256 B**.
- TLP1 to TLP8 fill the first half. The remaining space in that half (T6, T7) is **NOP**.
- TLP9 to TLP16 fill the second half. Again NOP fills the rest (T14).
- The last bytes are the DLP (6 B), CRC (8 B) and ECC (6 B).

### 5. Flit Layout on 16 Lanes

![Flit usage on 16 lanes](images/section4_txn_layer_gen6/lecture23/FLIT_usage_16_lanes.png)

| Bytes | Content |
|---|---|
| 0 to 235 | TLP traffic (236 B) |
| 236 to 239 | DLP 0 to 3 |
| 240 to 241 | DLP 4 and 5 (6 B of DLP total) |
| next 8 B | CRC 0 to 7 |
| last 6 B | ECC (FEC) |

Each byte goes on one lane. The lecture says "six bits of ECC", which is six **bytes**.

### 6. Unpacking: Receiver Finding TLP Boundaries

![RX finding TLP boundaries](images/section4_txn_layer_gen6/lecture23/RX_finding_TLP_boundaries_from_FLITs_that_it_received.png)

**Capacity:** 236 B = 59 DW (59 x 4 = 236).

**Example:** TLP4 is 202 DW and cannot fit in one flit, so it is split.

| Flit | Content |
|---|---|
| NOP flit | NOP TLPs |
| Payload flit 1 | TLP1 (3 DW) + TLP2 (3 DW) + TLP3 (10 DW) + DW 1 to 43 of TLP4 |
| Payload flit 2 | DW 44 to 102 of TLP4 (59 DW) |
| NOP flit | NOP TLPs |
| Payload flit 3 | DW 103 to 161 of TLP4 (59 DW) |
| Payload flit 4 | DW 162 to 202 of TLP4 (41 DW) + TLP5 (3 DW) + TLP6 (12 DW) + TLP7 (5 DW) + NOP |

Checks: 3 + 3 + 10 + 43 = 59. 43 + 59 + 59 + 41 = 202 DW.

> The last flit on the slide totals 61 DW (41 + 3 + 12 + 5), more than 59 DW. The slide's TLP5 to TLP7 sizes do not add up with the 59 DW capacity, so treat them as illustrative.

**Receiver procedure:**

1. If a flit begins with a NOP TLP, the NOP runs for 16 bytes. The receiver **skips those 16 bytes** and looks for a valid TLP after them.
2. For a valid TLP the receiver must know whether there is a prefix, the TLP size and which OHCs are part of it.
3. Once the first TLP is identified, the receiver reads its header to get the size and the presence of prefixes and OHCs. It then fetches sequential bytes from the flit up to the calculated end of that TLP.
4. It repeats this for the remaining TLPs to find each start and end boundary.

---

> Transcript fixes: "Fleet / split" is flit. "TLB" and "Clb" are TLP. "DLP" is used loosely for TLP in several places ("no more than eight valid DLP"). The lecture means valid TLPs. "Orac / RCS / xorex" is the receiver (Rx). "DWT" is DW. "Six bits of ECC" is six bytes. "Knop / Nope" is NOP. "Tailpiece" is TLP. The idle-flit description follows the slide (sequence number 0), not the lecture.

**Next:** (Section 4 continues; the transcript does not name the next topic.)
