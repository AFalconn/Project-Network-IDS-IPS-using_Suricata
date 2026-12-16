# Network Intrusion Detection and Prevention System (IDS/IPS)

## Project overview
This project demonstrates a small virtual network security lab using **Kali Linux**, **Suricata**, **Wireshark**, **tcpdump**, and **VirtualBox**. A second lab VM generates test traffic so that Suricata can detect selected network events and, in a controlled test, demonstrate traffic blocking with NFQUEUE.

## Objectives
- Build an isolated VirtualBox network for testing.
- Configure Suricata to monitor the lab network.
- Create custom rules for ICMP, TCP SYN, and repeated TCP SYN activity.
- Generate controlled test traffic and review Suricata alerts.
- Capture and inspect packets with tcpdump and Wireshark.
- Demonstrate a limited IPS blocking rule in the lab.

## Lab environment
| Component | Role |
|---|---|
| Kali Linux | Monitoring machine running Suricata |
| Cybersecurity Lab VM | Test machine generating traffic |
| VirtualBox Host-only network | Isolated lab network |
| Suricata | Network IDS / controlled IPS demonstration |
| tcpdump | Packet capture |
| Wireshark | Packet inspection |

> Replace this table if your final lab setup differs. Record your actual interface names, IP addresses, and software versions in `documentation/lab-setup.md`.

## Repository structure
```text
Network-IDS-IPS-Project/
├── configuration/
│   └── local.rules
├── documentation/
│   ├── lab-setup.md
│   └── project-report-template.md
├── evidence/
│   ├── screenshots/
│   ├── alert-logs/
│   └── packet-captures/
└── results/
    └── findings-template.md
```

## Getting started
1. Configure both virtual machines to use the same VirtualBox Host-only network.
2. Back up the original Suricata configuration before editing it.
3. Identify the Host-only interface and IP addresses on both VMs.
4. Set `HOME_NET` in `/etc/suricata/suricata.yaml` to the actual lab subnet.
5. Place the rules from `configuration/local.rules` in the directory configured by `default-rule-path`.
6. Add `local.rules` under `rule-files` in `suricata.yaml`.
7. Validate the configuration:
   ```bash
   sudo suricata -T -c /etc/suricata/suricata.yaml -v
   ```
8. Run controlled tests from the test VM and save screenshots, logs, and PCAP files in the matching `evidence/` folders.
9. Record only results that you actually observed in `results/findings-template.md`.

## Custom rules
The starter rules in `configuration/local.rules` use the following SIDs:
- `1000001`: ICMP echo request detection.
- `1000002`: TCP SYN detection.
- `1000003`: repeated TCP SYN activity that may indicate scanning.
- `1000004`: controlled IPS test for TCP destination port 4444.

The first three rules are alert rules. The fourth is a `drop` rule intended only for a carefully controlled NFQUEUE lab demonstration. Do not use it as a production firewall policy.

## Evidence to add
- Screenshots: configuration backup, network addresses, Suricata validation, alerts, and Wireshark analysis.
- Alert logs: relevant `fast.log` excerpts and selected `eve.json` events.
- Packet captures: ICMP, TCP, and port-scan PCAP files.
- Results: actual test procedure, expected outcome, observed outcome, and any limitations.

## Safety and privacy
- Test only against virtual machines and systems you own or are authorised to assess.
- Keep the lab isolated. Do not run scans against public or third-party systems.
- The NFQUEUE test changes firewall packet handling. Use only in the isolated lab, remove the temporary iptables queue rule after testing, and verify it has been removed.
- Review PCAPs and logs before publishing. They may contain IP addresses or other information you do not want to share.
- Do not claim that detection or blocking succeeded unless your logs and test evidence confirm it.

## Project status
This repository is a starter workflow. Add your own screenshots, logs, packet captures, actual network values, and findings as you complete the practical work.
# Network-IDS-IPS-Suricata-Project
