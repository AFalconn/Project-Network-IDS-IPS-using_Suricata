# Lab setup notes

## Virtual machines
- Monitoring VM: Kali Linux
- Testing VM: Cybersecurity Lab VM
- VirtualBox network type: Host-Only
- Host-only network name: ens0p3

## Network details
| Machine | Interface name | Host-only IP address |
|---|---|---|
| Kali Linux | eth1 | 192.168.56.104 |
| Cybersecurity Lab VM |enp0s3 | 192.168.56.103 |

## Software versions
- Kali Linux version: 2026.2
- Suricata version: 8.0.8 RELEASE
- Wireshark version: Wireshark 4.6.9.
- tcpdump version: tcpdump version 4.99.6

## Configuration
- Suricata configuration path: /etc/suricata/suricata.yaml
- `default-rule-path`: /var/lib/suricata/rules
- `HOME_NET`: [192.168.56.0/24]
- Local rules file path: /var/lib/suricata/rules/local.rules

## Connectivity test
- Ping command used: ping -c4 192.168.56.104
- Result: Actual successful ping result recorded
