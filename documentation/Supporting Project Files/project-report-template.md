# Project report template

## 1. Introduction
The project demonstrates how network monitoring, custom detection rules and intrusion prevention techniques can help identify and respond to potentially malicious network activities. We established a virtual network laboratory where network traffic can be monitored, captured, analysed and inspected for suspicious activities. Suricata was deployed on Kali Linux as the primary network intrusion detection tool, while a second virtual machine, Cybersecurity Lab VM, was used to generate network traffic for testing

## 2. Problem statement
Computer networks are constantly exposed to security threats, including unauthorised access attempts, port scanning, suspicious connections and other malicious network activities.

Therefore, organisations require monitoring solutions capable of inspecting network packets, identifying suspicious patterns and generating alerts when potentially harmful activities occur.

Without effective network monitoring, these activities may go unnoticed, potentially resulting in data compromise, service disruption and unauthorised access to network resources.

## 3. Objectives
1. Design and configure a virtual network monitoring laboratory using Oracle VirtualBox.

2. Deploy Kali Linux as the monitoring machine and Cybersecurity Lab VM as the testing machine.

3. Install and configure Suricata as the primary Network Intrusion Detection and Prevention System.

4. Configure the network interface and HOME_NET variable for accurate traffic monitoring.

5. Create and configure custom Suricata detection rules.

6. Generate test network traffic, including ICMP and TCP traffic, to evaluate detection capabilities.

7. Investigate suspicious network activities, including port scanning and connections involving port 4444.

8. Capture and analyse network packets using Wireshark and tcpdump.

9. Examine Suricata alerts and event logs to understand detected network activities.

10. Explore intrusion prevention using custom blocking rules and inline packet-processing techniques.

11. Document the implementation process, test results, limitations and recommendations.

## 4. Lab architecture
The laboratory was implemented using Oracle VirtualBox, which provided the virtualisation environment for deploying and connecting the two virtual machines.

4.1 Virtual Machines and Their Roles

Machine 1: Kali Linux (Monitoring Machine)

Kali Linux served as the primary monitoring machine. It hosted Suricata, Wireshark and tcpdump.

Its responsibilities included:

Monitoring network traffic.

Inspecting packets passing through the monitored interface.

Detecting suspicious network activities using Suricata.

Generating alerts based on configured detection rules.

Capturing and analysing packets using Wireshark and tcpdump.

Recording network events in Suricata log files.

Machine 2: Cybersecurity Lab VM (Testing Machine)

Cybersecurity Lab VM served as the traffic-generation and testing machine.

Its responsibilities included:

Generating network traffic towards the monitoring environment.

Performing connectivity tests.

Generating ICMP and TCP traffic.

Supporting port-scanning and network detection tests.

Testing network communication involving port 4444.

4.2 Virtual Network Configuration

The two virtual machines were configured using a VirtualBox Host-Only Network to establish communication within an isolated virtual laboratory.

This arrangement allowed the machines to communicate without requiring the test traffic to pass through a public network.

The actual network interfaces, IP addresses and confirmed traffic path should be recorded from the final lab configuration.

Network diagram:

Cybersecurity Lab VM (Traffic Generator)
|
| Host-Only Virtual Network
|
Kali Linux (Suricata Monitoring Machine)
|
| Packet inspection
|
Suricata + Wireshark + tcpdump
|
|
Alerts, EVE JSON and Packet Capture Logs

## 5. Tools and technologies
1. Kali Linux

Kali Linux was used as the monitoring operating system. It provided the environment for installing and running Suricata, Wireshark and tcpdump.

2. Cybersecurity Lab VM

Cybersecurity Lab VM was used as the testing environment to generate network traffic and simulate activities for evaluating the detection capabilities of the monitoring machine.

3. Suricata

Suricata is an open-source network threat detection engine capable of functioning as an Intrusion Detection System (IDS), Intrusion Prevention System (IPS) and Network Security Monitoring (NSM) tool.

In this project, Suricata was used to:

Inspect network traffic.

Apply custom detection rules.

Identify suspicious ICMP and TCP activities.

Generate security alerts.

Record network events in EVE JSON and other log files.

Explore inline intrusion prevention using blocking rules.

4. ireshark

Wireshark is a network protocol analyser used to capture and inspect network packets.

It was used to examine packet details, communication between the virtual machines, network protocols and traffic generated during the laboratory tests.

5. tcpdump

tcpdump is a command-line packet capture tool used to capture and inspect network traffic.

It provided an additional method of observing network packets and verifying traffic generated during testing.

6. Oracle VirtualBox

Oracle VirtualBox provided the virtualisation environment for running the two virtual machines and configuring their network communication through a Host-Only Network.

## 6. Implementation
1. Suricata Configuration Backup

Before modifying the Suricata configuration, a backup of the original configuration was planned/performed to preserve the default settings and allow recovery if configuration errors occurred.

The main configuration file used was:

/etc/suricata/suricata.yaml

A backup should be retained before making changes to the original configuration.

2. Network Configuration

The virtual machines were configured to communicate through a VirtualBox Host-Only Network.

The network interface on Kali Linux was identified and used as the monitoring interface for Suricata.

The actual interface name and IP addresses must be inserted from the laboratory screenshots or command outputs.

3. HOME_NET Configuration

The HOME_NET variable in the Suricata configuration was used to define the internal network that the monitoring system should recognise as its protected network.

This setting is important because Suricata uses network variables to determine how rules involving internal and external traffic are evaluated.

The actual HOME_NET value should match the Host-Only network subnet used in the laboratory.

4. Custom Rule Configuration

Custom Suricata rules were created to identify selected network activities during testing.

The rules were maintained in the local rules configuration, including:

ICMP detection rule: used to identify ICMP traffic generated during connectivity testing.

TCP-related detection rules: used to identify selected TCP traffic patterns.

Port 4444-related rule: used to monitor selected network communication involving TCP port 4444.

IPS blocking rule: configured separately in ips.rule to demonstrate the intended blocking of ICMP traffic.

The custom rules were incorporated into the Suricata configuration through the appropriate rule files.

5. Suricata Configuration Validation

Suricata configuration validation was carried out to identify syntax errors and confirm that the configuration could be loaded.

The following command can be used for validation:

sudo suricata -T -c /etc/suricata/suricata.yaml

The validation output should be retained as evidence.

6. Logging and Event Monitoring

Suricata logging was used to record network activities and detected events.

The main logs of interest included:

fast.log – contains human-readable alerts.

eve.json – contains structured JSON event information.

suricata.log – contains Suricata operational messages.

A cleaned copy of the EVE JSON log was also prepared for easier examination of relevant network events.

## 7. Testing and results
Testing was designed to evaluate the ability of Suricata to identify selected network activities generated within the virtual laboratory.

1. ICMP Test

Purpose: To verify whether Suricata could identify ICMP traffic generated between the virtual machines.

Test method: ICMP traffic was generated using the ping command.

Example command:

ping <KALI_OR_TEST_VM_IP>

Expected result: Suricata should identify the ICMP traffic and generate an alert when the configured ICMP detection rule matches.

Actual result: An ICMP detection rule was configured for the laboratory. The final report should include the matching alert from fast.log or eve.json as evidence.

Evidence: ICMP test screenshot, custom rule screenshot and Suricata alert log.

2. TCP SYN Test

Purpose: To examine Suricata's ability to identify selected TCP connection attempts.

Test method: TCP traffic was generated from the testing machine towards the monitoring environment.

Expected result: Suricata should generate an alert when the traffic matches the configured TCP detection rule.

Actual result: TCP-related rule testing formed part of the laboratory activities. The precise alert generated and its corresponding rule SID should be confirmed from the logs before recording the final result.

Evidence: TCP SYN test screenshot, packet capture and Suricata alert.

3. Port-Scan Test

Purpose: To evaluate the ability of Suricata to identify suspicious network scanning activities.

Test method: A controlled port-scanning activity was intended to generate network traffic for inspection.

Expected result: Suricata should identify the scanning activity if an applicable detection rule is enabled and the traffic is visible to the monitoring interface.

Actual result: The test result and matching alert must be confirmed from the Suricata logs and packet captures.

Evidence: Port-scan command screenshot, Wireshark capture and relevant Suricata alert.

4. IPS Test

Purpose: To explore Suricata's ability to prevent selected network traffic using an IPS blocking rule.

Test method: An ICMP blocking rule was configured in the separate ips.rule file.

The laboratory also explored the use of NFQUEUE for forwarding packets to Suricata in IPS mode.

Expected result: When operating correctly in an inline prevention configuration, matching ICMP traffic should be dropped rather than simply generating an alert.

Actual result: The IPS rule was configured, but the effectiveness of packet blocking must be verified using an operational inline traffic path. A rule being present in ips.rule or Suricata starting successfully does not independently prove that packets were blocked.

Evidence: IPS rule screenshot, Suricata startup output, NFQUEUE configuration, and before-and-after connectivity test.

5. Port 4444 Communication Test

A separate test involving TCP port 4444 was also explored using Netcat.

Example listener command:

nc -lvnp 4444

This command starts a Netcat listener on TCP port 4444 and allows incoming connections to be observed.

The associated Suricata rule was intended to identify relevant traffic involving this port.

## 8. Packet analysis
Wireshark and tcpdump were used as supporting tools for observing and analysing network traffic generated during the laboratory activities.

The packet analysis focused on:

Identifying source and destination IP addresses.

Examining communication between the two virtual machines.

Identifying ICMP and TCP packets.

Inspecting TCP connection information and port numbers.

Observing traffic associated with the port 4444 test.

Comparing captured packets with alerts generated by Suricata.

Investigating whether the monitored interface could see the traffic generated by the testing machine.

Suricata's EVE JSON log provided structured event information, including timestamps, source and destination addresses, ports and event classifications where available.

The packet captures and Suricata logs were used together to support the analysis of network activities.

## 9. Limitations
The following limitations and challenges were identified or require consideration during the project:

Virtual network visibility: Suricata can only inspect traffic that reaches the interface being monitored. Incorrect VirtualBox network configuration may prevent the monitoring machine from seeing the intended traffic.

IPS configuration complexity: Unlike IDS alerting, IPS blocking requires an appropriate inline traffic path. Configuring a blocking rule alone does not guarantee that packets will be dropped.

NFQUEUE requirement: When using the NFQUEUE-based inline method, the appropriate firewall queue and packet-forwarding configuration must be established for Suricata to inspect and control the traffic.

Rule configuration: Incorrect rule syntax, missing rule files or incorrect configuration paths may prevent custom rules from loading.

False positives: Some legitimate network activities may match broad detection rules and generate alerts that require further investigation.

Limited laboratory environment: The project was conducted using two virtual machines rather than a production network containing multiple physical devices and users.

Traffic coverage: The detection results were limited to the traffic generated and successfully captured during the laboratory exercises.

Testing limitations: Any test without a confirmed matching alert or packet capture cannot be presented as a successful detection or prevention result.

## 10. Recommendations
Based on the project implementation, the following improvements are recommended:

Regularly update Suricata and its detection rule sets to improve protection against emerging threats.

Review and maintain custom rules to minimise false positives and improve detection accuracy.

Configure appropriate network monitoring interfaces to ensure that relevant traffic is visible to the IDS/IPS.

Implement and properly test inline IPS configurations before relying on Suricata for traffic prevention.

Integrate Suricata alerts with centralised log management and security monitoring platforms.

Regularly review EVE JSON and fast.log records to identify suspicious network activities.

Expand the laboratory to include additional virtual machines and different network segments.

Conduct more controlled tests involving different network protocols and suspicious traffic patterns.

Maintain backups of configuration files and document all changes made to the monitoring environment.

Combine network monitoring with other security controls, including firewalls, endpoint protection, access control and regular vulnerability assessments.
