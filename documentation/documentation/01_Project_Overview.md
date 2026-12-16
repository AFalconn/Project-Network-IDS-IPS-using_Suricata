# 01. Project Overview

## 1.1 Project title

**Design and Implementation of a Network Intrusion Detection and Prevention System Using Open-Source Security Tools**

## 1.2 Background

Computer networks support communication and the exchange of information between systems. However, network-connected devices may be exposed to suspicious activity, unauthorised access attempts, scanning and other threats. Monitoring network traffic helps administrators identify unusual behaviour and investigate possible security incidents.

An Intrusion Detection System (IDS) monitors activity and generates alerts when traffic matches defined detection conditions. An Intrusion Prevention System (IPS) can take action against matching traffic, such as dropping packets, when it is deployed in a suitable inline traffic path.

This project uses Suricata in a virtual laboratory to explore network monitoring, custom rule creation, alert generation, packet capture and the requirements for traffic prevention. Wireshark and tcpdump support packet inspection and analysis.

## 1.3 Problem statement

Without effective network monitoring, suspicious traffic may go unnoticed. Administrators need a way to observe network activity, identify selected patterns and review evidence that can support investigation. A detection rule alone does not prevent traffic; prevention also requires the security sensor to be positioned and configured so that it can enforce an action on the traffic path.

This project addresses these needs through a controlled virtual lab in which traffic can be generated, monitored, captured and analysed.

## 1.4 Aim

To design and implement a virtual network monitoring laboratory using Suricata to detect selected suspicious network activities and investigate the configuration and operation of intrusion prevention.

## 1.5 Objectives

The objectives are to:

1. Design a virtual network laboratory using Oracle VirtualBox.
2. Configure Kali Linux as the Suricata monitoring machine.
3. Use the Cybersecurity Lab VM as the second machine for controlled traffic generation and testing.
4. Install and inspect the Suricata configuration.
5. Identify the monitoring interface and configure the appropriate `HOME_NET` value.
6. Create and validate custom rules for selected ICMP and TCP activity.
7. Generate test traffic and inspect Suricata alerts.
8. Capture and analyse network packets using PCAP files, Wireshark and/or tcpdump.
9. Examine Suricata event logs, including EVE JSON.
10. Evaluate what is required to enforce an IPS `drop` action and verify blocking only where inline prevention is correctly configured.

## 1.6 Scope

The project is limited to a controlled VirtualBox laboratory consisting of Kali Linux and a Cybersecurity Lab VM connected to the same Host-only network. The practical work focuses on Suricata, selected custom rules, test traffic, packet captures and event-log analysis.

The project is an educational lab. It does not claim to provide enterprise-grade protection or to have blocked traffic unless an inline IPS test has been completed and supported by evidence.

## 1.7 Tools and technologies

| Tool / technology | Role in the project |
|---|---|
| Kali Linux | Monitoring machine and Suricata host |
| Cybersecurity Lab VM | Second lab machine for generating test traffic |
| Oracle VirtualBox | Runs and connects the virtual machines |
| Host-only networking | Provides an isolated VM-to-VM lab network |
| Suricata | Network IDS/IPS engine |
| Wireshark | Graphical packet inspection and analysis |
| tcpdump | Command-line packet capture and inspection |
| Nmap | Controlled network scanning tests, if used |
| Netcat (`nc`) | Controlled TCP connectivity tests, if used |
| PCAP | Stores captured packet data for later analysis |
| EVE JSON | Stores structured Suricata events |

Only list a tool as used in the final report if you actually used it. If a tool was installed but not used, describe it as available or planned rather than as part of a completed test.

## 1.8 Expected deliverables

- Virtual network lab configuration.
- Suricata configuration and custom rules.
- Evidence of ICMP and TCP detection tests, where completed.
- PCAP files from relevant tests.
- Suricata logs, including EVE JSON where generated.
- Packet-analysis observations.
- IPS configuration and a clearly stated blocking-test outcome.
- Technical documentation and recommendations.

## 1.9 Project success criteria

The project can be considered successful in its detection component when the configured rules load successfully, controlled test traffic is observed by Suricata, and the expected alerts are found in the relevant logs.

The prevention component is successful only when the IPS is connected to an appropriate inline packet path, the blocking rule is loaded, and a controlled test demonstrates that matching traffic is actually blocked. Seeing a `drop` rule in a file or restarting Suricata is not sufficient proof of prevention.

## 1.10 Confirmed lab details

| Item | Confirmed value |
|---|---|
| Cybersecurity Lab VM | `192.168.56.103` |
| Cybersecurity Lab VM Host-only interface | `enp0s3` |
| Kali monitoring VM | `192.168.56.104` |
| Kali Host-only interface | `eth1` |
| VirtualBox network | Host-only |
| IPS queue mechanism | NFQUEUE, queue number `0` |
| Suricata version | [RECORD using `suricata --build-info`] |
| Project test dates | [4/12/2026] |


