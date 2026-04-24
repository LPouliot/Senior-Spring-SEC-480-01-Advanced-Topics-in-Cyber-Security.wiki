# 480 Milestone 8 - Putting the Sec in DevSecOps

This week, we tackle the full automation of a SIEM environment in your BLUE network.

***

## Lab Objectives

Use your 480-Utils Script to deploy the Linux Server of your choice. May need to do some post-deployment configuration (ubuntu or rocky playbook) to prep the system for ansible. Or can be included in one playbook.

Use Ansible to install the SIEM of your choice on the BLUE1-LAN, examples might include:  Splunk, Graylog, Wazuh, an Elastic Stack, Velociraptor, FleetDM.

Note, if you are running low on resources, delete some of the rocky or linux systems created during the previous provisioning milestone.

Your ansible script should install the software

Use Ansible to install a SIEM agent of your choice on a BLUE-LAN based system (not the SIEM).  Your goal is to install the server and agent and get the events flowing without manual intervention.

Demonstrate that events are flowing from the agent system to the SIEM

***

# Starting Points

Savannah Ciak and I have decided to deploy the SIEM environment within the BLUE network. We have decided to automate `Wazuh` for this lab, as it was manually configured by us before in SEC-350. 

While the original lab instructions ask that we use the 480-Utils module to clone a base VM for the SIEM server, we could not do that for our deployment. This is because:

* Our environment, since shared, already had a lot of VMs consuming resources
* We needed a OS system that supported Wazuh (previous tries of this lab on our Rocky Base and Ubuntu Base failed)
* We needed a VM that enough RAM, CPUs, and storage to support the deployment (our bases were too small)

## Learning Moments: 

Our first couple of tries of this lab failed because we were going for complex deployments, such as trying to use the official [Wazuh Ansible deployment scripts](https://documentation.wazuh.com/current/deployment-options/deploying-with-ansible/index.html) on VMs and OS configurations that were just not compatible. Once we went simpler, everything worked.

After researching and learning that Ubuntu 22.04 would work with Wazuh 4.7, we downloaded the [server install image](https://releases.ubuntu.com/22.04/) and uploaded that to our datastore2. After creating the VM with 4 CPUs, 8GB of RAM, and 40GB of thin provisioned hard disk space, we were able to turn the VM on and install the OS.

`Remember to change the CD/DVD drive back to the host after installing the OS from the ISO`

***

# Preparing the Server VM (wazuh-ubuntu)

On the Server VM, we installed the necessary packages:

```
sudo apt update
sudo apt install -y python3 python3-apt openssh-server
```

From MGMT-Sav (the Ansible controller):

```
ssh-copy-id luser@10.0.5.87
```

The copying of the SSH public key only worked because the wazuh-ubuntu VM's network adapter was set to the bluex network so it picked up the IP address of 10.0.5.87. In a traditional environment, the IP should be static rather than assigned by DHCP. Additionally, upon installing the OS, we setup the privledged luser account.

***

## Test Ansible Ping

We created the inventory file [milestone_8_wazuh.ini](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/ansible/inventories/milestone_8_wazuh.ini):

```
[wazuh_server]
10.0.5.87 ansible_ssh_user=luser

[wazuh_agents]
10.0.5.84 ansible_ssh_user=admin
```

Test the connectivity:

```
ansible wazuh_server -i inventories/milestone_8_wazuh.ini -m ping
```

***

# Wazuh Server Installation Playbook

The playbook we wrote is based on a lab from a previous lab where we [manually installed Wazuh](https://github.com/LPouliot/Junior-Spring-SEC-350-Enterprise-and-Network-Security-Controls/wiki/Lab%E2%80%9003%E2%80%902).

We wrote [install-wazuh-server-ubuntu.yml](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/ansible/install-wazuh-server-ubuntu.yml):

```
- name: Install Wazuh Server (Manager + Indexer + Dashboard) on Ubuntu
  hosts: wazuh_server
  become: yes

  tasks:
    - name: Install dependencies
      apt:
        name:
          - curl
          - wget
          - apt-transport-https
          - gnupg
        state: present
        update_cache: yes

    - name: Download Wazuh installer script
      get_url:
        url: https://packages.wazuh.com/4.7/wazuh-install.sh
        dest: /tmp/wazuh-install.sh
        mode: '0755'

    - name: Run Wazuh pre-install (auto mode)
      command: bash /tmp/wazuh-install.sh -a

    - name: Run full Wazuh install (indexer + manager + dashboard)
      command: bash /tmp/wazuh-install.sh -i -o -a
```

The command `bash wazuh-install.sh -a` runs the preinstall, whereas `bash /tmp/wazuh-install.sh -i -o -a` installs the indexer and manager/dashboard.

We used basic Ansible modules like `command` to run plaintext commands in the shell, `get_url` to download the script from the web, and `apt` to install packages (similar to running sudo apt install manually).

Running the playbook:

```
ansible-playbook -i inventories/milestone_8_wazuh.ini install-wazuh-server.yml --ask-pass
```

*** 
# Troubleshoot Dashboard Login

After installation, the dashboard was reachable, but the admin password was not displayed in the Ansible output. We found a [YouTube Video](https://www.youtube.com/watch?v=w3li21_79uE) that walked through how to reset the default admin password. After doing so, login to the dashboard was successful.

### `Deliverable 1.`  

Demonstrate the successful ansible run and functional proof of SIEM deployment similar to [Demonstration 8.1](https://drive.google.com/file/d/1qH2I_-HCu_8c9wwD__ioWAsqi5UBfUp0/view?usp=sharing).  Be sure to run quickly through the code of your ansible playbook discussing the key plays associated with this part of the Milestone.

***

# Wazuh Agent Deployment Ansible Playbook

Since we are using an older version of Wazuh, we had to download an older OS version again to support the agent. We went with [Rocky Linux minimal ISO](https://rockylinux.org/download). This VM had:

* 2 CPUS
* 2 GB Ram
* 20 GB HD Thin


Updated milestone_8_wazuh.ini):

```
[wazuh_server]
10.0.5.87 ansible_ssh_user=luser

[wazuh_agents]
10.0.5.89 ansible_ssh_user=luser
````

On the Rocky Server, we ensured that it was set up for Ansible deployment:

```
sudo hostnamectl set-hostname rocky-wazuh
sudo dnf update -y
sudo dnf install -y python3
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
sudo dnf install -y python3-dnf
```

Made an "luser" account with sudo privileges on rocky-wazuh. From MGMT-Sav (the Ansible controller):
```
ssh-copy-id luser@10.0.5.89
```

Test Ansible connectivity:
```
ansible wazuh_agents -i inventories/milestone_8_wazuh.ini -m ping
```

We wrote [install-wazuh-agent.yml](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/ansible/install-wazuh-agent.yml) by referencing [old lab material](https://github.com/LPouliot/Junior-Spring-SEC-350-Enterprise-and-Network-Security-Controls/wiki/Lab%E2%80%9003%E2%80%902):

Run the playbook:

```
ansible-playbook -i inventories/milestone_8_wazuh.ini install-wazuh-agent.yml --ask-pass --ask-become-pass
```

### `Deliverable 2.`  

Demonstrate the successful ansible run and functional proof of SIEM Agent deployment similar to [Demonstration 8.2](https://drive.google.com/file/d/14O7xKmM2QjcxBR-sdRenkCnCEn0rBUHC/view?usp=sharing). Be sure to run quickly through the code of your ansible playbook discussing the key plays associated with this part of the Milestone.  Demonstrate that events are flowing from your agent system to your SIEM.

*** 
# Top Secret Deliverable 3:

Create an Ansible Playbook to further demonstrate your SIEM capabilities.

Create a playbook that triggers an alert rule on your SIEM environment. Try to demonstrate alert capabilities that simulate potentially malicious threat actor activity beyond simple alerts like failed login.  For example, running malicious scripts, disabling Defender, accessing /etc/shadow passwords, trying to dump LSASS, etc. Anything beyond ‘info level’ alerts.

## Research Time!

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
> Reads flag log files, Windows events, collecting OS and application log messages
>
> Supports XPath filters for Windows, recognizes multi-line formats like Linux Audit logs
>
> Enrich JSON events with metadata

* Command execution:
> Runs Auth cmds, collecting output and reporting back to Wazuh server.
>
> Used to monitor available disk space for getting a list of recent logged-in users

* File integrity monitoring (FIM):
> Monitors the file system, reporting when files are created, deleted, modified
>
> Tracks changes in attributes, permissions, ownership, and content
> 
> During an event, it takes who, what, and when details 

* Security configuration assessment (SCA):
> Provides configuration assessment with out-of-the-box checks based on CIS (Center of Internet Security)
>
> Users can also create their own SCA checkers 

* System inventory: 
> Runs scans to collect inventory data like OS version, network int, running processes, installed apps, open ports 
>
> Results stored in local SQLite databases

* Malware detection: 
> Non-signature-based approach to detect anomalies and possible presence of rootkits
>
> Looks for hidden processes, files, ports while monitoring system calls

* Active Response: 
> Runs automatic actions when threats are detected, responds to block a network connection, stop running processes, or delete mal file. 
>
> Users can create custom responses, such as taking network traffic, scanning a file with an antivirus. 

* Container security monitoring: 
> Integrates with Docker Engine API to monitor changes in a containerized environment
>
> ex: detects changes to container images, network config, data volumes. 

* Cloud security monitoring: 
> Monitors cloud providers like Amazon Web Services, Microsoft Azure, Google GCP, communicating with their APIs.
>
> Detects changes to cloud infrastructure and collects cloud services log data, AWS, CloudTrail, GCP Pub/Sub, and Azure Active Directory. 

Link to Testing Decoders and rules for Wazuh Agent:
* [Testing decoders and rules](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html)

## The Playbook

The playbook, [wazuh-alert.yml](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/tree/main/ansible/inventories) will simulate attacks toward our Wazuh agent, which is a Rocky Machine. 

Using the information above, along with many resources, I have configured a playbook that will simulate the following:

* File Integrity Monitoring
> An attacker dropping a file into a sensitive path 

* Shadow Access
> An attacker trying to gain credentials and password dumping

* Suspicious Commands 
> Reconnaissance (scouting) command like a threat actor 

* Malicious Scripts
> An attacker running a shell-based payload

* Failed Authentication
> Account creation by an attacker for future persistence

* Log Tampering
> An attacker attempting to clear logs 

* NMAP Port Scanning
> Internet reconnaissance (scouting) and later movement via NMAP

The last section is about clean up, ensuring that the test directory is removed afterward. 

## `To Run the Playbook:`

Ensure to be in the inventory directory 

```
ansible-playbook -i milestone_8_wazuh.ini wazuh-alert.yml --ask-become-pass
```

## The Variable File

As I want to be consistent and ensure there are as few typos as possible, the [wazuh-agent-vars.yml](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/tree/main/ansible/inventories) file will contain all of the variables used for the playbook. 

```
# Varibles for the Wazuh SIEM Alert Simulation 

# Creating a new user for the persistence simulation
testUser: "Faker_luser"

# Directory for simulation artifacts
testDirectory: "/tmp/wazuh_sim"

# Malicious script pathing 
malScriptPath: "/tmp/wazuh_sim/mal_sim.sh"

# Ports for nmap scaning simulation
nmapPorts: "22,80,443,3306,5432"

# The target for Nmap (the loopback address)
nmapTarget: "127.0.0.1"

# Fake syslog entry to display log tampering simulation
fakeLogEntry: "Apr-22 localhost sudo: hehe Get Attacked"

# Targeted paths by FIM simulation
fimTestFile: "/etc/wazuh_fim_test.conf"

# Authentication log path for tamper simulation
authLogPath: "/var/log/secure"

# Syslog pathing for injection simulation
syslogPath: "/var/log/messages"
```

*** 

# Troubleshooting 

I came across a problem when trying to view the agent's events.

First was attempting to locate all of them in the first place. 

To fix this: 
* I changed the date to look at the last 24 hours 
* I added two filters. One to look purely at the agent, and the second one to only look at events that are at a higher level. 

<img width="793" height="105" alt="image" src="https://github.com/user-attachments/assets/64be8e99-83c7-40da-829a-5451127c2334" />

However, there was another problem:
* I was overloading the agent since my playbook generated so many events so fast that the agent's queue overflowed, and some events were lost. 

<img width="908" height="321" alt="image" src="https://github.com/user-attachments/assets/895d5ca3-c3c1-42a1-9047-04ce951aa472" />

To fix this:
* I will first attempt to update the playbook, making sure pauses take place between each section.

```
- name: take a breather
  pause:
    seconds: 20
```



*** 

# Events 


<img width="1762" height="498" alt="image" src="https://github.com/user-attachments/assets/2d8d0ae8-c7c2-486c-8933-6204d53084fe" />

<img width="1767" height="461" alt="image" src="https://github.com/user-attachments/assets/07434a58-df65-4b56-95ac-9b8d1bd62220" />

<img width="1745" height="561" alt="image" src="https://github.com/user-attachments/assets/5b230918-e674-4071-90f4-cec77a6f7d92" />

<img width="1512" height="646" alt="image" src="https://github.com/user-attachments/assets/a9a15aba-9434-4860-a935-b74cf08eb225" />

<img width="1508" height="622" alt="image" src="https://github.com/user-attachments/assets/5b96333c-650c-4ec3-9296-3633d1bcd780" />


## Resources

The link below contains a public GitHub for the Wazuh Agent's rules:
* [Rules references](https://github.com/wazuh/wazuh-ruleset/blob/master/rules_reference.md)
* [List of Rules](https://github.com/wazuh/wazuh-ruleset/tree/master/rules)

The following links are options for the playbook:
* [Detecting an SQL injection attack](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-web-attack-sql-injection.html)
* [Nmap security auditing with Wazuh](https://wazuh.com/blog/nmap-and-chatgpt-security-auditing/)
* [Responding to network attacks with Suricata and Wazuh XDR](https://wazuh.com/blog/responding-to-network-attacks-with-suricata-and-wazuh-xdr/)
* [Configuration of rules and decoders](https://documentation.wazuh.com/current/user-manual/ruleset/index.html)
* [Security configuration assessment and other modules](https://documentation.wazuh.com/current/user-manual/capabilities/)
* [Detecting a brute force attack](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html)





