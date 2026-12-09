# Wireless Communications Study Notes Template
###### tags: `Wireless Communications`

## :notebook_with_decorative_cover: Personal Information
- Name: Petrajoy Davidson
- number: M11502803
- Research Direction:
- Briefly summarize your background and why you want to take this course:

## :notebook_with_decorative_cover: Assignment

- **LAB1: Analyzing UE–gNB Connectivity in an OAI 5G SA Network **
    - Assignment Information: [Lab1](https://hackmd.io/A4w9WqU8R4mYgvaWxj6J1A?view)
    - **Deadline : 12:00, Sep. 28**
    - Goal:
In this lab, you will use Wireshark to analyze how a UE establishes an RRC connection with an OAI gNB and then registers with the 5G Core.
    - delivery [**file link for lab 0 assignment here**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab0_Assignment/lab0_study-notes.md)
    - delivery: [**file link for lab 1 assignment here**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab1_Assignment/lab1_tasks.md).
    -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLSeY8uVnBUwJ6l6CwQ6arx3JHthTJupHBeA2WwyD-EUIYqHHrg/viewform?usp=publish-editor) (DL: 23:59, Sep. 30)
      

- **LAB2 : gNB TDD Traffic Analysis**
    -  Assignment Information: [Lab2](https://hackmd.io/@Z4OmT2gcTXeLxBPXrn-2SQ/BJkbO0juze)
    -  **Deadline : 12:00, Oct. 5**
    - Goal:
In this lab,you will compare three 5-second UDP iperf3 tests. You will learn how TDD slot allocation can affect downlink and uplink performance.
    - delivery: [**file link for lab 2 assignment here**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab2_Assignment/lab2_tasks.md)
    -  [ ] Peer review : [Vote the Top3](https://docs.google.com/forms/d/e/1FAIpQLScz-Kt_9ArkXOl8sG99549xqGK7W7vAqoY4lbbc3ph03zvFaw/viewform?usp=publish-editor) (DL: 23:59, Oct.7)


- **LAB3 : Deploying a 5G Standalone Network Using OpenAirInterface**
    - Goal:
In this lab, you will deploy your own OAI 5G SA network (gNB, nrUE and CN5G over RFsimulator), verify end-to-end connectivity, measure RTT under different packet sizes, and diagnose a controlled UE registration failure.
    - pre-lab: [**OAI v2.4.0 build and environment check**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab3_Assignment/lab3_requirements_tasks.md)
    - delivery: [**file link for lab 3 assignment here**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab3_Assignment/lab3_tasks.md)
    -  [ ] Peer review : [Vote the Top3](https://forms.gle/Mvza68DFBzPcZXfW6)


- **LAB4 : Deploying a 5G CU/DU Split Network with OAI**
    - Goal:
In this lab, you will replace the monolithic gNB from Lab 3 with a split gNB-CU and gNB-DU, capture F1-C (F1AP over SCTP) and F1-U (GTP-U over UDP) in one PCAP, trace UE RRC signaling, verify end-to-end Ping, and explain how F1-U differs from N3.
    - delivery: [**file link for lab 4 assignment here**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab4_Assignment/lab4_tasks.md)
    - PCAP: [**lab4-f1-complete.pcap**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab4_Assignment/lab4-f1-complete.pcap)


- **LAB5 : From Initial Access to RRC Connection Setup**
    - Goal:
In this lab, you will use the supplied UE/gNB logs and a Wireshark MAC-NR trace to reconstruct how a UE finds a cell, reads MIB/SIB1, completes four-step Random Access (Msg1–Msg4), and reaches RRC_CONNECTED, then draw the Initial Access MSC.
    - delivery: [**file link for lab 5 assignment here**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab5_Assignment/lab5_tasks.md)
    - PCAP: [**Lab5.pcap**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab5_Assignment/Lab-Resource/Lab5.pcap)
    - Logs: [**Lab5-ue.log**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab5_Assignment/Lab-Resource/Lab5-ue.log) · [**Lab5-gnb.log**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab5_Assignment/Lab-Resource/Lab5-gnb.log)


- **LAB6 : NTN Initial Access and RRC Connection Setup**
    - Goal:
In this lab, you will run OAI over an RFsimulator LEO satellite channel and trace how a UE syncs under long delay and Doppler, reads MIB/SIB1/SIB19, completes Random Access and reaches RRC_CONNECTED, then compare the NTN procedure with the terrestrial one from Lab 5.
    - delivery: [**file link for lab 6 assignment here**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab6_Assignment/lab6_tasks.md)
    - PCAP: [**Lab6-NTN-macnr.pcap**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab6_Assignment/Lab-Resource/Lab6-NTN-macnr.pcap)
    - Logs: [**Lab6-NTN-ue.log**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab6_Assignment/Lab-Resource/Lab6-NTN-ue.log) · [**Lab6-NTN-gnb.log**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab6_Assignment/Lab-Resource/Lab6-NTN-gnb.log)


- **LAB7 : O-RAN Near-RT RIC and xApp**
    - Goal:
In this lab, you will connect the OAI gNB to a FlexRIC Near-RT RIC over E2, discover it from an xApp over E42, subscribe to KPM measurements, compare the reports under Idle, DL and UL traffic, and show from your own logs that no RAN control took place.
    - delivery: [**file link for lab 7 assignment here**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab7_Assignment/lab7_tasks.md)
    - Tasks: [**Task 1 – E2 Setup**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab7_Assignment/lab7_tasks.md#6-task-1-e2-setup-and-gnb-identity--25-points) · [**Task 2 – E42 Setup**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab7_Assignment/lab7_tasks.md#7-task-2-e42-setup-and-e2-node-discovery--15-points) · [**Task 3 – KPM Subscription**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab7_Assignment/lab7_tasks.md#9-task-3-kpm-subscription-and-indication--20-points) · [**Task 4 – Idle/DL/UL**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab7_Assignment/lab7_tasks.md#10-task-4-idle-dl-and-ul-comparison--25-points) · [**Task 5 – MSC**](https://github.com/petrajoyd/WC-2026-M11502803-Petrajoy-Davidson/blob/main/Lab7_Assignment/lab7_tasks.md#11-task-5-assemble-the-procedure-and-find-its-boundary--15-points)
