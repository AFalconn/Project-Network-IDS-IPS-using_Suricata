# 05. Testing and Implementation

## 5.1 Testing objective

Testing checks whether Suricata observes the intended lab traffic, whether the custom IDS rules generate the expected alerts, whether packet captures contain the test traffic and whether an inline IPS rule actually prevents matching traffic.

Perform tests only between the authorised VirtualBox lab machines.

## 5.2 Confirmed test endpoints

| Machine | Host-only interface | IP address |
|---|---|---|
| Cybersecurity Lab VM | `enp0s3` | `192.168.56.103` |
| Kali Linux | `eth1` | `192.168.56.104` |

## 5.3 Pre-test checklist

Before each test:

- [ ] Both VMs are running.
- [ ] Both VMs are connected to the intended Host-only network.
- [ ] The source and destination IP addresses have been recorded.
- [ ] The Kali monitoring interface has been identified.
- [ ] Suricata configuration validation has completed successfully.
- [ ] The intended custom rules are loaded.
- [ ] The Suricata log directory is known.
- [ ] A test time and evidence filename have been selected.

Useful commands:

On each VM:

```bash
ip -br addr
ip route
```

On Kali:

```bash
pgrep -a suricata
sudo ls -lah /var/log/suricata/
```

## 5.3 Test 1 – ICMP detection

**Purpose:** Determine whether Suricata detects the ICMP traffic covered by the custom ICMP alert rule.

1. Start Suricata in the intended IDS monitoring mode on Kali.
2. Confirm that the test traffic is visible on the monitored interface.
3. From the Cybersecurity Lab VM, send ICMP echo requests to the intended lab destination.
4. Review `fast.log` and/or EVE JSON for the matching alert.
5. Save a screenshot and record the result.

Example traffic command, using the actual Kali lab IP:

```bash
ping -c 4 192.168.56.104
```

On Kali, inspect alerts:

```bash
sudo tail -n 50 /var/log/suricata/fast.log
```

Inspect EVE JSON:

```bash
sudo tail -n 30 /var/log/suricata/eve.json
```

Replace the example log paths if the configuration uses a different location.

**Expected observation:** If the packets reach the monitored interface and match the loaded rule, Suricata should generate the configured alert. If no alert appears, investigate interface selection, traffic visibility, rule loading, HOME_NET and log output before concluding that detection failed.

Result: **[PASS / FAIL / NOT TESTED]**

Evidence: **[FILENAME IN evidence/]**

## 5.4 Test 2 – TCP connection / detection

**Purpose:** Check whether the custom TCP rule matches the TCP traffic it was designed to detect.

Use a controlled destination and port on the lab VM. If Netcat is used, start a listener on the destination VM:

```bash
nc -lvnp 4444
```

Then, from the other lab VM, attempt a connection to the destination's actual IP:

```bash
nc -vz 192.168.56.104 4444
```

The listener command opens a TCP listener on port 4444; the client command tests connectivity. These commands do not, by themselves, constitute a port scan.

Check Suricata alerts:

```bash
sudo tail -n 50 /var/log/suricata/fast.log
```

Record whether the traffic matched the actual custom TCP rule.

Result: **[PASS]**

Evidence: **[Portscan Detectio of 4444 in json.png]**

## 5.5 Test 3 – Controlled TCP port-scan detection

**Purpose:** Determine whether the configured rule detects the scanning pattern it was designed to match.

If Nmap is available, perform a limited scan against only the Cybersecurity Lab VM or Kali VM within the isolated lab:

```bash
nmap -sS -p 1-100 192.168.56.104
```

Review the alerts:

```bash
sudo tail -n 100 /var/log/suricata/fast.log
```

Also inspect relevant EVE JSON events. Record the scan command, target, number/range of ports, rule SID and whether the expected alert appeared.

A scan command completing successfully does not prove Suricata detected it. Detection must be confirmed in Suricata's output.

Result: **[PASS]**

Evidence: **[Portscan Detection]**

## 5.6 Test 4 – PCAP capture and packet analysis

**Purpose:** Preserve test traffic for repeatable inspection.

A packet capture can be made on Kali using the actual monitoring interface:

```bash
sudo tcpdump -i <INTERFACE> -w ~/Network-IDS-IPS/pcap/icmp-test.pcap
```

Stop the capture with `Ctrl + C` after the test traffic has been generated.

Read packet summary:

```bash
tcpdump -nn -r ~/Network-IDS-IPS/pcap/tcp-test.pcap
```

Open the capture in Wireshark and inspect:
- Source and destination IP addresses.
- Protocol.
- ICMP type/code or TCP flags as relevant.
- Packet timestamps.
- Whether the packets correspond to the test that was run.

The file `Amara.pcap` is present in the Kali home directory. Confirm its contents and origin before identifying it as evidence for a particular test.

Result: **[PASS]**

Evidence: **[PCAP filename and screenshot filename]**

## 5.7 Test 5 – EVE JSON log analysis

**Purpose:** Examine Suricata's structured event output.

Locate the configured EVE JSON file. A common location is:

```text
/var/log/suricata/eve.json
```

Inspect recent records:

```bash
sudo tail -n 20 /var/log/suricata/eve.json
```

If `jq` is installed, format the JSON:

```bash
sudo jq '.' /var/log/suricata/eve.json | less
```

A filtered copy named `eve-cleaned.json` is part of the project files. Document the exact filtering/cleaning command used to create it. Do not alter the original evidence without retaining an original copy.

When analysing an alert event, record fields that are present, such as:
- `timestamp`
- `event_type`
- `src_ip`
- `dest_ip`
- `proto`
- `alert.signature`
- `alert.signature_id`
- `alert.action`

Not every event contains every field. Only report fields that are present in the actual record.

Result: **[PASS]**

Evidence: **[FILENAME IN logs/ and screenshot filename]**

## 5.8 Test 6 – IPS blocking verification

**Purpose:** Determine whether the ICMP prevention rule actually blocks matching traffic.

A rule with the `drop` action must be processed in a supported inline IPS mode. Passive interface monitoring does not automatically enforce packet drops.

For NFQUEUE-based IPS, the relevant packets must be directed into the queue by the firewall and Suricata must listen on the same queue. Starting Suricata with queue mode but without a matching firewall queue rule does not ensure packets reach Suricata.

Before testing, document:
- Inline method: **[RECORD]**
- Queue number, if NFQUEUE is used: **[RECORD]**
- Firewall chain and rule used to enqueue traffic: **[RECORD]**
- Suricata command/service mode: **[RECORD]**
- Exact loaded `drop` rule and SID: **[RECORD]**

Verify firewall rules and counters if using iptables:

```bash
sudo iptables -vnL
```

Then run a controlled ICMP test between the lab VMs and check:
- Whether the packets were sent.
- Whether the destination received them.
- Whether the firewall/queue counters changed.
- Whether Suricata recorded the expected drop event.
- Whether the result is repeatable.

**Do not claim that blocking worked solely because a `drop` rule exists or Suricata restarted.**

Result: **[VERIFIED BLOCK]**

Evidence: **[FILENAME IN evidence/]**

## 5.9 Test summary

Complete the table using actual observations:

| Test | Expected observation | Actual observation | Status | Evidence |
|---|---|---|---|---|
| ICMP detection | Matching alert | [RECORD] | [PASS/FAIL/NOT TESTED] | [FILE] |
| TCP detection | Matching alert | [RECORD] | [PASS/FAIL/NOT TESTED] | [FILE] |
| Port-scan detection | Scan alert | [RECORD] | [PASS/FAIL/NOT TESTED] | [FILE] |
| PCAP analysis | Relevant packets visible | [RECORD] | [PASS/FAIL/NOT TESTED] | [FILE] |
| EVE JSON analysis | Relevant event fields present | [RECORD] | [PASS/FAIL/NOT TESTED] | [FILE] |
| IPS blocking | Matching traffic blocked inline | [RECORD] | [VERIFIED/NOT VERIFIED] | [FILE] |

## 5.10 Reproducibility

For every test, retain enough information for another person to repeat it: date/time, source and destination VM, IP addresses, command, rule SID, relevant log excerpt, PCAP filename and screenshot. Redact sensitive information before publishing.
