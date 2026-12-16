# Evidence Register

Use this register to connect each screenshot, log excerpt or packet capture to the activity it supports. Store image evidence in the project's `evidence/` folder, PCAP files in `pcap/`, and relevant logs in `logs/`.

| ID | Evidence filename | What it should demonstrate | Related document | Status |
|---|---|---|---|---|
| E01 | `01-(Cybersecurity-Labvm-ip-address.PNG)` | Both VMs attached to the intended Host-only network | 02 | [ADDED] |
| E02 | `02-(kali-ip-address.PNG)` | Kali interface and IP address | 02, 03 | [ADDED] |
| E03 | `03-(Suricata_Version.PNG)` | Installed Suricata version | 03 | [ ADDED] |
| E04 | `04-config-backup(<Backup of Suricata-yaml file.PNG>)` | BackSSup of `suricata.yaml` | 03 | [ADDED] |
| E05 | `05-(<Configuring Home_net in suricata-yaml.PNG>)` | Actual HOME_NET configuration | 03 | [ADDED] |
| E06 | `06-(<Custom-rules configuration.PNG>)` | Actual custom IDS and IPS rule files | 04 | [ADDED] |
| E07 | `07-rule-validation.png` | Suricata configuration/rule validation output | 03, 04 | [ADDED] |
| E08 | `08-(<ICMP detection.PNG>)` | ICMP test and matching Suricata fast.log alert (SID 1000001) | 05 | SUPPLIED |
| E09 | `09-(<Portscan detection of 4444 in json-1.PNG>)tscan Detection(eve).PNG-fastlog.webp` | TCP port-scan alert visible in fast.log; visible destination port 113 | 05 | SUPPLIED |
| E10 | `10-(<Portscan detection of 4444 in json.PNG>)` | EVE JSON alert for TCP SYN to port 4444, SID 1000002 | 05 | SUPPLIED |
| E11 | `11-(<Tcp.port Capture and Analysis.PNG>)` | Relevant packets in Wireshark | 05 | [ADDED] |
| E12 | `12-(<ICMP detection(Dropped) in Json.PNG>)` | EVE JSON/drop event evidence for ICMP SID 1000010 | 05 | SUPPLIED |
| E13 | `13-(<NFQUEUE rule(temporary firewall).PNG>)` | Actual inline/queue configuration, if implemented | 05, 06 | [ADDED] |

## Evidence handling notes

- Replace `[TO ADD]` with `CAPTURED`, `NOT APPLICABLE` or another accurate status.
- Do not create a screenshot merely to fill a row. Capture genuine output from your own lab.
- Keep screenshots readable and avoid cropping out important command context.
- Do not expose passwords, private keys, personal data or unrelated network traffic.
- Keep original PCAP and log evidence unchanged where possible. Identify cleaned or filtered copies clearly.
- If a test was not completed, state `NOT TESTED`; do not imply that it passed.
