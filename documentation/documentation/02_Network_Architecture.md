# 02. Network Architecture

## 2.1 Overview

The laboratory uses two virtual machines hosted in Oracle VirtualBox:

- **Kali Linux:** the monitoring machine hosting Suricata.
- **Cybersecurity Lab VM:** the second machine used to generate controlled test traffic.

Both virtual machines are connected to the same VirtualBox Host-only network. This provides a private network for communication between the VMs without requiring the test traffic to be sent across a physical external network.

## 2.2 Logical architecture

The diagram below is a logical representation of the lab. Confirm the actual IP addresses, interface names and traffic path in VirtualBox and inside each VM before treating it as the final as-built diagram.

```mermaid
flowchart TB
    subgraph VB["Oracle VirtualBox"]
      subgraph NET["Host-only network"]
        TEST["Cybersecurity Lab VM<br/>Test traffic source"]
        KALI["Kali Linux VM<br/>Monitoring machine"]
        SUR["Suricata IDS/IPS"]
        LOG["fast.log / eve.json"]
        PCAP["PCAP capture<br/>Wireshark / tcpdump"]
        TEST <-->|"Lab network traffic"| KALI
        KALI --> SUR
        SUR --> LOG
        KALI --> PCAP
      end
    end
```

**Important:** This diagram shows the monitoring relationship at a logical level. It does not prove that Kali is operating as an inline IPS gateway. A sensor connected to the same Host-only network may observe traffic only if the traffic is delivered to its interface (for example, traffic addressed to Kali, traffic routed through Kali, or traffic mirrored to it). Ordinary unicast traffic between two other endpoints is not automatically visible to a third VM on a switched virtual network.

## 2.3 Machine roles

### Kali Linux – monitoring machine

Kali Linux hosts Suricata and the analysis tools. Its responsibilities include:

- Identifying the active Host-only interface.
- Configuring Suricata to monitor the intended interface.
- Loading the project rules.
- Recording alerts and events.
- Capturing packets for analysis.
- Reviewing logs and documenting test outcomes.

### Cybersecurity Lab VM – test machine

The Cybersecurity Lab VM is the second machine in the isolated test environment. It can be used to generate controlled traffic such as ICMP echo requests or TCP connection attempts, provided the relevant tools are available and the tests are authorised.

Record the exact commands used and the source/destination addresses for each test.

## 2.4 Network configuration record

Complete this table using the output from the VMs. Do not guess addresses or interface names.

| Item | Actual value |
|---|---|
| VirtualBox network type | Host-only |
| VirtualBox Host-only network name | [ens0p3] |
| Kali interface | `eth1` (Host-only) |
| Kali IPv4 address/prefix | `192.168.56.104` (prefix not supplied) |
| Cybersecurity Lab VM interface | `enp0s3` (Host-only) |
| Cybersecurity Lab VM IPv4 address/prefix | `192.168.56.103` (prefix not supplied) |
| Suricata `HOME_NET` | |
| Suricata monitoring interface | `eth1` (Kali Host-only interface) |

Useful commands:

On Kali:

```bash
ip -br addr
ip route
ip link
```

On the Cybersecurity Lab VM, run the equivalent commands supported by that operating system:

```bash
ip -br addr
ip route
```

On Kali, inspect the configured HOME_NET:

```bash
grep -n 'HOME_NET' /etc/suricata/suricata.yaml
```

## 2.5 Traffic flow and monitoring considerations



For an inline IPS test, the traffic must pass through the IPS enforcement point. The IPS must be connected to the relevant packet path and configured with an appropriate inline mechanism. With NFQUEUE, a firewall rule must send the relevant packets to the configured queue and Suricata must listen to that queue. Starting Suricata in queue mode without directing packets to the queue does not place it in the traffic path.

Record which mode was actually used:

- [ ] Passive IDS monitoring
- [ ] Inline IPS using NFQUEUE


## 2.6 Confirmed lab addressing

- Cybersecurity Lab VM: `192.168.56.103`, interface `enp0s3`.
- Kali Linux: `192.168.56.104`, interface `eth1`.
- Both interfaces are attached to the VirtualBox Host-only network.

The supplied architecture is a logical representation. Confirm the exact packet path before describing Kali as an inline gateway.

## 2.7 Network diagram file

The editable Mermaid source is supplied as `network-architecture.mmd` in this documentation folder. It can be opened or pasted into a Mermaid-compatible editor. Update it to reflect the actual interfaces, IP addresses and traffic path before submitting the project.
