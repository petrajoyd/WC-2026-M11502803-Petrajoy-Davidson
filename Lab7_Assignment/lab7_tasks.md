# Lab 7: O-RAN Near-RT RIC and xApp

## 1. Lab Objectives

In the earlier 5G labs you connected a UE, a gNB, and the 5G Core. This lab adds
the O-RAN control plane and then uses it to observe live radio measurements.

The procedure is:

```text
E2 Setup          gNB is discovered by the Near-RT RIC
→ E42 Setup       xApp connects to the RIC and discovers the gNB
→ KPM Subscription  xApp asks for periodic measurements
→ KPM Indication    measurement reports arrive at the xApp
→ Idle / DL / UL    measured values follow the traffic direction
```

This lab ends when you have compared KPM values across three traffic
conditions. It does **not** cover RAN control: no xApp in this lab changes the
scheduler or any resource allocation. Task 5 asks you to prove that from your
own evidence.

After this lab you should be able to:

1. Distinguish the E2 and E42 interfaces, and name which component sits at each end.
2. Prove from both sides that E2 Setup completed.
3. Trace one identity value from the gNB configuration to the RIC and to the xApp.
4. Distinguish an advertised capability, a received measurement, and a control action.

## 2. Files Produced in This Lab

All four logs come from the same session.

| File | Purpose |
|---|---|
| `lab7-artifacts/ric.log` | Near-RT RIC: E2 Setup reception, accepted RAN Functions. |
| `lab7-artifacts/gnb.log` | gNB: E2 Agent initialization, E2 Setup transmission and response. |
| `lab7-artifacts/xapp-hw.log` | Hello World xApp: E42 Setup and E2 node discovery. |
| `lab7-artifacts/xapp-kpm.log` | KPM xApp: subscription and measurement reports. |

## 3. Prerequisites

This lab follows the default procedures documented by OAI and FlexRIC, so each
tool runs from its own directory: the OAI gNB and UE from
`cmake_targets/ran_build/build`, and the FlexRIC RIC and xApps from
`openair2/E2AP/flexric`.

**Every code block starts with `cd ~/openairinterface5g` and walks to the
directory it needs.** Copy each block whole and it will work; do not paste
just one line of it.

Logs always go to `lab7-artifacts/` in the OAI root. Because both working
directories are three levels below the root, the log paths inside the blocks
are all `../../../lab7-artifacts/`.

> **Note:** My OAI is in `~/openairinterface5g-v2.4.0`, not `~/openairinterface5g`, so I added a symlink once and then pasted the blocks as they are:
>
> ```bash
> ln -s ~/openairinterface5g-v2.4.0 ~/openairinterface5g
> ```

### 3.1 Environment requirements

The commands in this lab are the standard ones from the OAI and FlexRIC
documentation, but they have specific environment requirements. They do not run
on any Linux distribution as-is.

| Item | Requirement | How to check | My machine |
|---|---|---|---|
| Distribution | On OAI's supported list (below) | `cat /etc/os-release` | Ubuntu 22.04.4 LTS ✅ |
| gcc (for building FlexRIC) | **10, 12 or 13; must not be 11** | `gcc --version` | default is 11.4.0 ❌, installed gcc-12 for FlexRIC |
| CMake | 3.16 or newer | `cmake --version` | 3.22.1 ✅ |
| sudo | Required (package install, FlexRIC install, running gNB/UE) | `sudo -v` | OK, I work as root ✅ |
| Docker and Docker Compose | Required (the Core, and Task 4's iperf3 endpoint) | `docker ps` | OK ✅ |

My Core is the same one from Lab 3 (`~/oai-cn5g`). At first `docker ps` showed only 8 containers and `oai-ext-dn` was missing, so I started it again:

```bash
cd ~/oai-cn5g
docker compose up -d
docker compose ps
```

After that all 10 containers (including `oai-ext-dn` and `ims`) were `healthy`.

### 3.2 environment setup

These steps are required once per machine. If someone has already prepared your
environment, confirm each one rather than running it blindly.

FlexRIC is a git submodule and is **not** present in a fresh clone:

```bash
cd ~/openairinterface5g
git submodule update --init --recursive
ls openair2/E2AP/flexric | head
```

The last command must list source files. An empty directory means the submodule
was not initialized and nothing later in this lab will build.

Build OAI with the E2 Agent enabled. `-I` installs system packages and is
only needed the first time; omit it on later rebuilds:

```bash
cd ~/openairinterface5g/cmake_targets
./build_oai -I -w SIMU --gNB --nrUE --build-e2
```

Confirm the E2 Agent was actually compiled in:

```bash
cd ~/openairinterface5g
grep '^E2_AGENT' cmake_targets/ran_build/build/CMakeCache.txt
```

You must see `E2_AGENT:STRING=ON`.

My output: ✅ `E2_AGENT:STRING=ON`.

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake -S . -B build
cmake --build build -j"$(nproc)"
sudo cmake --install build
```

> **Note:** With the default gcc 11 the `cmake` step stopped with `FlexRIC doesn't support gcc-11`. I installed gcc-12, deleted the old build folder and built again:
>
> ```bash
> apt install -y gcc-12 g++-12
> cd ~/openairinterface5g/openair2/E2AP/flexric
> rm -rf build
> CC=gcc-12 CXX=g++-12 cmake -S . -B build
> cmake --build build -j"$(nproc)"
> cmake --install build
> ```
>
> After the install, `ls /usr/local/lib/flexric/` lists the 8 SM libraries (`libkpm_sm.so`, `librc_sm.so`, `libmac_sm.so`, `librlc_sm.so`, `libpdcp_sm.so`, `libgtp_sm.so`, `libslice_sm.so`, `libtc_sm.so`).

### 3.3 Confirm the gNB configuration

This lab uses:

```text
ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Confirm that it contains an `e2_agent` section. A stock OAI checkout does
**not** have one, so this block may need to be added:

```bash
cd ~/openairinterface5g
grep -n -A 4 'e2_agent' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

The expected content is:

```conf
e2_agent = {
  near_ric_ip_addr = "127.0.0.1";
  sm_dir = "/usr/local/lib/flexric/";
};
```

Do not use `gnb.sa.band78.106prb.rfsim.flexric.conf`. Its Core-network settings
and its RIC address do not match this teaching environment.

> **Note:** My `grep` returned nothing, so the block wasn't there. I backed up the file (`.bak`) and appended the block at the end with `cat >> ... <<'EOF'`. Now it's at lines 244–247.

### 3.4 Confirm the UE identity matches the Core

Tasks 3 to 5 need a UE with a PDU session, so the UE credentials must match a
subscriber provisioned in your Core database. Check `ue.conf`:

```bash
cd ~/openairinterface5g
grep -n -A 5 'uicc0' targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf
```

The IMSI, key, and OPc must match the subscriber your Core was provisioned
with. If they do not, the UE will reach `RRC_CONNECTED` but will never obtain
`oaitun_ue1`, and no UE-level KPM report will contain useful values.

> **Note:** The stock `ue.conf` had IMSI `2089900007487`, which is not in my Core. I checked the database:
>
> ```bash
> docker exec mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" oai_db -e "SELECT ueid, encPermanentKey, encOpcKey FROM AuthenticationSubscription;"'
> ```
>
> It has `001010000000001` to `001010000000004` with the same key/OPc as `ue.conf`, so I changed the IMSI to `001010000000001`. Key and OPc already matched.
>
> My Core config (`~/oai-cn5g/conf/config.yaml`) uses MCC/MNC `001/01` and TAC `0x0001`, and the AMF is at `192.168.70.132`.

## 4. Start the System and Collect Data

### 4.1 Create the output directory

```bash
cd ~/openairinterface5g
mkdir -p lab7-artifacts
```

Writing logs here, rather than to `/tmp`, avoids a common mistake: both the
gNB and the UE run under `sudo`, so the log files they create are owned by
root. If you later write to the same path without `sudo` (for example,
re-running a command and forgetting to add it), the write will fail with a
permission error.

Start the components in this order. Each terminal stays running.

```text
Core (already running) → Terminal A: RIC → Terminal B: gNB
→ Terminal C: UE → Terminal D: xApps → Terminal E: iperf3
```

Core for me = `cd ~/oai-cn5g && docker compose up -d` (Section 3.1).

### 4.2 Terminal A: Near-RT RIC

From the `openair2/E2AP/flexric` directory:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
stdbuf -oL -eL ./build/examples/ric/nearRT-RIC \
  2>&1 | tee ../../../lab7-artifacts/ric.log
```

My output: ✅ RIC listening on `127.0.0.1:36421`, all 8 SMs loaded (KPM = ID 2, RC = ID 3), iApp on port `36422`.

### 4.3 Terminal B: gNB with E2 Agent

Open a new terminal, go to `cmake_targets/ran_build/build`, then run:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E env RFSIMULATOR=server stdbuf -oL -eL ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 001 \
  --gNBs.[0].plmn_list.[0].mnc 01 \
  --gNBs.[0].tracking_area_code 1 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.132 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  2>&1 | tee ../../../lab7-artifacts/gnb.log
```

The PLMN, TAC and AMF address in the configuration file are OAI's own CI values
and do not match this course's core, so they are overridden on the command line.
Match these to your own core rather than copying them:

| Parameter | Value in the file | This course's core | My core (used above) |
|---|---|---|---|
| MCC / MNC | 208 / 99 | 208 / 95 | 001 / 01 |
| TAC | 1 | 40960 | 1 |
| AMF address | 192.168.71.132 | 192.168.70.132 | 192.168.70.132 |
| gNB's own address | 192.168.71.140 | 192.168.70.129 | 192.168.70.129 |

> **Note:** The guide's original flags (`--gNBs.plmn_list.mcc ...` without `[0]`) didn't work on my OAI v2.4.0. The gNB ignored them, used the file values (`208/99`, `192.168.71.140`), failed to bind GTP-U/SCTP, then exited with `12 unknown option(s)`. E2 Setup still went through before it died because the RIC address comes from the `e2_agent` block. Adding the list indexes (`[0]`) fixed it, same as in Lab 6.

My output: ✅ `Parsed IPv4 address for NG AMF: 192.168.70.129`, `Received NGSetupResponse from AMF`, `E2 SETUP-REQUEST tx` / `E2 SETUP RESPONSE rx`. The RIC shows `E2 SETUP-REQUEST rx from PLMN 1.1 Node ID 3584` and accepts all 8 RAN functions, and the AMF lists `gnb-rfsim` as `Connected` with PLMN `001,01`.

Do not override `gNB_ID = 0xe00`; Task 1 uses it.

> The numbers in the "This course's core" column above are only valid for this
> particular course's Core. If you are running this lab against your own Core,
> or the Core has been rebuilt since the last session, re-check the AMF
> address and the gNB's own address yourself (usually found in the Core's
> configuration, or with `docker inspect`). Do not copy the numbers in this
> guide.

Wait until the gNB reports that the E2 Setup Response was received before
continuing.

> If you restart the RIC at any point, restart the gNB afterwards. The gNB
> sends its E2 Setup Request only at startup, so a new RIC process will not
> know about an already-running gNB.

### 4.4 Terminal C: NR UE

The gNB computes the UE's center frequency from its configuration file at
startup and prints it to its own log. **Check this line first — do not copy
any number that has appeared anywhere in this guide.** The value comes from
the configuration file's `absoluteFrequencySSB`, and it will be different if
you use a different configuration file or a different PRB/band setting:

```bash
cd ~/openairinterface5g
grep 'Command line parameters for OAI UE' lab7-artifacts/gnb.log
```

You should see a line like this:

```text
[GNB_APP] Command line parameters for OAI UE: -C 3319680000 -r 106 --numerology 1 --band 78 --ssb 516
```

Copy the number after `-C` and use it in place of `<FROM_GNB_LOG>` below, then
open a new terminal, go to `cmake_targets/ran_build/build`, and run:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E RFSIMULATOR=127.0.0.1 stdbuf -oL -eL ./nr-uesoftmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --rfsim -r 106 --numerology 1 --band 78 -C <FROM_GNB_LOG> \
  2>&1 | tee ../../../lab7-artifacts/ue.log
```

My gNB log gave `-C 3319680000`.

> **Note:** With `-O ue.conf` the UE synced and got RRC connected (only LCID 1 traffic in the MAC stats), but the AMF sent Registration Reject `7e 00 44 03` (cause #3, Illegal UE) and `oaitun_ue1` never showed up. The Core was healthy and UDM did find the subscriber, so it failed during authentication. I ran the UE like in Lab 3 instead, without `-O` and with the IMSI on the command line, and it registered fine:
>
> ```bash
> cd ~/openairinterface5g/cmake_targets/ran_build/build
> sudo -E RFSIMULATOR=127.0.0.1 stdbuf -oL -eL ./nr-uesoftmodem \
>   --uicc0.imsi 001010000000001 \
>   --rfsim -r 106 --numerology 1 --band 78 -C 3319680000 \
>   2>&1 | tee ../../../lab7-artifacts/ue.log
> ```

### 4.5 Confirm the UE has a PDU session

In Terminal E:

```bash
ip -br addr show oaitun_ue1
```

Record the UE IP address. Without this interface, Task 4 cannot be completed.

My output: ✅ `oaitun_ue1` has `10.0.0.2/24`. I also pinged the external DN to be sure the user plane works:

```bash
ping -I oaitun_ue1 -c 5 192.168.70.135
```

5/5 received, 0% loss, avg RTT 23.4 ms.

## 5. Submission Format

For every item, submit the screenshot **and** a short explanation.

## 6. Task 1: E2 Setup and gNB Identity — 25 points

### Step 1: Read the configured identity — 8 points

```bash
cd ~/openairinterface5g
grep -nE 'gNB_ID|mcc =|mnc =|near_ric_ip_addr|sm_dir' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Complete the table:

```text
gNB_ID (hexadecimal) = 0xe00
MCC = 208    MNC = 99   (in the file; I override them to 001 / 01 on the command line)
Near-RT RIC IP = 127.0.0.1
SM library path = /usr/local/lib/flexric/
```

The gNB ID is hexadecimal, but the RIC and xApp print it in decimal. Convert it
and include the command and its output in your report:

```bash
printf '%d\n' 0xe00
```

```text
3584
gNB_ID in decimal = 3584
```

Briefly answer: how do a hexadecimal gNB ID and a decimal RIC Node ID identify
the same gNB?

Scoring: completed table, 3 points; conversion command and output, 2 points;
explanation, 3 points.

<p align="center">
  <img src="images/task1-config-identity.png" alt="grep of gNB_ID, PLMN, near_ric_ip_addr and sm_dir in the gNB config" width="900">
  <br>
  <em>Figure 1. Identity values in <code>gnb.sa.band78.106prb.rfsim.conf</code>.</em>
</p>

It's the same number, just written in hex in the config and in decimal by the RIC (0xe00 = 14 × 256 = 3584). The RIC takes the gNB ID from the E2 Setup Request and prints it as an integer.

### Step 2: gNB-side evidence — 8 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2 NODE|E2 AGENT|E2.?SETUP' lab7-artifacts/gnb.log
```

Find and record:

```text
E2 Agent initialization: RIC address and port = 127.0.0.1:36421 (line 99)
Line showing E2 SETUP-REQUEST tx = line 110
Line showing E2 SETUP RESPONSE rx = line 111
```

Submit one screenshot showing both the `tx` and the `rx` line. Briefly answer:
from the gNB's point of view, what do `tx` and `rx` mean here?

Scoring: screenshot, 3 points; three fields, 2 points; explanation, 3 points.

<p align="center">
  <img src="images/task1-gnb-e2-setup.png" alt="gnb.log showing E2 Agent init, E2 SETUP-REQUEST tx and E2 SETUP RESPONSE rx" width="900">
  <br>
  <em>Figure 2. gNB side: E2 Agent starts, sends the E2 Setup Request (line 110) and gets the response (line 111).</em>
</p>



`tx` means the gNB's E2 Agent sent the E2 Setup Request to the RIC, and `rx` means it got the E2 Setup Response back. Line 112 shows both use transaction ID 0, so the response belongs to that request.

### Step 3: RIC-side evidence and why both sides are needed — 9 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2[ _-]SETUP[ _-]REQUEST|Accepting RAN function' lab7-artifacts/ric.log
```

<p align="center">
  <img src="images/task1-ric-e2-setup.png" alt="ric.log showing two E2 SETUP-REQUEST rx entries and the accepted RAN functions" width="900">
  <br>
  <em>Figure 3. RIC side: E2 Setup Request received and 8 RAN functions accepted. Line 16 is my first gNB run that crashed; line 27 is the working run.</em>
</p>

Line 16 (PLMN 208.99) is from my first gNB try, when the PLMN override didn't work and the gNB exited, so the RIC removed that node. I use the second setup (line 27), which matches the current `gnb.log`.

Record:

```text
RIC E2 SETUP-REQUEST rx = line 27
PLMN reported by the RIC = 1.1 (001/01)
Node ID reported by the RIC = 3584
RAN type reported by the RIC = ngran_gNB
One accepted RAN Function = ID 2, ORAN-E2SM-KPM (line 28)
```

Complete this table:

| E2 Setup event | Which log proves it | What it establishes |
|---|---|---|
| gNB transmits E2 Setup Request | `gnb.log` line 110 | gNB's E2 Agent sent the request |
| RIC receives E2 Setup Request | `ric.log` line 27 | Request reached the RIC, with PLMN 1.1 and Node ID 3584 |
| RIC accepts advertised RAN Function(s) | `ric.log` lines 28–35 | RIC accepted all 8 SMs the gNB offered (KPM, RC, MAC, RLC, PDCP, SLICE, TC, GTP) |
| gNB receives E2 Setup Response | `gnb.log` line 111 | gNB got the answer, so the setup finished |

Briefly answer:

1. Does the Node ID in the RIC log match the decimal value you computed in step 1? What does that match prove?

Yes, the RIC Node ID is 3584, the same as 0xe00 from Step 1. That shows the node the RIC registered is really my gNB and not some other E2 node.

2. Why is the gNB-side `tx` line alone not sufficient to prove that E2 Setup
   completed?

`tx` only proves the gNB sent the message. It doesn't show the RIC received it or accepted it. You need the RIC's `rx` and the gNB's `RESPONSE rx` to know the handshake finished on both sides.

Scoring: screenshot, 2 points; five fields, 2 points; completed table, 2 points;
two explanations, 3 points.


## 7. Task 2: E42 Setup and E2 Node Discovery — 15 points

Open Terminal D, go to `openair2/E2AP/flexric`, then build and run the Hello
World xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_hw -j"$(nproc)"

./build/examples/xApp/c/helloworld/xapp_hw \
  2>&1 | tee ../../../lab7-artifacts/xapp-hw.log
```

Submit **one** screenshot of the xApp output containing all four items below.
Highlight each one.

| Required item in the screenshot | Points |
|---|---:|
| E42 Setup Request transmission and E42 Setup Response reception | 4 |
| The line reporting the number of connected E2 nodes | 3 |
| The `E2 node 0 info` line, including PLMN and RAN type | 3 |
| The line listing supported RAN Function IDs | 2 |

<p align="center">
  <img src="images/task2-xapp-hw-e42.png" alt="Hello World xApp output with E42 setup and E2 node info (top) and RIC log with E42 setup (bottom)" width="850">
  <br>
  <em>Figure 4. Top: Hello World xApp — E42 SETUP-REQUEST tx / RESPONSE rx, 1 connected E2 node, node 0 info (nb_id 3584, mcc 1, mnc 1, ngran_gNB) and RAN function IDs. Bottom: the RIC side of the same E42 setup.</em>
</p>

Record:

```text
Connected E2 nodes = 1
nb_id reported by the xApp = 3584
Supported RAN Function IDs = 2, 3, 142, 143, 144, 145, 146, 148
```

Briefly answer below the screenshot:

1. Does the xApp `nb_id` match the RIC Node ID from Task 1? Which three places does this one configured value now appear in?

Yes, it's 3584, the same as the RIC Node ID in Task 1. The one value `gNB_ID = 0xe00` from the gNB config now shows up in three places: `gnb.log` (`nb_id = 3584`, line 97), `ric.log` (`Node ID 3584`, line 27) and the xApp output (`nb_id 3584`).

2. The xApp connects to the RIC, not to the gNB. Why? Name the interface at each end.

The xApp never talks to the gNB directly. The RIC is in the middle and keeps the list of E2 nodes, so the xApp asks the RIC. xApp ↔ RIC is E42 (the RIC log shows `[iApp]: E42 SETUP-REQUEST rx`), and RIC ↔ gNB is E2.

Scoring: screenshot with four items, 12 points; two explanations, 3 points.

## 8. Run One KPM Measurement Session (data collection, not graded)

Task 3 and Task 4 both analyse the **same log**, produced by the single run in
this section. Collect the data first, then answer the questions.

### 8.1 Build the KPM monitoring xApp

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_kpm_moni -j"$(nproc)"
```

### 8.2 Prepare the traffic generator

In Terminal E, start the iperf3 server inside the external DN container and find
its current address:

```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201

EXT_DN_IP=$(docker inspect -f \
  '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn)
echo "$EXT_DN_IP"
```

`LISTEN` on port `5201` means the server is ready. Do not assume a fixed
address: the container may receive a different IP after a Core restart. Use the
value `echo` printed in every command below.

Then store the UE address in a variable as well. The UE must already be
running with an `oaitun_ue1` interface, from Sections 4.4 and 4.5:

```bash
UE_IP=$(ip -br addr show oaitun_ue1 | awk '{print $3}' | cut -d/ -f1)
echo "$UE_IP"
```

```text
External DN IP = 192.168.70.135
UE IP = 10.0.0.2
```

> **Both variables exist only in the terminal that set them.** The `iperf3`
> commands in Section 8.3 must run in that **same terminal** (Terminal E). If
> you switch terminals, or see `Unable to connect to server`, check with
> `echo "$UE_IP" "$EXT_DN_IP"` and re-run the two commands above if needed.

### 8.3 Run the 100-second measurement

In Terminal D, start the KPM xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric

XAPP_DURATION=100 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab7-artifacts/xapp-kpm.log
```

Then follow this timeline in Terminal E:

| Time after the xApp starts | Action | Sample |
|---|---|---|
| 0 – 15 s | Do nothing | **Idle** |
| about 15 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 30` | **DL** |
| when it finishes | wait a few seconds | — |
| about 55 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -t 30` | **UL** |
| until 100 s | let the xApp finish | — |

`-R` is reverse mode: the external DN sends data to the UE, which is
**downlink**. Without `-R`, the UE sends to the external DN, which is
**uplink**.

**Save both iperf3 summaries**; Task 4 needs them.

> **Note:** My timing wasn't exactly 15 s / 55 s. The DL run ended around report 62 and the UL run was still going when the xApp stopped at report 100, so the UL iperf3 got cut by the xApp's end. All three conditions are still in the one log: idle in reports 2–30, DL from report 32 to about 62, UL around reports 85–100. Report 1 still has some UL data (about 194 Mbit/s) left over from my short iperf3 test just before the run, so I didn't use it for idle.

### 8.4 Searching the log afterwards

```bash
cd ~/openairinterface5g
grep -n 'SUBSCRIPTION' lab7-artifacts/xapp-kpm.log
grep -n -A 10 'UE ID type' lab7-artifacts/xapp-kpm.log | less
```

> Run this section once. If something goes wrong and you need to repeat it,
> **redo 8.2 and 8.3 together**, not just the xApp, or the three conditions
> will not line up in time. Rename the old
> `lab7-artifacts/xapp-kpm.log` first so the two runs do not mix.

My output: ✅ one subscription pair (lines 26–27), one delete pair at the end (lines 1129–1130), and `grep -c 'DRB.UEThpDl'` = 100, so all 100 reports are UE-level.

## 9. Task 3: KPM Subscription and Indication — 20 points

This task analyses `lab7-artifacts/xapp-kpm.log`, produced in Section 8.

### Step 1: Subscription evidence — 10 points

Find lines equivalent to:

```text
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 ...
[xApp]: SUBSCRIPTION RESPONSE rx
```

<p align="center">
  <img src="images/task3-subscription.png" alt="grep SUBSCRIPTION in xapp-kpm.log showing request tx and response rx" width="680">
  <br>
  <em>Figure 5. KPM xApp subscription: request tx with RAN_FUNC_ID 2 (line 26) and response rx (line 27). Lines 1129–1130 are the delete at the end.</em>
</p>

Record:

```text
RAN_FUNC_ID used = 2
Which Service Model is that ID? = ORAN-E2SM-KPM
```

Submit one screenshot containing both lines. Seeing more than one
request/response pair is normal: the example xApp subscribes to more than one
report style.

Briefly answer: in Task 1 the RIC accepted this RAN Function during E2 Setup.
What does the subscription here add that E2 Setup did not already prove?

I only got one request/response pair in my run. E2 Setup only showed the gNB *can* do KPM. The subscription shows an xApp actually asked for KPM reports through the RIC, and the gNB agreed to send them.

Scoring: screenshot, 4 points; two fields, 2 points; explanation, 4 points.

### Step 2: KPM Indication evidence — 10 points

Find one **UE-level** report containing `KPM ind_msg`, `UE ID type`, `DRB.UEThpDl` and `DRB.UEThpUl`.

The UE-level report I picked (report 43, during the DL run):

```text
     43 KPM ind_msg latency = 1796779599655880 [μs]
UE ID type = gNB, amf_ue_ngap_id = 2
ran_ue_id = 2
DRB.PdcpSduVolumeDL = 70 [Mb]
DRB.PdcpSduVolumeUL = 0 [Mb]
DRB.RlcSduDelayDl = 6290.47 [μs]
DRB.UEThpDl = 70796.31 [kbps]
DRB.UEThpUl = 918.04 [kbps]
RRU.PrbTotDl = 63 [%]
RRU.PrbTotUl = 12 [%]
```

<p align="center">
  <img src="images/task3-kpm-indication.png" alt="UE-level KPM report 43 in xapp-kpm.log" width="840">
  <br>
  <em>Figure 6. UE-level KPM report 43 (UE ID type gNB, amf_ue_ngap_id 2) with DRB.UEThpDl, DRB.UEThpUl and PRB usage.</em>
</p>

The xApp also prints long reports beginning with `CARR.PDSCHMCSDist[...]`.
Those are cell-level MCS-distribution reports. They are valid KPM data, but do
not use them for this lab.

Submit one screenshot showing `KPM ind_msg` and at least two KPI values.
Briefly answer:

1. What does the arrival of a KPM Indication prove that a Subscription Response alone does not?

The Subscription Response only says the gNB accepted the request. The Indication proves real measurement data actually came back from the gNB to the xApp, and it keeps coming (100 reports in my run, about one per second).

2. Which two KPI values did you pick, and what does each measure?

`DRB.UEThpDl = 70796.31 kbps` is the UE's downlink throughput on its data bearer, and `RRU.PrbTotDl = 63 %` is how much of the downlink PRBs were used in that period.

Scoring: screenshot, 4 points; two explanations, 6 points.

## 10. Task 4: Idle, DL and UL Comparison — 25 points

All three samples come from the **one** xApp run in Section 8, so the
subscription and the reporting period are identical across them.

### Step 1: The three-condition table — 10 points

Select one representative UE-level report per condition and complete:

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
|---|---:|---:|---:|---:|---:|
| Idle | 0.00 kbps | 0.00 kbps | 0 % | 0 % | 10 |
| DL (`-R`) | 73174.90 kbps | 938.94 kbps | 65 % | 13 % | 61 |
| UL (no `-R`) | 551.88 kbps | 46034.42 kbps | 1 % | 99 % | 99 |

Scoring: completed table with three conditions, 7 points; report numbers
identified, 3 points.

Idle is all zeros because the UE is connected but sends no user data, so nothing goes over its DRB and no PRBs are scheduled for it. Reports 2–30 all look like this; DL traffic starts at report 32.

### Step 2: Downlink evidence — 6 points

Submit one screenshot of a UE-level KPM report taken during the DL run, plus
the matching iperf3 summary. Briefly explain which values show that the
direction is downlink.

**My answer**

<p align="center">
  <img src="images/task4-dl-kpm-report.png" alt="KPM report 61 during DL run" width="840">
  <br>
  <em>Figure 7. KPM report 61 during the DL run.</em>
</p>

<p align="center">
  <img src="images/task4-dl-iperf.png" alt="iperf3 -R summary, 58.7 Mbit/s sender and 58.2 Mbit/s receiver" width="820">
  <br>
  <em>Figure 8. iperf3 with <code>-R</code>: 210 MB in 30 s, 58.2 Mbit/s at the receiver (the UE).</em>
</p>

`DRB.UEThpDl` jumps to about 73 Mbit/s and `RRU.PrbTotDl` to 65 %, while UL stays under 1 Mbit/s. `DRB.PdcpSduVolumeDL = 71 Mb` and `PdcpSduVolumeUL = 0`, so the data is going to the UE.

### Step 3: Uplink evidence — 6 points

Submit one screenshot of a UE-level KPM report taken during the UL run, plus
the matching iperf3 summary. Briefly explain which values show that the
direction is uplink.

**My answer**

<p align="center">
  <img src="images/task4-ul-kpm-report.png" alt="KPM reports 99 and 100 during UL run" width="835">
  <br>
  <em>Figure 9. KPM reports 99 and 100 during the UL run, then the xApp deletes the subscription and stops.</em>
</p>

<p align="center">
  <img src="images/task4-ul-iperf.png" alt="iperf3 UL run from 10.0.0.2 to 192.168.70.135, about 42 Mbit/s" width="820">
  <br>
  <em>Figure 10. iperf3 without <code>-R</code>: the UE (10.0.0.2) sends to the DN at about 42 Mbit/s.</em>
</p>

Now it's the other way round. `DRB.UEThpUl` is about 46 Mbit/s and `RRU.PrbTotUl` is 99 %, while DL drops to about 0.5 Mbit/s and 1 % PRB. `PdcpSduVolumeUL = 46 Mb` and `PdcpSduVolumeDL = 0`, so the UE is the one sending.

### Step 4: Comparison — 3 points

Compare the three rows. State which KPI changed most clearly in each direction.

**My answer**

For DL, `DRB.UEThpDl` changed the most (from idle up to about 73 Mbit/s). For UL, `RRU.PrbTotUl` is the clearest (up to 98–99 %, basically every UL PRB), together with `DRB.UEThpUl` at about 46 Mbit/s. The opposite direction never goes to zero because of TCP ACKs and HARQ feedback, and UL is lower than DL because the TDD pattern has more DL slots.

Two results are expected and are not errors:

- Values in the opposite direction are not zero. TCP acknowledgements, HARQ
  feedback and control signalling all use the other direction.
- UL throughput is lower than DL. This gNB uses a TDD configuration with more
  downlink than uplink resources.

Do not expect the KPM throughput and the iperf3 throughput to be numerically
equal. They are measured at different layers over different time windows.

## 11. Task 5: Assemble the Procedure and Find Its Boundary — 15 points

### Step 1: Draw the full MSC — 7 points

Draw a Message Sequence Chart with **three** lifelines, in this order:

```text
KPM xApp        Near-RT RIC        gNB (E2 Agent)
```

Include these messages in the correct order and direction:

1. E2 Setup Request
2. E2 Setup Response
3. E42 Setup Request
4. E42 Setup Response
5. RIC Subscription Request (RAN_FUNC_ID 2)
6. RIC Subscription Response
7. RIC Indication carrying a KPM report (mark that it repeats periodically)

Label every message with your own evidence: a log file and a line number.
You may draw by hand or use Mermaid, draw.io, or another tool.

Scoring: correct order, 3 points; correct directions and endpoints, 2 points;
evidence labelled on every message, 2 points.

**My answer**

```mermaid
sequenceDiagram
    participant X as KPM xApp
    participant R as Near-RT RIC
    participant G as gNB (E2 Agent)

    G->>R: 1. E2 Setup Request (gnb.log L110 tx, ric.log L27 rx)
    R->>G: 2. E2 Setup Response (gnb.log L111 rx)
    X->>R: 3. E42 Setup Request (xapp-kpm.log L22 tx, ric.log L39 rx)
    R->>X: 4. E42 Setup Response (ric.log L40 tx, xapp-kpm.log L23 rx)
    X->>R: 5. RIC Subscription Request, RAN_FUNC_ID 2 (xapp-kpm.log L26 tx)
    R->>G: 5. RIC Subscription Request, RAN_FUNC_ID 2 (ric.log L42 tx)
    G->>R: 6. RIC Subscription Response (relayed, see xapp-kpm.log L27)
    R->>X: 6. RIC Subscription Response (xapp-kpm.log L27 rx)
    loop every ~1 s, reports 1 to 100
        G->>R: 7. RIC Indication, KPM report (relayed, see xapp-kpm.log L30)
        R->>X: 7. RIC Indication (xapp-kpm.log L30 = report 1 ... L1119 = report 100)
    end
    X--xR: RIC Control Request — NOT SENT in my run (0 "CONTROL" lines in all logs)
    Note over X,G: RIC Control would go xApp → RIC → gNB here. It never happened.
```

The RIC relays the subscription and the indications between E42 and E2, so steps 5–7 are drawn on both hops. Neither `ric.log` nor `gnb.log` prints a line for every response and indication, so for the gNB → RIC hops I used the xApp line where the same message arrives. In `ric.log`, lines 36–37 are the E42 setup of the Hello World xApp from Task 2; lines 39–40 are the KPM xApp's.

### Step 2: Separate capability, data and control — 5 points

Complete this table. Every row needs a specific log line as evidence.

| Claim | True in this lab? | Your evidence |
|---|---|---|
| The gNB supports the KPM Service Model | Yes | `ric.log` L28: `Accepting RAN function ID 2 with def = ORAN-E2SM-KPM` |
| The RIC knows this gNB exists | Yes | `ric.log` L27: `E2 SETUP-REQUEST rx from PLMN 1.1 Node ID 3584` and L38/L41: `Registered E2 nodes = 1` |
| An xApp receives KPM measurements from this gNB | Yes | `xapp-kpm.log` L30: `1 KPM ind_msg ...` up to L1119: `100 KPM ind_msg ...` |
| An xApp changed the gNB scheduler | No | No RIC Control in any log: `grep -ci CONTROL` = 0 for `ric.log`, `xapp-kpm.log` and `gnb.log` |

### Step 3: The message that never appeared — 3 points

On your MSC from Step 1, mark the position where a **RIC Control Request**
would appear if an xApp were controlling the gNB. Use a dashed arrow or a note
to show that it did not occur in your run.

Briefly answer: which log line proves that KPM data reached the xApp, and which
**absent** event proves that no RAN control took place? Explain why the absence
of that event is legitimate evidence in this lab.

**My answer**

The RIC Control Request is marked in the MSC above (crossed dashed arrow after the indication loop).

```bash
grep -naciE 'CONTROL' lab7-artifacts/ric.log lab7-artifacts/xapp-kpm.log lab7-artifacts/gnb.log
```

```text
lab7-artifacts/ric.log:0
lab7-artifacts/xapp-kpm.log:0
lab7-artifacts/gnb.log:0
```

`xapp-kpm.log` line 30 (`1 KPM ind_msg ...`) proves KPM data reached the xApp. The missing event is a RIC Control Request/Ack: none of the three logs has a single `CONTROL` line. That absence counts as evidence because all three components log every E2/E42 message they send or receive (the setups, subscription and delete are all there), so if a control message had gone xApp → RIC → gNB it would have shown up too. Also, `xapp_kpm_moni` only subscribes and prints reports; it never builds a control message.

## 12. Total

| Task | Points |
|---|---:|
| Task 1: E2 Setup and gNB identity | 25 |
| Task 2: E42 Setup and E2 node discovery | 15 |
| Task 3: KPM subscription and indication | 20 |
| Task 4: Idle, DL and UL comparison | 25 |
| Task 5: Full procedure and its boundary | 15 |
| **Total** | **100** |

## 13. Clean Up

Stop the components in reverse order: xApp, UE, gNB, RIC. The Core may stay
running.

## 14. When It Doesn't Work: Problems Caused by Environment Differences

The commands in this lab are the standard ones from OAI and FlexRIC
documentation, and should run as-is in a clean environment. But if your
machine also has other software installed, the following issues are the most
common. Work through them from top to bottom:

1. **gcc version mismatch.** Distributions such as Ubuntu 22.04 ship gcc 11 by
   default, and FlexRIC explicitly rejects gcc-11 (see Section 3.1). Switch
   compiler as described in section 1.1.1 of the FlexRIC README. **After
   switching, you must `rm -rf build` before re-running `cmake`**, or CMake
   will reuse the compiler cached from the previous run and the switch will
   have no effect.

   > This happened to me. Fix is in Section 3.2 (gcc-12 + `rm -rf build`).

2. **A leftover process is holding a port.** This usually happens when a
   previous gNB or UE was not shut down, and the new one fails to start with
   `Address already in use` (typically UDP `2152`). Check for leftover
   processes before starting:

   ```bash
   pgrep -af 'nr-softmodem|nr-uesoftmodem'
   ```

   If something is still running, stop it with `sudo pkill -f nr-softmodem` /
   `sudo pkill -f nr-uesoftmodem` and try again.

3. **The container IP is different from last time.** Docker assigns
   `oai-ext-dn`'s IP (and other containers') at startup, and it can change
   after the Core restarts or the container is rebuilt. This guide already
   handles that with the `$EXT_DN_IP` and `$UE_IP` variables (see Section 8.2),
   but if you split the commands across terminals, the variables will not
   follow you — re-run `echo` to confirm they are still set.

4. **`sudo` asks for a password.** On most teaching machines `sudo` is not
   passwordless. Be ready to type your password when starting the gNB, the UE,
   or running `cmake --install`. If a command appears to hang with no output,
   check whether it is waiting for a password rather than assuming it is
   frozen.

5. **E2 Setup, E42 Setup, and the KPM subscription all look fine, but
   `ping`/`iperf3` do not work at all.** If your machine also runs other
   software that modifies the Linux routing table, iptables, or nftables rules
   (container networking platforms, VPNs, virtualization environments, and
   similar), downlink packets returning to the host can be routed incorrectly
   instead of being delivered to the local `oaitun_ue1` interface. In this
   case, the control plane (E2/E42/subscription) will look completely normal,
   because none of that traffic uses this path — only the actual user-plane
   data fails. A first check:

   ```bash
   ip route get <the UE's IP address>
   ```

   If the result does not point to `oaitun_ue1`, or you know the host is
   running other network management tools (Kubernetes, container networking,
   a VPN client, etc.), this usually requires a change to the host's routing
   rules — it is not an OAI or FlexRIC problem. Ask your TA or system
   administrator for help; do not modify the system's routing configuration
   yourself.

6. **SELinux/AppArmor blocks a socket or the tun interface.** A few
   distributions enable stricter mandatory access control by default, which
   can prevent the rfsimulator socket from being created, or block creation of
   `oaitun_ue1`. If you see a permission-related `Permission denied` in a log
   even though you are sure you used `sudo`, check `dmesg | grep -i avc` or
   `journalctl -b | grep -i apparmor` for related entries.