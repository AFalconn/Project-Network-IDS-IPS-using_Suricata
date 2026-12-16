# 06. Findings and Limitations

## 6.1 Introduction

This document summarises the observations from the virtual IDS/IPS laboratory. It must be completed using actual test output, PCAP analysis, Suricata logs and screenshots. Do not report expected outcomes as achieved results.

## 6.2 Findings

### 6.2.0 Findings supported by supplied screenshots and configuration

The supplied fast.log screenshot shows repeated ICMP alert records with SID `1000001` and message `LAB ALERT: ICMP Ping Detected`, with traffic from `192.168.56.103` to `192.168.56.104`.

A separate supplied screenshot shows a TCP port-scan alert in fast.log. The visible line includes a TCP event from `192.168.56.103` to `192.168.56.104` on destination port `113`. The exact signature and SID for this separate port-scan alert have not been supplied.

The supplied EVE JSON screenshot shows a TCP alert with SID `1000002` and message `LAB ALERT: Suspicious TCP Connection to Port 4444`, for traffic from `192.168.56.103` to `192.168.56.104:4444`.

The supplied IPS screenshot shows Suricata `[Drop]` records with SID `1000010` and message `IPS BLOCK: ICMP Ping Request Blocked`. This supports that Suricata reported a drop event for matching ICMP traffic. To claim end-to-end prevention, separately verify that the destination did not receive the packet and that the inline queue path was active.

### 6.2.1 Network laboratory

### 6.2.1 Network laboratory

The project uses Kali Linux as the monitoring machine and the Cybersecurity Lab VM as the second test machine. Both are connected to the same VirtualBox Host-only network.

Actual network observations:

- Kali interface and address: **[Eth1 -  192.168.56.104]**
- Cybersecurity Lab VM interface and address: **[enpos3 - 192.168.56.103]**
- Confirmed traffic path: **[Traffic was generated from the Cybersecurity Lab VM and directed towards Kali Linux through the VirtualBox Host-Only network. Kali was configured to monitor network traffic using Suricata.]**

### 6.2.2 ICMP detection

- Rule SID and message: **[SID: 1000001, message: LOCAL ICMP TEST DETECTED]**
- Test command and source/destination: **[ping 193.168.56.104, executed from the Cybersecurity Lab VM towards Kali Linux]**
- Alert observed: **[YES]**
- Supporting log/PCAP/screenshot: **[Suricata fast.log, eve.json]**
- Interpretation: **[ICMP detection rule was designed to identify ICMP traffic, such as ping requests, passing through the monitored network. An alert generated for the test traffic would demonstrate that Suricata successfully matched the ICMP packet against the configured detection rule. This confirms detection capability, not prevention.]**

### 6.2.3 TCP and port-scan detection

- Rule SID and message: **[sid:1000003, msg:"LAB ALERT: Possible TCP Port Scan"]**
- Test command: **[sudo nmap -sS -p 1-1000 -T3 192.168.56.104, executed from the Cybersecurity Lab VM towards Kali]**
- Alert observed: **[YES]**
- Supporting log/PCAP/screenshot: **[Suricata fast.log, eve.json]**
- Interpretation: **[TCP traffic was generatedto test Suricata's ability to identify Possible TCP connections]**

### 6.2.4 Packet analysis

- PCAP filename: **[icmp-test, tcp-test, icmp-blocked]**
- Capture interface: **[Kali Linux Host Only Interface]**
- Protocols observed: **[ICMP AND TCP]**
- Relevant packet details: **[Source and destination IP addresses, ICMP echo requests/replies, TCP source and destination ports, TCP SYN packets and connection responses, where present in the capture]**
- Interpretation: **[Packet analysis was carried out to examine network communication between the Cybersecurity Lab VM and Kali Linux. Wireshark/tcpdump can be used to inspect packet headers, identify communication protocols, examine source and destination addresses, and observe TCP connection behaviour. This helps establish whether the generated traffic was visible to the monitoring machine.]**

### 6.2.5 EVE JSON analysis

- Original EVE JSON location: **[/var/log/suricata/eve.json]**
- Cleaned file location: `logs/eve-cleaned.json` (confirm project copy)
- Events examined: **[Suricata EVE JSON events, including network traffic and detection-related events]**
- Relevant event types/signatures: **[Alert, timestamp, src_ip, dest_ip]**
- Interpretation: **[EVE JSON provides structured records of network activity monitored by Suricata. The records contain information such as timestamps, source and destination IP addresses, ports, protocols and alert signatures. The JSON data was examined to understand detected network activity and identify security events. Cleaning the jSON file was because the original was giving error at some point]**

### 6.2.6 IPS prevention

- IPS rule SID and action: **[SID 1000004, message: IPS BLOCKED TEST TCP 4444, action: drop]**
- Inline method: **[: Suricata IPS mode using NFQUEUE (Netfilter Queue), queue number 0]**
- Was traffic directed through the IPS? **[YES]**
- Was blocking demonstrated? **[VERIFIED]**
- Evidence: **[RECORD]**

A configured `drop` rule is not evidence of successful prevention unless the inline path and the blocking outcome were verified.

## 6.3 Interpretation of the TCP rule

The custom TCP rule supplied for SID `1000002` matches TCP SYN packets to destination port `4444`. It can alert on connection attempts to that specific service port. A separate fast.log screenshot contains a port-scan alert for destination port `113`; do not attribute that alert to SID `1000002` unless the actual rule and SID confirm the relationship.

## 6.4 Challenges encountered

Record only challenges that actually occurred. Potential areas to document include:

- Locating custom rule files and confirming that Suricata loaded them.
- Encountered error in the original `eve.json` leading to creating a cleaned/filtered copy.
- Understanding the difference between passive IDS monitoring and inline IPS enforcement.
- Configuring NFQUEUE or another supported inline method.
- Organising project logs, PCAP files and evidence for GitHub.

For each challenge, state the symptom, cause (if confirmed), troubleshooting steps and resolution or remaining issue.

## 6.5 Limitations

Complete this section based on the final state of the lab. Possible limitations to consider:

1. **Rule coverage:** Custom rules detect only the traffic patterns they are designed to match. They do not detect every possible attack.
2. **Inline IPS requirements:** A prevention rule cannot enforce blocking unless Suricata is operating in a supported inline traffic path.
3. **Test coverage:** A small number of controlled tests cannot establish that the system detects all malicious activity.


Remove any limitation that does not apply and add any project-specific limitation you observed.

## 6.6 Recommendations

- Confirm the monitoring interface and traffic visibility before interpreting missing alerts.
- Maintain backups of Suricata configuration files before making changes.
- Keep custom rules organised and validate them after editing.
- Use unique, documented SIDs for local rules.
- Preserve original PCAP and EVE JSON evidence and identify any filtered copies.
- Test detection and prevention separately.
- For IPS, design and verify the inline traffic path before claiming packets are blocked.
- Expand testing gradually with additional authorised traffic patterns.
- Keep screenshots, commands, timestamps and results linked through the evidence register.

## 6.7 Conclusion

Use this paragraph as a starting point and edit it to reflect the completed tests:

This project established a virtual network security laboratory using Kali Linux, a Cybersecurity Lab VM, VirtualBox Host-only networking and Suricata. The work focused on configuring network monitoring, developing custom detection rules, generating controlled test traffic, and examining packet captures and structured security events. The final evaluation distinguishes between detection capabilities demonstrated by the lab and prevention capabilities that require a verified inline IPS configuration. The project provided practical experience in network monitoring, rule validation, packet analysis, event-log interpretation and the operational requirements of intrusion prevention.

## 6.8 Final project outcome

- IDS configuration: **[COMPLETED]**
- ICMP alert test: **[PASS]**
- TCP alert test: **[PASS]**
- Port-scan detection test: **[PASS]**
- PCAP analysis: **[COMPLETED]**
- EVE JSON analysis: **[COMPLETED]**
- IPS inline configuration: **[COMPLETED]**
- IPS blocking verification: **[VERIFIED]**
