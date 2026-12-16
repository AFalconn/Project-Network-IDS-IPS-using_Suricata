# Network IDS/IPS Project Documentation

This folder contains the written documentation for the **Design and Implementation of a Network Intrusion Detection and Prevention System Using Open-Source Security Tools** project.

## Documentation index

| File | Purpose |
|---|---|
| [01_Project_Overview.md](01_Project_Overview.md) | Background, problem statement, aim, objectives, scope and tools |
| [02_Network_Architecture.md](02_Network_Architecture.md) | Virtual lab design, network layout and traffic flow |
| [03_Installation_and_Configuration.md](03_Installation_and_Configuration.md) | Installation, configuration, interface and logging procedures |
| [04_IDS_IPS_Rules.md](04_IDS_IPS_Rules.md) | Explanation and validation of custom detection/prevention rules |
| [05_Testing_and_Implementation.md](05_Testing_and_Implementation.md) | Repeatable test procedures and expected observations |
| [06_Findings_and_Limitations.md](06_Findings_and_Limitations.md) | Results, limitations, lessons learned and recommendations |
| [07_Evidence_Register.md](07_Evidence_Register.md) | Screenshot and evidence inventory |
| [08_Test_Results_Template.md](08_Test_Results_Template.md) | Template for recording actual test outcomes |
| [09_Glossary.md](09_Glossary.md) | Definitions of project terminology |
| [network-architecture.mmd](network-architecture.mmd) | Editable Mermaid source for the network diagram |

## How to use this documentation

1. Read each document and replace every `TODO` or `[RECORD ...]` field with information collected from your own lab.
2. Check commands and file paths against the configuration on your Kali VM. Do not assume that example paths are the paths currently in use.
3. Add screenshots to the project's `evidence/` folder and give each screenshot a descriptive filename.
4. Record whether each test passed, failed or was not performed. Include the date, test machine, command, observed output and evidence filename.
5. Keep the documentation synchronized with the configuration and rules actually used in the project.

## Lab facts currently established

- Monitoring VM: Kali Linux.
- Test VM: Cybersecurity Lab VM.
- Virtualisation platform: Oracle VirtualBox.
- Network arrangement: both VMs are connected to the same VirtualBox Host-only network.
- IDS/IPS software: Suricata.
- Analysis tools used/planned: Wireshark, tcpdump and PCAP/EVE JSON analysis.
- A cleaned event file named `eve-cleaned.json` is present in the Kali home directory and is being organised into the project logs folder.
- A PCAP named `Amara.pcap` is present in the Kali home directory and is being organised into the project PCAP folder.

The exact VM IP addresses, interface names, Suricata version, active rule syntax and IPS blocking outcome must be recorded from the lab. They are intentionally not invented here.

## Supplied evidence

Four screenshots supplied with the project are included in the package's top-level `evidence/` folder. Their filenames are listed in `07_Evidence_Register.md`. They support the displayed alerts/events; they do not independently establish destination-side packet blocking.
