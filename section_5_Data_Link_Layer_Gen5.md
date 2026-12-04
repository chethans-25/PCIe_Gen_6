# Section 5: Data Link Layer (Gen 5)

## Lecture 24: Data Link Layer, Ack/Nak Protocol and Replay

### 1. Where the Data Link Layer Sits

![PCIe device layer details, Gen 5 non-flit mode](images/section5_DLL_gen5/PCIe_device_layer_details_gen5_NFM.png)

The **data link layer (DLL)** sits between the transaction layer and the physical layer. In Gen 5 (non-flit mode, NFM) it does two jobs:

1. It wraps each TLP with a **sequence number** and an **LCRC** (link CRC), and keeps a copy in the **retry buffer**.
2. It creates and consumes its own packets, the **DLLPs** (data link layer packets).

### 2. Data Link Layer Packets (DLLPs)

![DLLPs between two devices](images/section5_DLL_gen5/DLL_packets.png)

- A DLLP is created in the data link layer. A **16-bit CRC** is added to it.
- The physical layer adds **SDP** (start of data link layer packet) in front and **END** behind, and sends it on the link.
- The link partner's physical layer recognises SDP and END and strips them. The data link layer checks the CRC and, if it is good, recovers the DLLP.

DLLP types:

| DLLP | Purpose |
|---|---|
| Ack / Nak | Acknowledge or reject received TLPs |
| Flow control | Exchange FC credits (header and data) |
| Data link feature | Exchange link feature support bits |
| Power management | Power state messages |
| Vendor specific | Vendor defined |

![DLLP formats](images/section5_DLL_gen5/DLL_packet_format.png)

Each DLLP is 8 bytes on the link (SDP, 4 bytes of DLLP content, 2 bytes CRC, END). The **Ack/Nak DLLP** carries an Ack/Nak type bit and a **12-bit sequence number**, followed by the 16-bit CRC.

> The TLP gets a 32-bit LCRC. A DLLP gets a 16-bit CRC. Do not mix them up.

### 3. Basic Operation (4 Steps)

| Step | What happens | Image |
|---|---|---|
| 1 | A TLP arrives from the transaction layer. The data link layer adds a **sequence number** and **LCRC** | ![Step 1](images/section5_DLL_gen5/basic_operation_step1.png) |
| 2 | A **copy** of the TLP is stored in the retry (replay) buffer until the receiver acknowledges safe arrival | ![Step 2](images/section5_DLL_gen5/basic_operation_step2.png) |
| 3 | The TLP is forwarded to the physical layer for transmission | ![Step 3](images/section5_DLL_gen5/basic_operation_step3.png) |
| 4 | Later an **Ack** or **Nak** arrives with a sequence number equal to or higher than the stored one. On Ack the TLP is **purged** from the buffer. On Nak it may need to be **sent again** | ![Step 4](images/section5_DLL_gen5/basic_operation_step4.png) |

### 4. Replay Mechanism

![Replay mechanism](images/section5_DLL_gen5/DLL_replay_mechanism.png)

- A copy of every outgoing TLP stays in the **retry buffer** until the link partner acknowledges it.
- Incoming TLPs are checked, and an Ack or Nak DLLP is generated for them.
- On a Nak (or a replay timeout) the TLPs are read back from the retry buffer and sent again.

### 5. Elements of the Ack/Nak Protocol

![Elements of the Ack/Nak protocol](images/section5_DLL_gen5/elements_of_Ack_Nak_protocol.png)

**Transmitter (Device A)**

| Element | Role |
|---|---|
| **NEXT_TRANSMIT_SEQ (NTS)** | Sequence number for the next TLP. Incremented after each assignment |
| **Retry buffer** | Holds TLP copies until acknowledged |
| **LCRC generator** | Adds the 32-bit link CRC |
| **ACKD_SEQ (AS)** | Sequence number of the last acknowledged TLP |
| **REPLAY_TIMER** | Detects missing Ack/Nak |
| **REPLAY_NUM** | Counts replays |
| CRC check of incoming DLLP | Discards corrupt Ack/Nak DLLPs |

**Receiver (Device B)**

| Element | Role |
|---|---|
| LCRC check | Finds corrupted TLPs |
| **NEXT_RCV_SEQ (NRS)** | Sequence number expected next |
| **NAK_SCHEDULED** | Flag set when a Nak has been sent |
| **Ack/Nak latency timer** | Triggers Ack DLLPs |
| **Ack/Nak generator** | Builds the Ack or Nak DLLP |

Sequence numbers are **12 bits**, so they run 0 to 4095 and then roll over to 0.

### 6. Step-by-Step Flow

**Transmitter side**

![TLPs arrive at the link layer](images/section5_DLL_gen5/TLPs_arrive_at_Link_Layer.png)

1. A TLP arrives from the transaction layer.

![Sequence number assigned](images/section5_DLL_gen5/Sequence_Number_Assigned.png)

2. It is assigned a sequence number. NTS is incremented.

![Link CRC generator](images/section5_DLL_gen5/Link_CRC_generator.png)

3. The **LCRC** is generated and appended.

![LCRC stored in the retry buffer](images/section5_DLL_gen5/Link_CRC_stored_in_Retry_Buffer.png)

4. A copy goes into the retry buffer. The TLP is transmitted with SDP (STP) at the front and END at the back.

![Transmitter replay timer basics](images/section5_DLL_gen5/Transmitter_Replay_Timer_Basics.png)

5. The **replay timer** starts when the last symbol of the TLP is sent, if it is not already running.

**Receiver side**

![Link CRC check at Rx](images/section5_DLL_gen5/Link_CRC_check_at_Rx_side.png)

6. The receiver checks the LCRC.

![Link check fails at Rx](images/section5_DLL_gen5/Link_Check_fails_at_Rx.png)

   - **CRC fails:** the TLP is discarded. If NAK_SCHEDULED is clear, the receiver sets it and sends a **Nak**. NRS is **not** incremented. The Nak carries NRS - 1 (the last good TLP).

![Link OK, check sequence number](images/section5_DLL_gen5/Link_OK_Check_Sequence_Number.png)

   - **CRC passes:** the receiver compares the sequence number with NRS.

![Sequence number check](images/section5_DLL_gen5/Sequence_Number_Check.png)

### 7. The Three Sequence Number Cases

| Case | Meaning | Receiver action |
|---|---|---|
| **Seq = NRS** | Expected, good TLP | Pass TLP up to the transaction layer, increment NRS, clear NAK_SCHEDULED, Ack with NRS - 1 |
| **Seq < NRS** | **Duplicate** TLP (already acknowledged) | Discard it, **schedule an Ack** |
| **Seq > NRS** | **Lost** TLP(s) (a gap) | Discard it, send a **Nak** (if NAK_SCHEDULED is clear, set it) |

![Sequence number = NRS](images/section5_DLL_gen5/Sequence_number_equals_Next_Receive_Sequence.png)

**Seq = NRS.** Example: NRS = 6 and TLP 6 arrives. It is good.

![Sequence number less than NRS](images/section5_DLL_gen5/Sequence_Number_less_than_NRS.png)

**Seq < NRS.** Example: NRS = 7 and TLP 6 arrives again. Six was already acknowledged, so this is a duplicate. It is dropped and an Ack is still sent.

![Sequence number greater than NRS](images/section5_DLL_gen5/Sequence_Number_greater_than_NRS.png)

**Seq > NRS.** Example: NRS = 7 and TLP 10 arrives. TLPs 7 to 9 are missing, so the receiver sends a Nak and the transmitter replays.

![NAK_SCHEDULED flag](images/section5_DLL_gen5/NAK_SCHEDULED_flag.png)

**NAK_SCHEDULED:** once a Nak is sent, the receiver discards later TLPs until it sees the expected sequence number. This avoids sending a Nak for every out-of-order TLP that follows. The flag clears when the expected TLP arrives in good order.

### 8. Ack/Nak Generator and Latency Timer

![Ack/Nak generator](images/section5_DLL_gen5/AckNak_Generator.png)

- The generator sends **NRS - 1** (the sequence number of the last good TLP) as the Ack or Nak value.
- One Ack can acknowledge **several TLPs** at once, because it means "everything up to this number is good".
- The Ack/Nak DLLP has the type (Ack or Nak), a 12-bit sequence number and the 16-bit CRC.

![Ack/Nak latency timer](images/section5_DLL_gen5/AckNak_Latency_Timer.png)

- The **Ack/Nak latency timer** limits how long the receiver may wait before sending an Ack. Its value depends on link width and other factors.
- When the timer expires, an Ack DLLP is sent. Sending an Ack/Nak DLLP reloads the timer.

### 9. Transmitter Handling of Ack/Nak DLLPs

![Transmitter checks incoming DLLPs](images/section5_DLL_gen5/Transmitter_checks_Incoming_DLLPs.png)

The transmitter first checks the DLLP CRC.

![If DLLP CRC check fails](images/section5_DLL_gen5/If_DLLP_CRC_Check_Fails.png)

- **CRC fails:** discard the DLLP. The replay timer keeps running and may time out.

![Acknowledges sequence number](images/section5_DLL_gen5/If_CRC_Check_Passes_Acknowledges_Sequence_number.png)

- **CRC passes:** compare the sequence number with ACKD_SEQ (AS).
  - A new, higher number is **forward progress**. AS is updated and the TLPs with equal or lower sequence numbers are **purged** from the retry buffer. The replay timer and REPLAY_NUM are reset.

![Replay caused by Nak DLLP](images/section5_DLL_gen5/Replay_caused_by_Nak_DLLP.png)

  - If it is a **Nak**, the transmitter purges the acknowledged TLPs and **replays** all the remaining TLPs in the retry buffer. New TLPs from the transaction layer are **blocked** until the replay finishes.

### 10. Replay Timer and Replay Number

![When the replay timer expires](images/section5_DLL_gen5/when_transmitter_replay_timer_expires.png)

- The replay timer starts when the last symbol of a TLP is sent (if not already running).
- Each good Ack/Nak that shows progress **reloads** it.
- If it **expires**, everything in the retry buffer is replayed and incoming TLPs are blocked until the replay completes.

![Replay number counter](images/section5_DLL_gen5/Replay_number_counter.png)

- **REPLAY_NUM** counts replays. It increments each time a replay starts without progress, and is reset when progress is made.
- The lecture says that after **four** failed replays the failure is logged as a DLLP error. The PCIe spec says that when REPLAY_NUM rolls over (the fourth replay, 3 to 0), the DLL asks the physical layer to **retrain the link** (Recovery). Check the spec if you need the exact rule.

### 11. One More Transmitter Check: NTS - AS

![One more transmitter Ack/Nak check](images/section5_DLL_gen5/one_more_transmitter_Ack_Nak_Check.png)

- The transmitter checks that **NTS - AS < 2048**. If NTS - AS is **2048 or more**, it blocks TLPs and reports a **DLL protocol error**.
- 2048 is half of the 12-bit sequence space (4096). Keeping the outstanding window below half lets the receiver tell new TLPs from duplicates.
- The check is very unlikely to fail, because only a few TLPs are in flight at any time.

### 12. Worked Examples

**Ack example**

![Ack example](images/section5_DLL_gen5/Ack_example.png)

- Device B has received good TLPs up to 5, so NRS = 6.
- B sends an **Ack for 5** (NRS - 1).
- Device A purges TLPs 3, 4, 5 from its replay buffer and keeps 6 and 7 (still in flight). NTS = 8.

**Ack with sequence number rollover**

![Ack with sequence number rollover](images/section5_DLL_gen5/Ack_with_Sequence_Number_Rollover.png)

- Sequence numbers run ... 4094, 4095, 0, 1, 2 (rolling over from 4095 to 0).
- Device B has received good TLPs up to 1, so NRS = 2 and the Ack value is NRS - 1 = **1**.
- Device A purges 4094, 4095, 0 and 1 and keeps 2.

**Nak example**

![Nak example](images/section5_DLL_gen5/Nak_Example.png)

- TLP 4094 is good. TLP 4095 fails the LCRC check, so B sets **NAK_SCHEDULED = 1**. NRS stays at 4095.
- TLP 0 then arrives out of sequence and is discarded.
- B sends a **Nak for 4094** (NRS - 1).
- Device A purges up to 4094 and **replays 4095, 0, 1, 2**.

**Failed Ack (lost Ack DLLP)**

![Failed Ack](images/section5_DLL_gen5/Failed_ACK.png)

- TLPs 0, 1, 2 are good at B.
- The Ack for 0 fails its CRC at A and is discarded. The next Ack for 1 is also lost.
- When the **Ack for 2** arrives, A learns everything up to 2 was received and purges all of 4094, 4095, 0, 1, 2. One Ack covers the earlier ones.

**Lost or corrupt TLP**

![Lost or corrupt TLP](images/section5_DLL_gen5/Lost_or_corrupt_TLP.png)

- B has received 4094, 4095 and 0, then TLP 2 arrives instead of 1 (out of sequence).
- B sets NAK_SCHEDULED = 1, keeps NRS unchanged and sends a **Nak for 0**.
- A purges up to 0 and replays 1 and 2.

**Lost or corrupt Nak**

![Lost or corrupt Nak](images/section5_DLL_gen5/Lost_or_corrupt_Nak.png)

- TLP 1 fails its LCRC at B and TLP 2 is out of sequence, so B schedules a Nak.
- The **Nak itself fails the CRC** at A and is discarded.
- A hears nothing, so the **replay timer expires**. A replays everything in the buffer (4094, 4095, 0, 1, 2).

### 13. Costs of Ack/Nak

![Ack/Nak impact](images/section5_DLL_gen5/Ack_Nak_impact.png)

**Hardware cost**

- Transmitter: retry buffer storage, replay timer logic, NTS and AS counters, CRC generation.
- Receiver: TLP buffers, Ack/Nak latency timer, NRS counter, CRC checking logic.
- A larger buffer costs area and power.

**Performance cost**

- Fixed overhead of a **32-bit LCRC** on every TLP (this one is required).
- When a replay is needed, it uses bandwidth and adds latency.

---

> Transcript fixes: "DLP" for a data link layer packet is DLLP (the "DLP" in Gen 6 flit mode is a different thing, the Data Link Payload). "TLB" and "TCP" are TLP. "Retrieve / retry buffer" is the retry (replay) buffer. "Sagnac", "SDK nack", "Nag" and "Nak/Naked" are Ack/Nak. "NS - 1" is NRS - 1. "Schedule bit" is NAK_SCHEDULED. "Device be / DBS B" is Device B. "NTSC" is NTS. "Acknowledge sequence" is ACKD_SEQ (AS). "Yelp" is TLP. Sequence number 4095 is written "four zero nine five". The lecture's "SDP and end" are the physical layer framing symbols (SDP for DLLPs, STP for TLPs, END for both). The replay-after-four-times behaviour is described in the lecture as a "DLP error"; the spec says the link is retrained (flagged in section 10). The lecture's description of the latency timer is garbled; section 8 follows the slide.

**Next:** the Gen 6 data link layer (flit mode).
