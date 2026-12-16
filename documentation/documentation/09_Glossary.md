# Glossary

| Term | Meaning |
|---|---|
| IDS | Intrusion Detection System; monitors activity and alerts on matching suspicious events. |
| IPS | Intrusion Prevention System; can enforce actions such as dropping traffic when deployed inline. |
| Suricata | Open-source network threat detection engine that supports IDS, IPS and network security monitoring. |
| Rule / signature | A set of conditions used to identify particular traffic or events. |
| SID | Signature ID; identifies a Suricata rule. |
| HOME_NET | Suricata variable representing the protected/local network as defined in its configuration. |
| ICMP | Internet Control Message Protocol; used for messages such as echo requests and replies. |
| TCP | Transmission Control Protocol; a connection-oriented transport protocol. |
| Port scan | Activity that probes multiple ports or services to discover which are available. |
| PCAP | Packet-capture file format used to store captured network packets. |
| EVE JSON | Suricata's structured JSON event output. |
| `fast.log` | Human-readable Suricata alert log when enabled. |
| Wireshark | Graphical tool for capturing and analysing network packets. |
| tcpdump | Command-line packet capture and analysis utility. |
| Nmap | Network discovery and security auditing tool; used only against authorised targets in this lab. |
| Netcat (`nc`) | Utility for reading/writing network connections; can be used for controlled TCP tests. |
| Host-only network | VirtualBox network type that connects the host and attached VMs on a private virtual network. |
| Inline mode | Deployment in which traffic passes through a security device/engine that can enforce actions. |
| NFQUEUE | Linux netfilter mechanism that sends selected packets to a userspace queue for processing. |
| `drop` | Suricata rule action intended to drop matching packets in a supported inline IPS deployment. |
| `alert` | Suricata rule action that generates an alert when the rule matches. |
| HOME_NET | A configuration variable used by rules to refer to the protected network. |
| Evidence | Screenshot, log, PCAP or other artefact that supports a documented observation. |
