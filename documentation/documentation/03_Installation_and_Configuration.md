# 03. Installation and Configuration

## 3.1 Purpose

This document records the installation and configuration steps used to prepare Suricata on Kali Linux. Commands below are examples for the lab. 

## 3.2 Record the environment

On Kali, collect:

```bash
cat /etc/os-release
suricata --build-info | head
ip -br addr
ip route
```

Record the output or capture screenshots. Fill in:

- Kali release: **["2026.2"]**
- Suricata version: **[8.0.8 RELEASE]**
- Monitoring interface: **[eth1]**
- Kali Host-only IPv4 address: **[192.168.56.104]**
- Cybersecurity Lab VM IPv4 address: **[192.168.56.103]**

## 3.3 Installation

If Suricata was installed from Kali's package repositories, the usual package commands are:

```bash
sudo apt update
sudo apt install suricata
```

Check the installation:

```bash
suricata --build-info
suricata --version
```

If Suricata was already installed, document the version actually present rather than repeating the installation.

## 3.4 Back up the main configuration before editing

The common package configuration path is `/etc/suricata/suricata.yaml`. Verify that it exists:

```bash
ls -l /etc/suricata/suricata.yaml
```

Create a timestamped backup:

```bash
sudo cp -a /etc/suricata/suricata.yaml \
  "/etc/suricata/suricata.yaml.backup-$(date +%Y%m%d-%H%M%S)"
```

Confirm the backup:

```bash
ls -l /etc/suricata/suricata.yaml*
```

Record the backup filename in your project notes.

## 3.5 Identify the monitoring interface

Run:

```bash
ip -br addr
ip route
```

Identify the interface connected to the VirtualBox Host-only network.

Record:


Kali Linux
- Interface name: **[eth1]**
- IPv4 address/prefix: **[192.168.56.104]**
- How the interface was identified: **[Host-only]**

## 3.6 Configure HOME_NET

`HOME_NET` tells Suricata which IP range or hosts are considered the protected/local network for rules that use this variable.

Inspect the setting:

```bash
grep -n 'HOME_NET' /etc/suricata/suricata.yaml
```


```text
HOME_NET: [192.168.56.0/24]
```



## 3.7 Rule files and rule paths

The project work has referenced a custom rules file at:

```text
/var/lib/suricata/rules/local.rules
```

The IPS rules filename/path is found `/var/lib/suricata/rules/ips.rules`.

Inspect the rule directory:

```bash
sudo ls -lah /var/lib/suricata/rules/
```

Inspect the configured `default-rule-path` and `rule-files` entries:

```bash
grep -nE 'default-rule-path|rule-files|local.rules|ips.rules|suricata.rules' \
  /etc/suricata/suricata.yaml
```

Record the exact path and filename of each rules file. Ensure the rules are included in Suricata's `rule-files` configuration or loaded explicitly by the command used to start Suricata.

## 3.8 Validate configuration and rules

A common validation command is:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```


## 3.9 Start Suricata in IDS mode

The interface name must be replaced with the actual monitoring interface:

```bash
sudo suricata -c /etc/suricata/suricata.yaml -i eth1
```

Check the process:

```bash
pgrep -a suricata
```

Check the log directory:

```bash
sudo ls -lah /var/log/suricata/
```

Depending on the configuration, logs commonly include `fast.log` and `eve.json`. Confirm the actual `default-log-dir` and enabled outputs in `suricata.yaml`.

## 3.10 EVE JSON and cleaned log

EVE JSON is Suricata's structured event output. The raw log is commonly named `eve.json`, but its actual location is determined by the Suricata configuration.

Locate it:

```bash
sudo find /var/log/suricata -maxdepth 2 -type f -name 'eve.json' -print
```

A cleaned or filtered copy named `eve-cleaned.json` is present in the Kali home directory as part of this project workflow.

```text
Network-IDS-IPS/logs/eve-cleaned.json
```

Example:

```bash
mkdir -p ~/Network-IDS-IPS/logs
cp -v ~/eve-cleaned.json ~/Network-IDS-IPS/logs/
```


## 3.11 PCAP organisation

A PCAP file named `Amara.pcap` is present in the Kali home directory. After verifying that it is the capture intended for this project, place a copy in:

```text
Network-IDS-IPS/pcap/
```

Example:

```bash
mkdir -p ~/Network-IDS-IPS/pcap
cp -v ~/Amara.pcap ~/Network-IDS-IPS/pcap/
```

Record how the capture was created, what traffic it contains and which test it supports. Avoid including unrelated or sensitive traffic.

## 3.12 Important distinction: IDS versus IPS

Running Suricata with an interface capture option such as `-i <INTERFACE>` is commonly used for passive monitoring. A `drop` action in a rule does not automatically block packets in passive IDS mode.

For NFQUEUE-based inline IPS, the relevant firewall must enqueue the traffic and Suricata must listen on the same queue (for example, queue 0 if that is the configured queue). The exact firewall chain and direction depend on the network topology. Do not apply queue rules blindly on a remote or production machine.

The project discussion established that restarting Suricata does not, by itself, activate blocking. The IPS test must demonstrate that packets are actually traversing the inline enforcement path.

## 3.13 Confirmed NFQUEUE command

The project supplied the following iptables command to send ICMP echo-request packets arriving at the Kali INPUT chain to NFQUEUE queue 0:

```bash
sudo iptables -I INPUT 1 -p icmp --icmp-type echo-request -j NFQUEUE --queue-num 0
```

This inserts a rule at the top of the `INPUT` chain. It queues matching ICMP echo-request packets for userspace processing. Suricata must also be started in a compatible NFQUEUE IPS mode and listen on queue 0. Confirm the actual Suricata command/service used and verify that the firewall rule and queue counters are active.

Because this rule is in the Kali `INPUT` chain, it applies to packets destined for Kali itself. It does not automatically place Kali inline for all traffic between the two VMs.

## 3.14 Configuration summary

| Setting | Actual project value |
|---|---|
| Suricata version | [8.0.8 RELEASE] |
| Main configuration | `/etc/suricata/suricata.yaml` |
| Monitoring interface | `eth1` (Host-only) |
| HOME_NET |  lab hosts are `192.168.56.103` and `192.168.56.104` |
| Local IDS rules path |  `/var/lib/suricata/rules/local.rules` |
| IPS rules path | [/var/lib/suricata/rules/ips.rules] |
| Log directory | [/var/log/suricata] |
| EVE JSON path | [/var/log/suricata/eve.json] |
| PCAP project path | `Network-IDS-IPS/pcap/` |
| Operating mode tested | ['IDS alerts observed; NFQUEUE IPS drop events shown'] |
