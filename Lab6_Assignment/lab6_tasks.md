# Lab 6: NTN Initial Access and RRC Connection Setup (Student Guide)

## 1. Lab Objectives

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when `RRCSetupComplete` and `RRC_CONNECTED` are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

| File | Purpose |
|---|---|
| `Lab6-NTN-ue.log` | Observe initial synchronization, SIB19, satellite delay, Doppler, Random Access, and the RRC state. |
| `Lab6-NTN-gnb.log` | Cross-check the gNB, LEO channel model, and RFsimulator state when necessary. |
| `Lab6-NTN-macnr.pcap` | Use Wireshark to inspect MIB, SIB1, SIB19, RAR, and RRC messages. |

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

1. The OAI gNB and NR UE have been built.
2. All commands below are executed from the `openairinterface5g` root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.
## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

```bash
cd openairinterface5g
mkdir -p lab6-artifacts
```

Use three terminals and start the components in this order:

```text
Terminal A: gNB
Terminal B: T-tracer recorder
Terminal C: NR UE
```

### 4.2 Terminal A: Start the NTN gNB

From the `openairinterface5g` root directory, run:

```bash
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log
```

When the following message appears, leave this terminal running and continue to the next step:

```text
T tracer: waiting for connection on 0.0.0.0:2021
```

<p align="center">
  <img src="images/step-gnb-tracer-waiting.png" alt="gNB terminal waiting for the T-tracer recorder connection on port 2021" width="900">
  <br>
  <em>Figure 1. The gNB started and waits for the T-tracer recorder on port 2021.</em>
</p>

### 4.3 Terminal B: Start the T-tracer recorder

Open another terminal, enter the `openairinterface5g` root directory, and run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```

<p align="center">
  <img src="images/step-tracer-recorder-start.png" alt="T-tracer recorder connected and listening for gNB trace messages" width="900">
  <br>
  <em>Figure 2. The T-tracer recorder starts and connects to the gNB, enabling MAC-NR capture.</em>
</p>

After the recorder connects, the gNB will continue starting. Wait until Terminal A displays:

```text
Running as server waiting opposite rfsimulators to connect
```

<p align="center">
  <img src="images/step-rfsim-server-running.png" alt="gNB terminal running as an RFsimulator server waiting for the UE" width="900">
  <br>
  <em>Figure 3. The gNB RFsimulator server is running and waiting for the NR UE to connect.</em>
</p>

### 4.4 Terminal C: Start the NTN NR UE

In a third terminal, enter the `openairinterface5g` root directory and run:

```bash
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 \
  -C 2488400000 \
  --CO -873500000 \
  -r 25 \
  --numerology 0 \
  --ssb 60 \
  --rfsim \
  --rfsimulator.[0].serveraddr 127.0.0.1 \
  --rfsimulator.[0].prop_delay 20 \
  --rfsimulator.[0].options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

<p align="center">
  <img src="images/step-ue-start.png" alt="NR UE terminal loading the SAT_LEO_TRANS channel and connecting to the RFsimulator" width="900">
  <br>
  <em>Figure 4. The NR UE loaded the LEO channel model and connected to the gNB RFsimulator.</em>
</p>

> **Note:** On my OAI build, the `--rfsimulator.[0].*` options were rejected as `unknown option`, so I ran the UE with `--rfsimulator.serveraddr 127.0.0.1 --rfsimulator.prop_delay 20 --rfsimulator.options chanmod` instead. Everything else was the same.

Do not omit `prop_delay` or `chanmod`. The UE must load the LEO channel model that matches the gNB so that it can decode the PBCH under the simulated delay and Doppler conditions.

### 4.5 Confirm the RRC Setup result

Run the following command in a fourth terminal, or after stopping the UE:

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

At minimum, you must find the following evidence:

```text
Initial sync successful
Found SIB19
4-Step RA procedure succeeded
Received NR_RRCSetup
State = NR_RRC_CONNECTED
Generating RRCSetupComplete
```

<p align="center">
  <img src="images/step-rrc-success-grep.png" alt="UE log grep results showing SIB19, Random Access success, RRCSetup, and RRC_CONNECTED" width="900">
  <br>
  <em>Figure 5. The UE log confirms SIB19 reception, successful Random Access, RRCSetup, and transition to RRC_CONNECTED.</em>
</p>

### 4.6 Stop the components

When data collection is complete, press `Ctrl+C` in each terminal in this order:

1. NR UE
2. T-tracer recorder
3. gNB

### 4.7 Convert the T-tracer raw file to PCAP

From the `openairinterface5g` root directory, run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
```

Check the generated files:

```bash
ls -lh lab6-artifacts/Lab6-NTN*
```

At minimum, the following files should exist:

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN.raw
Lab6-NTN-macnr.pcap
```

<p align="center">
  <img src="images/step-generated-artifacts.png" alt="Lab 6 output directory containing the gNB log, UE log, raw trace, and MAC-NR PCAP" width="900">
  <br>
  <em>Figure 6. Data collection produced the two logs, raw T-tracer file, and Wireshark MAC-NR PCAP.</em>
</p>

## 5. Submission Format

Use the log and PCAP files generated by your own experiment for every step. Each screenshot must show enough context to identify the relevant log line, Wireshark frame, or expanded field. Add a brief explanation below each screenshot. You do not need to draw boxes or arrows on the screenshots.

## 6. Task 1: LEO Channel and Initial Synchronization — 15 points

This task uses the UE log to confirm that the UE loaded the LEO satellite channel model and completed initial synchronization in the presence of delay and Doppler shift. These are internal RFsimulator and UE PHY states and cannot be proven using only the MAC-NR PCAP.

### Step 1: Find the LEO channel and synchronization evidence

From the `openairinterface5g` root directory, run:

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

Your screenshot must include:

- `SAT_LEO_TRANS`
- Satellite orbit height
- `propagation delay`
- The first `Downlink delay` and `Doppler shift SAT->UE`
- `Initial sync successful` and the PCI

<p align="center">
  <img src="images/task1-leo-channel-sync.png" alt="UE log showing the SAT_LEO_TRANS channel model, propagation and downlink delay, Doppler shift, and successful initial synchronization" width="900">
  <br>
  <em>Figure 7. The UE loaded the LEO channel model, observed downlink delay and Doppler, and synchronized with PCI 0.</em>
</p>

Record the values from your log:

```text
Satellite orbit height = 600.000000 km
Configured propagation delay = 20.000000 ms
Observed downlink delay = 18.885125 ms
Observed DL Doppler shift = 57.341459 kHz
PCI = 0
```

Submit the screenshot and briefly answer:

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?

   `propagation delay = 20 ms` is the fixed delay buffer configured in the RFsimulator. The `Downlink delay = 18.885125 ms` is the real satellite-to-UE delay calculated from the LEO orbit geometry at that moment. They differ because the satellite is moving, so the actual delay keeps changing; in my log it drops from 18.89 ms to about 16.9 ms as the satellite gets closer.

2. Which line proves that the UE successfully found and synchronized with the cell?

   The line `Initial sync successful, PCI: 0` proves successful cell synchronization. In my UE log it first appears on line `99` (PCI 0).

Scoring: complete log screenshot, 3 points; five correct values, 5 points; two reasonable explanations, 7 points.

## 7. Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Open your `Lab6-NTN-macnr.pcap` in Wireshark and enter this display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

Select one MIB packet and one SIB1 packet. Expand the following fields:

```text
MIB:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-BCH-Message
→ mib

SIB1:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformationBlockType1
```

<p align="center">
  <img src="images/task2-mib-wireshark.png" alt="Wireshark MIB packet with the MAC-NR BCCH PDU and mib hierarchy expanded" width="900">
  <br>
  <em>Figure 8. MIB is shown in frame 7 on the BCCH-BCH transport channel.</em>
</p>

<p align="center">
  <img src="images/task2-sib1-wireshark.png" alt="Wireshark SIB1 packet with trackingAreaCode 40960 expanded" width="900">
  <br>
  <em>Figure 9. SIB1 is shown in frame 8 on the BCCH-DL-SCH transport channel.</em>
</p>

Submit one screenshot for MIB and one for SIB1, then record:

```text
MIB frame number = 7
MIB transport channel = BCCH-BCH
SIB1 frame number = 8
SIB1 transport channel = BCCH-DL-SCH
SIB1 trackingAreaCode = 40960
```

Briefly answer below the screenshots:

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?

   MIB and SIB1 are periodically broadcast system information, so the UE can obtain or refresh cell configuration while camped or accessing the cell.

2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?

   MIB gives the basic downlink and scheduling information needed to find the cell, while SIB1 provides the cell and common radio configuration required before Random Access.

Scoring: two correctly expanded screenshots, 3 points; five correct fields, 2 points; two reasonable explanations, 3 points.

### Step 2: Find SIB19 — 12 points

First enter the following Wireshark display filter:

```wireshark
nr-rrc
```

Press `Cmd + F` on macOS or `Ctrl + F` on Windows/Linux. Select `Packet details` and `String`, then search for:

```text
sib19
```

Expand the following path:

```text
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformation
→ sib-TypeAndInfo
→ sib19-v1700
→ ntn-Config-r17
```

Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

<p align="center">
  <img src="images/task2-sib19-wireshark.png" alt="Wireshark SIB19 packet with the NTN configuration fields expanded" width="900">
  <br>
  <em>Figure 10. SIB19 is shown in frame 18 with the NTN timing and ephemeris fields expanded.</em>
</p>

```text
SIB19 frame number = 18
Transport channel = BCCH-DL-SCH
ntn-UlSyncValidityDuration-r17 = s5 (0)
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4627000
ta-CommonDrift-r17 = -230000
ephemerisInfo-r17 type = positionVelocity-r17 (0)
```

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'k_offset' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```

<p align="center">
  <img src="images/task2-sib19-ue-log.png" alt="UE log showing Found SIB19 on line 109 and k_offset with total TA on line 112" width="900">
  <br>
  <em>Figure 11. The UE log confirms SIB19 on line 109 and the NTN compensation on line 112 (`k_offset = 40 ms`, `total_ta_ms = 37.65 ms`).</em>
</p>

Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?

   SIB19 provides NTN-specific uplink synchronization timing, cell-specific offset, common timing advance/drift, and satellite ephemeris.

2. Why does an NTN UE need timing/drift and satellite position/velocity information?

   The UE needs them to compensate for the satellite propagation delay and moving-satellite Doppler/timing change before accurate uplink transmission.

3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?

   Yes. Wireshark shows `cellSpecificKoffset-r17 = 40` and my UE log (line 112) shows `k_offset = 40 ms (40 slots)`. This proves the UE actually read SIB19 and applied its K-offset to the uplink timing.

Scoring: SIB19 Wireshark screenshot, 2 points; UE log screenshot, 2 points; seven correct fields, 4 points; three reasonable explanations, 4 points.

## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

<p align="center">
  <img src="images/task3-prach-ue-log-1.png" alt="UE log showing PRACH transmissions and preamble indexes" width="900">
  <br>
  <em>Figure 12. The UE log lists repeated PRACH transmissions and their preamble indexes.</em>
</p>

<p align="center">
  <img src="images/task3-successful-chain-ue-log.png" alt="UE log lines 398 to 413 showing the successful PRACH with preamble 46 through RRCSetupComplete" width="900">
  <br>
  <em>Figure 13. The successful chain (UE log lines 398–413): PRACH preamble 46 at 725.4, RAR with RAPID 46, Msg3, RA success, RRCSetup, RRC_CONNECTED and RRCSetupComplete.</em>
</p>

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

```text
Number of PRACH transmissions in UE log = 57
Successful-chain PRACH frame.slot = 725.4 (UE log line 401)
Successful-chain preambleIndex = 46
```

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```

<p align="center">
  <img src="images/task3-prach-tracer-wireshark.png" alt="Wireshark tracer showing RACH Preamble chosen with RAPID 46 in frame 29112" width="900">
  <br>
  <em>Figure 14. The gNB tracer records RAPID 46 in frame 29112, matching the UE's successful PRACH.</em>
</p>

Record:

```text
PRACH tracer frame number = 29112
RAPID = 46
RACH Attempt Number = 0
```

Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?

   `preambleIndex = 46` (UE log line 401, frame.slot 725.4) matches `RAPID = 46` in tracer frame 29112. This shows the gNB detected the exact preamble the UE sent in the attempt that later succeeded.

2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?

   No. The tracer only records preambles the gNB actually detected. In NTN the long delay and Doppler made many of my 57 attempts arrive wrong or not at all, so they were sent but never detected correctly by the gNB.

Scoring: two screenshots, 4 points; six correct fields, 3 points; two reasonable explanations, 3 points.

### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

<p align="center">
  <img src="images/task3-rar-wireshark.png" alt="Wireshark MAC-NR RAR frame with RAPID, timing advance, RA-RNTI, and temporary C-RNTI expanded" width="900">
  <br>
  <em>Figure 15. The RAR in frame 29114 echoes RAPID 46 and assigns Temporary C-RNTI 37610 (0x92ea).</em>
</p>

```text
RAR frame number = 29114
RA-RNTI = 59 (0x003b)
RAPID = 46
Timing Advance = 30
Temporary C-RNTI = 37610 (0x92ea)
```

Submit one screenshot with the RAR fields expanded, then briefly answer:

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?

   Yes. The RAR echoes `RAPID 46`, the same as the UE's `preambleIndex 46`, and UE log line 405 says `Found RAR with the intended RAPID 46` (RA-RNTI 003b). So this RAR answers the UE's own preamble.

2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?

   It gives the UE a temporary identity so the gNB can address it during Msg3 and Msg4. The same RNTI (`0x92ea`) should appear again as the Context RNTI of `RRCSetupRequest` and `RRCSetup`.

Scoring: RAR screenshot, 3 points; five correct fields, 4 points; two reasonable explanations, 3 points.

## 9. Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupRequest_element
```

Select the result and expand:

<p align="center">
  <img src="images/task4-rrcsetuprequest-wireshark.png" alt="Wireshark RRCSetupRequest packet with UL-CCCH and Context RNTI expanded" width="900">
  <br>
  <em>Figure 16. Msg3 RRCSetupRequest is in frame 29120 using Context RNTI 37610.</em>
</p>

```text
MAC-NR UL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ UL-CCCH-Message
→ rrcSetupRequest
```

Submit one screenshot with `RRCSetupRequest` expanded and record:

```text
RRCSetupRequest frame number = 29120
Context RNTI = 37610 (0x92ea)
ue-Identity type = randomValue
establishmentCause = mo-Signalling
```

Briefly answer below the screenshot:

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2?

   Yes. Both are `37610 (0x92ea)`, so the UE used the temporary identity from the RAR to send Msg3.

2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?

   No. RRCSetupRequest is only the UE's request. Completion requires the gNB's RRCSetup and the UE's RRCSetupComplete, followed by the UE entering RRC_CONNECTED.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 2: Find Msg4 RRCSetup — 6 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetup_element
```

Select the result and expand:

```text
MAC-NR DL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ DL-CCCH-Message
→ rrcSetup
→ radioBearerConfig
```

Your screenshot must show `Contention Resolution`, `Context RNTI`, `rrc-TransactionIdentifier`, and `srb-ToAddModList`. Record:

<p align="center">
  <img src="images/task4-rrcsetup-wireshark.png" alt="Wireshark RRCSetup packet with contention resolution and SRB1 configuration" width="900">
  <br>
  <em>Figure 17. Msg4 RRCSetup is in frame 29121 and contains contention resolution, SRB1, and the transaction identifier.</em>
</p>

```text
RRCSetup frame number = 29121
Context RNTI = 37610 (0x92ea)
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes
SRB identity = 1
```

Briefly answer below the screenshot:

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?

   It is sent from the gNB to the UE. It is Msg4: it confirms the UE's contention resolution and provides the RRC connection configuration.

2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?

   The gNB completes contention resolution and configures SRB1 plus the initial master-cell-group radio parameters needed for the RRC connection.

In my capture RRCSetup was sent four times (frames 29121, 29130, 29137 and 29142) because the gNB never received the UE's HARQ ACK for Msg4.

Scoring: screenshot, 2 points; five correct fields, 1 point; two reasonable explanations, 3 points.

### Step 3: Find RRCSetupComplete — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupComplete_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ RLC-NR
→ PDCP-NR
→ NR Radio Resource Control (RRC) protocol
→ UL-DCCH-Message
→ rrcSetupComplete
```

Your screenshot must show `UL-SCH`, `Context RNTI`, the PDCP uplink/SRB1 context, `rrcSetupComplete`, and the transaction ID. Record:

#### Why the packet is not in the PCAP

The filter `nr-rrc.rrcSetupComplete_element` returns no packets in my capture.

<p align="center">
  <img src="images/task4-msg4-nack-gnb-log.png" alt="gNB log showing Msg4 NACKs and RA failure for UE 0x92ea" width="900">
  <br>
  <em>Figure 18a. gNB log: Msg4 for UE 0x92ea was NACKed three times and RA failed at Msg4, so RRCSetupComplete never reached the gNB.</em>
</p>

The UE generated `RRCSetupComplete`, but the gNB never decoded its uplink: `Received Nack in Msg4` three times, then `RA Procedure failed at Msg4!` (gNB log 3895–3909). The PCAP is traced on the gNB, so the message cannot appear. A full rerun failed the same way (rerun gNB log line 1535), so with the TA's approval this step uses the UE log.

#### Evidence from the UE log

```bash
awk 'NR>=409 && NR<=437 &&
     /RRCSetup|Registration Request|RNTI 92ea/ {print NR": "$0}' \
  lab6-artifacts/Lab6-NTN-ue.log
```

<p align="center">
  <img src="images/task4-rrcsetupcomplete-ue-log.png" alt="UE log showing RRCSetup received, NAS Registration Request, RRCSetupComplete generated on SRB1, and RNTI 92ea" width="900">
  <br>
  <em>Figure 18b. UE log: after RRCSetup (line 409) the UE builds a Registration Request (line 412) and generates RRCSetupComplete on UL-DCCH/SRB1 (line 413) as RNTI 0x92ea (line 436).</em>
</p>

```text
RRCSetupComplete frame number = not in PCAP (UE log line 413)
Context RNTI = 37610 (0x92ea), UE log line 436
rrc-TransactionIdentifier = 1 (from RRCSetup frame 29121)
selectedPLMN-Identity = 1 (208/95, the only PLMN in SIB1)
```

The UE log does not print the transaction ID or PLMN, so these come from RRCSetup and SIB1. Line 413 shows the uplink SRB1 context (`UL-DCCH (SRB1)`).

Briefly answer below the screenshot:

1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?

   Yes. The RNTI `0x92ea` is the same as in the RAR (frame 29114) and RRCSetup (frame 29121), and the transaction ID must echo RRCSetup's `1`. This proves the UE answered that exact RRCSetup, so setup was complete on the UE side, but not on the gNB side, which never decoded it.

2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?

   It completes RRC Connection Setup. No: the `dedicatedNAS-Message` only carries the first Registration Request (UE log line 412); Registration finishes later with the 5GC.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

Submit one UE log screenshot containing all four lines and record their line numbers:

<p align="center">
  <img src="images/task4-rrc-state-ue-log.png" alt="UE log showing Random Access success, RRCSetup receipt, RRC_CONNECTED, and RRCSetupComplete generation" width="900">
  <br>
  <em>Figure 19. The UE log confirms Random Access success, RRCSetup, RRC_CONNECTED, and RRCSetupComplete generation.</em>
</p>

```text
4-Step RA procedure succeeded = line 408
Received NR_RRCSetup = line 409
State = NR_RRC_CONNECTED = line 411
Generating RRCSetupComplete = line 413
```

Briefly answer below the screenshot:

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?

   It proves contention resolution and Random Access success, but RRC Setup still requires receipt/configuration of RRCSetup and generation of RRCSetupComplete.

2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?

   It proves the UE considers the RRC connection established (in my run the gNB never confirmed it, see Step 3). It does not prove 5GC Registration or PDU Session establishment.

Scoring: screenshot, 1 point; four correct line numbers, 1 point; two reasonable explanations, 2 points.

## 10. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

Tasks 1 to 4 asked you to locate individual pieces of evidence. This task asks you to assemble them into one picture, and then to decide what NTN actually changed.

### Step 1: Draw the NTN initial access MSC — 10 points

Using the evidence collected in Tasks 1 to 4, draw a Message Sequence Chart between `UE` and `gNB`. Use the same two-lifeline format you used in Lab 5. Include the following events in the correct order and with the correct arrow direction:

1. LEO channel, propagation delay, and Doppler shift
2. Cell Search / Initial Synchronization
3. MIB, SIB1, and SIB19
4. Msg1 PRACH
5. Msg2 RAR
6. Msg3 RRCSetupRequest
7. Msg4 RRCSetup / Contention Resolution
8. RRCSetupComplete
9. `NR_RRC_CONNECTED`

Label every message with the evidence you recorded for it: a UE log line number or a Wireshark frame number. You may draw by hand or use Mermaid, draw.io, or another tool.

Scoring: correct order, 4 points; correct arrow directions and UE/gNB roles, 3 points; evidence labelled on every message, 3 points.

**Answer:**

```mermaid
sequenceDiagram
    participant UE
    participant gNB

    Note over UE,gNB: LEO channel SAT_LEO_TRANS, 600 km, prop delay 20 ms (UE log 70–78)<br/>DL delay 18.885 ms, Doppler 57.34 kHz (UE log 86)
    Note over UE: Cell search / initial sync, PCI 0 (UE log 386)

    gNB->>UE: MIB (frame 7) / SIB1 (frame 8, UE log 391)
    gNB->>UE: SIB19 NTN config (frame 18, UE log 395)
    Note over UE: Pre-compensates TA from SIB19: k_offset 40 ms, total_ta 36.87 ms (UE log 398)

    UE->>gNB: Msg1 PRACH, preamble 46 (UE log 401, tracer frame 29112)
    gNB->>UE: Msg2 RAR, RAPID 46, TA 30, TC-RNTI 0x92ea (frame 29114, UE log 405)
    UE->>gNB: Msg3 RRCSetupRequest, RNTI 0x92ea (frame 29120, UE log 407)
    gNB->>UE: Msg4 RRCSetup + Contention Resolution (frame 29121, UE log 408–409)
    UE->>gNB: RRCSetupComplete (UE log 413, not decoded by gNB, so not in PCAP)
    Note over UE: State = NR_RRC_CONNECTED (UE log 411)
```

<p align="center"><em>Figure 20. NTN initial access MSC built from my UE log line numbers and PCAP frame numbers.</em></p>

The order and directions are the same as Lab 5. The extra NTN parts are the LEO channel at the start, SIB19, and the UE's own timing-advance pre-compensation before Msg1.

### Step 2: Compare against the terrestrial procedure — 10 points

The chart below is the terrestrial initial access procedure you analyzed in Lab 5, on the band 78 rfsim setup used there. Use it as the reference for this step, together with your own Lab 5 work.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

Place your Lab 6 chart next to this one and complete the table below. For every row, state what each lab shows, mark whether the two are the same or different, and name the evidence in your own Lab 6 data that supports your answer.

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names | MIB/SIB1 → Msg1 → Msg2 → Msg3 → Msg4 → RRCSetupComplete | Same six messages, same order and names | Same | PCAP frames 29112 → 29114 → 29120 → 29121; UE log 401–413 |
| System information the UE must read | MIB and SIB1 | MIB, SIB1 **and SIB19** (NTN config, ephemeris, ta-Common) | Different | SIB19 in frame 18; `Found SIB19` UE log 395 |
| Timing relationship between Msg2 and Msg3 | RAR at 554.10, Msg3 at 554.19: 9 slots (about 4.5 ms at 30 kHz SCS) | RAR at 726.1, Msg3 at 730.9: 48 slots (48 ms at 15 kHz SCS), stretched by K-offset 40 | Different | UE log 405 and 407; `k_offset = 40 ms` UE log 398; `cellSpecificKoffset-r17 = 40` frame 18 |
| Number of Msg1 transmissions | 1 (preamble 16, first try) | 57 PRACH attempts before one chain succeeded | Different | `grep 'PRACH'` count = 57; successful one at UE log 401 |
| Source of the timing advance | Only the RAR TA command (TA = 0, distance 0 m) | UE pre-computes a large TA from SIB19 (total_ta 36.87 ms), then the RAR adds a small correction (TA = 30) | Different | UE log 398 `computed timing_advance`; RAR frame 29114 `TA = 30` |
| Final RRC state | `NR_RRC_CONNECTED` | `NR_RRC_CONNECTED` (UE side) | Same | UE log 411 |

Scoring: six rows completed and correct, 6 points; evidence named for every row, 4 points.

### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.
2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.

**Answers:**

1. **Protocol difference:** system information only, because NTN adds SIB19, a new message the UE must read. **Same procedure:** message sequence and final state, because the messages and their order do not change. **Parameter/channel differences:** Msg2–Msg3 timing, TA source and Msg1 count, because K-offset and the pre-compensated TA only shift timing for the ~37 ms round trip, and the extra PRACH attempts come from delay and Doppler.

2. Yes. In both labs it proves the UE finished RRC Connection Setup and has SRB1, and in neither does it prove 5GC Registration or a PDU Session. In Lab 6 it is only the UE's view, because the gNB failed the RA at Msg4 (gNB log 3909).

Scoring: correct separation with justification, 3 points; correct explanation of `RRC_CONNECTED`, 2 points.

## 11. Total

| Task | Points |
|---|---:|
| Task 1: LEO channel and initial synchronization | 15 |
| Task 2: NR and NTN system information | 20 |
| Task 3: Random Access | 20 |
| Task 4: RRC Connection Setup | 20 |
| Task 5: Complete procedure and comparison with terrestrial NR | 25 |
| **Total** | **100** |