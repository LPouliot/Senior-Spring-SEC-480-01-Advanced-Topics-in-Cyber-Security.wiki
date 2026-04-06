# Milestone 7 - Deploying & Post Provisioning of BlueX Linux Servers

<img width="345" height="436" alt="image" src="https://github.com/user-attachments/assets/d247b9a5-8311-42f6-a3c6-80b29f99ff19" />


In this module, we will be deploying 5 linux servers directly to a DHCP enabled BlueX LAN:
(3 Rocky Linux and 2 Ubuntu).  Network configuration on FW-Blue1 will be adjusted similarly to the way we provision vyos.  We will then adjust the networking configuration on 5 linux hosts.

`*10.0.5.5 may be used in some of these demos/configs - we haven’t set that up yet`

***

## Trouble with signing into vSphere client 

My lily-adm account password has expired! 

<img width="456" height="686" alt="image" src="https://github.com/user-attachments/assets/812fbb5d-5865-46ae-a6ae-d357aedf5b87" />

New password has been set

***

## Solving for Expired ESXI License 

<img width="418" height="42" alt="image" src="https://github.com/user-attachments/assets/3608be4e-a0ed-4c1a-9f8e-19b6707d5dfe" />

Seraphim Gerber's documentation will help solve this! (thank you!!)
* Link found [here](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/wiki/Extending-ESXi-Host-Trial-License)

As I am paranoid, I will be backing up all of my host-level configurations.
* Enabled SSH
* Entered Root from my main computer cmd
* Entered the two commands to gain the URL.

The following URL from running the two commands:
* `http://*/downloads/52e138f0-2697-8e71-a0c9-b0db7a97bce2/configBundle-super24.tgz`
* Paste the URL into the browser, and it'll directly download the backup files. Ensure to replace the * in the address with the ESXi IP.

Note that if you wanted to import the backup file, all you'd have to do is SCP it into your ESXi's /tmp/ directory and run the following command:
* `vim-cmd hostsvc/firmware/restore_config /tmp/configBundle-[hostname].tgz`
 
Then, take the steps to reset the ESXi Trial License

New Date:

<img width="823" height="52" alt="image" src="https://github.com/user-attachments/assets/88426dd3-c04e-460c-a08a-2ee92908f185" />

***

## For vSphere 

Removed the 192.168.3.224 server from inventory 

Added the same host again

<img width="1112" height="580" alt="image" src="https://github.com/user-attachments/assets/e55208e3-f105-4e8c-adff-31d0b3b7eaa3" />


***

## 7.1 Create a Rocky 9.1 Base VM

Create a [Rocky Linux](https://rockylinux.org/download) Minimal Base VM (be sure to select minimal on the download page), you should have enough information to make this happen. Make sure it is thin provisioned.  

The following link [here](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/wiki/Lab%E2%80%9002) for lab-02 should go over the steps to creating a VM within the ESXI host.

Adding the new Rocky Linux Download to the DataStorage folder:

<img width="624" height="220" alt="image" src="https://github.com/user-attachments/assets/58591427-e335-404c-9e7b-a9c08b280e2a" />


Specs: 
> Linux - Rocky Linux (64-bit)
>
> Datastore 2
>
> CPU - 2
>
> Memory - 3 GB
>
> HardDisk - 25 GB
>
> Thin Provision
>
> Network adapter 1 - 480-Internal

<img width="644" height="238" alt="image" src="https://github.com/user-attachments/assets/c872ff2d-560f-4f37-a4f9-5763aae3c634" />

<img width="638" height="213" alt="image" src="https://github.com/user-attachments/assets/4395901b-67b1-4c17-9892-592ba1bd730f" />

***

## Within Base Rocky VM

Setting the network connection:
* `nmtui`

<img width="633" height="278" alt="image" src="https://github.com/user-attachments/assets/025e8b65-5e90-41e2-839c-ffd93484cac4" />

Setting Rocky Hostname:

<img width="448" height="125" alt="image" src="https://github.com/user-attachments/assets/f53bfa78-1b3e-44ce-a318-e7e4a8faeeee" />



The following [script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh) can be used to sysprep the virtual machine.

***

## DHCP on fw-blue1 and a static (or dynamic) route on 480-fw

Create a static route on 480-fw such that 480-WAN traffic destined to the BLUE network IP space (10.0.5.0/24) is routed to the fw-blue1's eth0 interface
* You can just console/ssh into 480-FW to create the static rule- no need to get fancy!

<img width="661" height="324" alt="image" src="https://github.com/user-attachments/assets/66e6197b-229f-429d-a078-ac6a18813a11" />

Setting the static route
* `set protocols static route 10.0.5.0/24 next-hop 10.0.17.200/24`

<img width="376" height="157" alt="image" src="https://github.com/user-attachments/assets/a577c091-d68b-493d-aaad-2364311e9a0a" />

***

# Updates:

## Savannah joining the team!! 

Savannah Ciak will now be a partner, as her entire system had a hardware failure. She and I will be working together from now on! 

*** 

## Ansible Book Creation 

**`(Huge thanks for Natalie and their  help!!)`**

Using an ansible playbook, create the DHCP pool on fw-blue1

**Demonstration Video** 
* [video](https://drive.google.com/file/d/16QN_pd2rrV74KRyWNKC_vKtoY1qEoiMB/view?usp=sharing) 

Couple of tasks:
* **Inventory file:** Using .yml instead of txt for the inventory file. Just a different way to store the variables for the playbook and is a bit more scalable than .txt

* **Playbook file:** For this milestone, you will use the ansible vyos modules to write commands to fw-blue1. (as opposed to the the last milestone where we replaced the config file)
* * Added an extra MAC since there are two MAC addresses within Bluex Vyos

<img width="1025" height="659" alt="image" src="https://github.com/user-attachments/assets/1e899d07-486f-4a25-91ca-854e66267de6" />


* * To have ansible run vyos commands (e.g. something like “show version” can use the ansible [vyos_command module](https://docs.ansible.com/ansible/latest/collections/vyos/vyos/vyos_command_module.html#ansible-collections-vyos-vyos-vyos-command-module) for relevant tasks
* * To have ansible add/remove “lines” from the vyos configuration, can use the ansible [vyos_config module](https://docs.ansible.com/ansible/latest/collections/vyos/vyos/vyos_config_module.html)
* * Tips: BLUE1 is the name given to the network just to help with the configuration
* * So, you should be able to figure out the command for each line, e.x, _set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 lease 86400_

<img width="2220" height="869" alt="image" src="https://github.com/user-attachments/assets/f1692433-2695-495b-afa4-b4ece299a421" />

Link to Inventory/variable file - [Here](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/ansible/inventories/files/vyos/fw-blue1-vars.yml)

Link to Playbook Code - [Here](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/ansible/inventories/files/vyos/vyos-blue.yml)

### `Deliverable 1.`  Video demonstration of the use of your Get-IPs function to display the dhcp assigned ips of rocky 1 - 3.  Walk through all documentation associated with 7.2.

***

# Troubleshooting

My license isn't working anymore :[ 

I attempted to follow the instructions above.

Two things happened:
* There is a new license expiration date

<img width="939" height="68" alt="image" src="https://github.com/user-attachments/assets/7b6a2693-23ce-418f-80bb-03ed42ba2451" />

* Attempting to re-add the host is failing with an alert complaining about the license.

<img width="698" height="290" alt="image" src="https://github.com/user-attachments/assets/a3ef3585-9da1-4731-a2ba-33ab47ec490d" />

Entered the administrator within vSphere and tried to reboot it, but it still failed.
 
## `SOLUTION:`

Had to search the internet for some new licenses to use, since that old one failed badly

***

## Creating Rocky Machines

Using your version of 480-utils, create 3 rocky linked clones that land on the BLUE network, picking up a DHCP address.

**Demonstration Video**
* [video](https://drive.google.com/file/d/1RNTUu_Q8oMyByCox28Hg1iCUROOlb4vO/view?usp=sharing)

Created two files:
* Variable File
* Playbook File 

rocky-vars.yml 
* Much like the variable yml file for the previous deliverable
* Is used instead of a text file.

Rocky-provision.yml 
* Holds all of the instructions for the VMs to be provisioned 


Link to rocky-vars.yml - [here]

Link to Rocky-provision.yml - [here]  

### `Deliverable 2.`  Video demonstration showing successful ansible run for post provisioning of Rocky 1-3.  Walk through your playbook and inventory file for this part of the deliverable

*** 

## Post Provisioning Ubuntu 1-2 with Ansible

Repeat the 7.3 requirements with ubuntu.
* Hint, I've found that templating the netplan configuration works well!



### `Deliverable 3.`  Video demonstration showing successful ansible run for post provisioning of Ubuntu 1-2.  Walk through your playbook and inventory file for this part of the deliverable.  Use static IP addresses of 10.0.5.30 and 10.0.5.31 for Ubuntu 1 and 2 respectively.






















