# 480 Milestone 8 - Putting the Sec in DevSecOps

This week, we tackle the full automation of a SIEM environment in your BLUE network. This is due in 2 weeks.

In the demonstrations shown below, the instructor is using Splunk Enterprise as the Server and Splunk Forwarder + TA for Linux and Unix as the agent. You may pick any SIEM that you can get your hands on and want to try, if it is open source or free-trial.

***

## Lab Objectives

Use your 480-Utils Script to deploy the Linux Server of your choice. May need to do some post-deployment configuration (ubuntu or rocky playbook) to prep the system for ansible. Or can be included in one playbook.

Use Ansible to install the SIEM of your choice on the BLUE1-LAN, examples might include:  Splunk, Graylog, Wazuh, an Elastic Stack, Velociraptor, FleetDM.
Note, if you are running low on resources, delete some of the rocky or linux systems created during the previous provisioning milestone.
Your ansible script should install the software

Use Ansible to install a SIEM agent of your choice on a BLUE-LAN based system (not the SIEM).  Your goal is to install the server and agent and get the events flowing without manual intervention.

Demonstrate that events are flowing from the agent system to the SIEM

***

## Deliverables


### `Deliverable 1.`  Demonstrate the successful ansible run and functional proof of SIEM deployment similar to [Demonstration 8.1](https://drive.google.com/file/d/1qH2I_-HCu_8c9wwD__ioWAsqi5UBfUp0/view?usp=sharing).  Be sure to run quickly through the code of your ansible playbook discussing the key plays associated with this part of the Milestone.

### `Deliverable 2.`  Demonstrate the successful ansible run and functional proof of SIEM Agent deployment similar to [Demonstration 8.2](https://drive.google.com/file/d/14O7xKmM2QjcxBR-sdRenkCnCEn0rBUHC/view?usp=sharing). Be sure to run quickly through the code of your ansible playbook discussing the key plays associated with this part of the Milestone.  Demonstrate that events are flowing from your agent system to your SIEM.

### `Deliverable 3.` Create an Ansible Playbook to further demonstrate your SIEM capabilities.


***

# SIEM of Choice: Wazuh 

## Documents Used:

[Deploying Wazuh - Wazuh Main Page](https://documentation.wazuh.com/current/deployment-options/deploying-with-ansible/guide/index.html)

[How To Install Wazuh Security Platform using Ansible](https://computingforgeeks.com/deploy-wazuh-on-linux-using-ansible/)

## Getting Started



*** 

## Top Secret Deliverable 3:

Create an Ansible Playbook to further demonstrate your SIEM capabilities.

Create a playbook that triggers an alert rule on your SIEM environment. Try to demonstrate alert capabilities that simulate potentially malicious threat actor activity beyond simple alerts like failed login.  For example, running malicious scripts, disabling Defender, accessing /etc/shadow passwords, trying to dump LSASS, etc. Anything beyond ‘info level’ alerts.

The agent used by Wazuh, or known as Wazuh Agent:
* [Wazuh Agent Intel](https://documentation.wazuh.com/current/getting-started/components/wazuh-agent.html)
* [Wazuh Agent Rules](https://documentation.wazuh.com/current/user-manual/ruleset/rules/index.html)

Agent Architecture:
* The Wazuh agent has a modular architecture. Each module is in charge of its own tasks, including monitoring the file system, reading log files, collecting inventory data, scanning the system configuration, and looking for malware.

<img width="1374" height="628" alt="image" src="https://github.com/user-attachments/assets/cdf1583a-94d9-489c-a374-cfeae10db587" />

Communication:
* The Wazuh agent communicates with the [Wazuh server](https://documentation.wazuh.com/current/getting-started/components/wazuh-server.html) to ship collected data and security-related events. The Wazuh agent also sends operational data, reporting its configuration and status. Once connected, the agent can be upgraded, monitored, and configured remotely from the Wazuh server. This is connected through a secure channel (TCP or UDP) with data encryption and compression. 

Wazuh agent modules:
* All agent modules are configurable and perform different security tasks. This modular architecture allows you to configure each module according to your security needs
* Log collector:
* * Reads flag log files, Windows events, collecting OS and application log messages
* * Supports XPath filters for Windows, recognizes multi-line formats like Linux Audit logs
* * Enrich JSON events with metadata
* Command execution:
* * Runs Auth cmds, collecting output and reporting back to Wazuh server.
* * Used to monitor available disk space for getting a list of recent logged-in users
* File integrity monitoring (FIM):
* * Monitors the file system, reporting when files are created, deleted, modified
* * Tracks changes in attributes, permissions, ownership, and content
* * During an event, it takes who, what, and when details 
* Security configuration assessment (SCA):
* * Provides configuration assessment with out-of-the-box checks based on CIS (Center of Internet Security)
* * Users can also create their own SCA checkers 
* System inventory: 
* * Runs scans to collect inventory data like OS version, network int, running processes, installed apps, open ports 
* * Results stored in local SQLite databases
* Malware detection: 
* * Non-signature-based approach to detect anomalies and possible presence of rootkits
* * Looks for hidden processes, files, ports while monitoring system calls
* Active Response: 
* * Runs automatic actions when threats are detected, responds to block a network connection, stop running processes, or delete mal file. 
* * Users can create custom responses, such as taking network traffic, scanning a file with an antivirus. 
* Container security monitoring: 
* * Integrates with Docker Engine API to monitor changes in a containerized environment
* * ex: detects changes to container images, network config, data volumes. 
* Cloud security monitoring: 
* * Monitors cloud providers like Amazon Web Services, Microsoft Azure, Google GCP, communicating with their APIs.
* * Detects changes to cloud infrastructure and collects cloud services log data, AWS, CloudTrail, GCP Pub/Sub, and Azure Active Directory. 

Link to Testing Decoders and rules for Wazuh Agent:
* [Testing decoders and rules](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html)

The link below contains a public GitHub for the Wazuh Agent's rules:
* [Rules references](https://github.com/wazuh/wazuh-ruleset/blob/master/rules_reference.md)
* [List of Rules](https://github.com/wazuh/wazuh-ruleset/tree/master/rules)

The following links are POSSIBLE options for the playbook:
* [Detecting an SQL injection attack](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-web-attack-sql-injection.html)
* [Nmap security auditing with Wazuh](https://wazuh.com/blog/nmap-and-chatgpt-security-auditing/)
* [Responding to network attacks with Suricata and Wazuh XDR](https://wazuh.com/blog/responding-to-network-attacks-with-suricata-and-wazuh-xdr/)
* [Configuration of rules and decoders](https://documentation.wazuh.com/current/user-manual/ruleset/index.html)
* [Security configuration assessment and other modules](https://documentation.wazuh.com/current/user-manual/capabilities/)
* [Detecting a brute force attack](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html)





