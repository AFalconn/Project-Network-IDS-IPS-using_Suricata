# 04. IDS and IPS Rules

## 4.1 Purpose of custom rules

Suricata rules describe traffic patterns or events that the engine should match. Depending on the rule action and operating mode, Suricata may generate an alert or take a prevention action.

This project includes work on:
- ICMP detection.
- TCP activity / possible port-scan detection.
- An ICMP blocking rule intended for IPS testing.

The exact rule text must be copied from the rule files currently used by Suricata. Rule examples from earlier planning are not proof that those exact signatures were installed or loaded.

## 4.2 Rule file locations

The custom IDS rules file was located at:

```text
/var/lib/suricata/rules/local.rules
```

The IPS rule file was referred to during the project as `ips.rule` / `ips.rules`. Confirm the exact filename:

```bash
sudo ls -lah /var/lib/suricata/rules/
```

Display the current IDS rules:

```bash
sudo cat /var/lib/suricata/rules/local.rules
```

Display the IPS rules using the exact filename that exists, for example:

```bash
sudo cat /var/lib/suricata/rules/ips.rules
```

If the file is actually named `ips.rule`, use that name instead.

## 4.3 Rule structure

A typical Suricata signature contains:

```text
action protocol source_ip source_port direction destination_ip destination_port (options)
```

The rule options can include a message, signature ID (SID), revision and matching conditions.

Common actions include:

| Action | Meaning |
|---|---|
| `alert` | Generate an alert when the rule matches |
| `drop` | Drop matching traffic when Suricata is operating in a supported inline IPS mode |
| `pass` | Pass matching traffic, subject to rule processing and configuration |

A `drop` rule loaded in passive monitoring mode should not be described as proven packet blocking.

## 4.4 ICMP detection rule

The project includes an ICMP alert rule in the custom IDS rules work.

Document the exact signature below by copying it from `local.rules`:

```suricata
alert icmp any any -> $HOME_NET any (msg:"LAB ALERT: ICMP Ping Detected"; itype:8; sid:1000001; rev:1;)
```

Explain:
- What ICMP traffic the rule matches.
- Whether it applies to all ICMP traffic or a narrower pattern.
- The rule message.
- The SID and revision.
- The expected alert location.

To locate ICMP rules:

```bash
sudo grep -ni 'icmp' /var/lib/suricata/rules/local.rules
```

## 4.5 TCP activity / port-scan detection

The project also includes a TCP detection rule or rules intended to identify TCP activity and possible port scanning.

Paste the exact active signature(s):

```suricata
alert tcp any any -> $HOME_NET 4444 (msg:"LAB ALERT: Suspicious TCP Connection to Port 4444"; flags:S; sid:1000002; rev:1;)
```

Explain:
- Which TCP flags, ports, flow conditions or thresholds are checked.
- What activity is considered suspicious.
- Whether the rule detects a single connection attempt or repeated attempts.
- The rule message, SID and revision.

Search the file:

```bash
sudo grep -niE 'tcp|threshold|detection_filter' \
  /var/lib/suricata/rules/local.rules
```

Do not call a rule a port-scan detector unless its matching conditions actually detect scanning behaviour, such as repeated connection attempts across ports or hosts.

## 4.6 ICMP IPS blocking rule

The project includes an IPS rule intended to block ICMP traffic. Paste the exact rule from the actual IPS rules file:

```suricata
drop icmp any any -> $HOME_NET any (msg:"IPS BLOCK: ICMP Ping Request Blocked"; itype:8; sid:1000010; rev:1;)
```

Record:
- Exact file path and filename.
- Rule action (`drop`, if that is what the active rule uses).
- SID and message.
- Whether Suricata successfully loaded the rule.
- Whether inline mode and packet redirection were configured.
- The result of an actual controlled blocking test.

**Current documentation status:** The rule was discussed and configured as an IPS rule, but a loaded rule or a Suricata restart alone does not prove that packets were blocked. Mark blocking as **not verified** until an inline test demonstrates it.

## 4.7 NFQUEUE rule supplied for the lab

The supplied Linux firewall command is:

```bash
sudo iptables -I INPUT 1 -p icmp --icmp-type echo-request -j NFQUEUE --queue-num 0
```

It queues ICMP echo-request packets entering Kali's `INPUT` chain to queue 0. Suricata must be running in compatible NFQUEUE mode on queue 0 for userspace inspection and enforcement. Since this rule is in `INPUT`, it covers packets destined for Kali; it does not, by itself, intercept traffic forwarded between the two VMs.

## 4.8 Rule validation

Test the Suricata configuration:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

Check the startup/test output for:
- Rule file paths.
- Number of rules loaded.
- Syntax errors.
- Duplicate or invalid SIDs.
- Missing files.
- Fatal configuration errors.


## 4.8 Rule inventory

Complete this table from the actual rule files:

| Purpose | File | Action | SID | Loaded? | Test result |
|---|---|---|---|---|---|
| ICMP detection | `local.rules` | `alert` | `1000001` | [Loaded] | ICMP alert visible in supplied fast.log screenshot |
| TCP connection to port 4444 | `local.rules` | `alert` | `1000002` | [Loaded] | EVE JSON screenshot shows alert for destination port 4444 |
| Port-scan alert | ['local.rules] | `alert` | [100002] | [Loaded] | fast.log screenshot includes a TCP port-scan alert; exact rule not supplied |
| ICMP prevention | [ips.rule] | `drop` | `1000010` | [Loaded] | Suricata `[Drop]` event shown; end-to-end destination blocking not yet independently confirmed |

## 4.9 Safe testing

Run scans and traffic-generation commands only against the project VMs and the isolated lab network. Record the source VM, destination VM, command, time and outcome. Do not run tests against networks or systems without permission.
