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

### `Deliverable 3.` Write a playbook pretending to be a hacker and show the SIEM took operating as it should 


***

# SIEM of Choice: Wazuh 

## Documents Used:

[Deploying Wazuh - Wazuh Main Page](https://documentation.wazuh.com/current/deployment-options/deploying-with-ansible/guide/index.html)

[How To Install Wazuh Security Platform using Ansible](https://computingforgeeks.com/deploy-wazuh-on-linux-using-ansible/)

## Getting Started

Use your 480-Utils Script to deploy the Linux Server of your choice.
* [Rules references](https://github.com/wazuh/wazuh-ruleset/blob/master/rules_reference.md)
* [List of Rules](https://github.com/wazuh/wazuh-ruleset/tree/master/rules)


*** 

## Top Secret Deliverable 3:

Create an Ansible Playbook to further demonstrate your SIEM capabilities.

Create a playbook that triggers an alert rule on your SIEM environment. Try to demonstrate alert capabilities that simulate potentially malicious threat actor activity beyond simple alerts like failed login.  For example, running malicious scripts, disabling Defender, accessing /etc/shadow passwords, trying to dump LSASS, etc. Anything beyond ‘info level’ alerts.

The link below contains a public GitHub for the Wazuh Agent's rules:
* 

The following links are POSSIBLE options for the playbook:
* [Detecting an SQL injection attack](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-web-attack-sql-injection.html)
* [Nmap security auditing with Wazuh](https://wazuh.com/blog/nmap-and-chatgpt-security-auditing/)
* [Responding to network attacks with Suricata and Wazuh XDR](https://wazuh.com/blog/responding-to-network-attacks-with-suricata-and-wazuh-xdr/)
* [Configuration of rules and decoders](https://documentation.wazuh.com/current/user-manual/ruleset/index.html)
* [Security configuration assessment and other modules](https://documentation.wazuh.com/current/user-manual/capabilities/)
* [Detecting a brute force attack](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html)





