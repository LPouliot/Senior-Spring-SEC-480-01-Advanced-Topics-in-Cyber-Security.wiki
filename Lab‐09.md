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

<img width="212" height="98" alt="image" src="https://github.com/user-attachments/assets/2d4a262c-cea0-4518-a01a-179515c5f0fe" />

### `Deliverable 1.`  Video demonstration of the use of your Get-IPs function to display the dhcp assigned ips of rocky 1 - 3.  Walk through all documentation associated with 7.2.

***

## Post Provisioning Rocky-1-3 with Ansible

Your ansible playbook should do the following:
* add a public key for the deployer user
* create a sudoers drop-in file for no password elevation to root by deployer
* change the hostname
* change the dhcp ip address to static (10.0.5.10,11,12)


Created two files:
* Variable File
* Playbook File 

*** 

## Troublshooting Time

<img width="1802" height="465" alt="image" src="https://github.com/user-attachments/assets/286b0a0e-ffe2-4813-8b8e-e576d091b47f" />

Got an error shown above
* Ansible is reaching them but the deployer user is being rejected

I believe the error has to do with the ansible_user variable.
* as it is currently called `deployer`

I believe this is the wrong user, and have changed the below within rocky-vars.yml: 

<img width="211" height="27" alt="image" src="https://github.com/user-attachments/assets/28bd9a5a-746d-4da6-931d-019265d0bf03" />

Unfortunately, this task still failed, even though the users all include luser as their main user

<img width="1792" height="416" alt="image" src="https://github.com/user-attachments/assets/aaa4b430-db35-4638-be58-c2a8b4221b30" />

As shown below being the main user: 

<img width="153" height="20" alt="image" src="https://github.com/user-attachments/assets/352dc8c5-6919-48bd-b941-6fc84b605c01" />

So, it's connecting with the right user but still failing.

Possibly, the issue is that password authentication is disabled on the Rocky VMs via SSH config. 

Hopefully it is a simple configuratuon within all of the Rocky machines:

`sudo vi /etc/ssh/sshd_config`

Find and change to:
* `PasswordAuthentication yes` 

<img width="407" height="42" alt="image" src="https://github.com/user-attachments/assets/83bd107d-b411-4e80-9719-6db698d4d417" />

Restart SSH:
* `sudo systemctl restart sshd`

Attempting to reboot the VMs as well.

<img width="1802" height="432" alt="image" src="https://github.com/user-attachments/assets/7383909a-56e5-4705-afb4-3e2be3cd13c5" />


Still failed :/ 

Another idea: the password may be wrong.
* Trying a different password when prompted to SSH in

Success!! Kind of?

<img width="1802" height="537" alt="image" src="https://github.com/user-attachments/assets/82f97656-9958-4c15-92c7-1ac37f4bec34" />

<img width="1791" height="435" alt="image" src="https://github.com/user-attachments/assets/6aa7a3ed-97e1-47cd-b4b9-08890ca6ddca" />

Trying to remove steps involving the authentication setup
* Commented out create the .ssh directory 
* Commented out create auth_keys file 
* Letting the append key do the work 

<img width="677" height="642" alt="image" src="https://github.com/user-attachments/assets/539a683d-b706-46df-a9e2-f87c2f538d90" />

Once again- almost success!

The problem seems to be that luser doesn't have passwordless sudo on the Rocky VMs, so when Ansible tries to become yes, it needs a sudo password.

<img width="1568" height="375" alt="image" src="https://github.com/user-attachments/assets/fda136be-ea3f-40a9-aa06-0a4f272575dc" />

<img width="1185" height="378" alt="image" src="https://github.com/user-attachments/assets/49690ec5-e239-445c-8a03-c084d4315a52" />

Attempting a new method of using capital -K in the command:
* should prompt for the sudo/become password separately from the SSH password
* `ansible-playbook -i ./inventories/files/vyos/rocky-vars.yml rocky-provision.yml -k -K`

Sooooooooooooo close!! 

<img width="1796" height="450" alt="image" src="https://github.com/user-attachments/assets/fc4640e4-f61c-4464-961f-ef1c7b88a1eb" />

<img width="1378" height="412" alt="image" src="https://github.com/user-attachments/assets/8fa88184-9cc8-44e3-9924-8b6b9311370c" />

<img width="1793" height="471" alt="image" src="https://github.com/user-attachments/assets/66169bce-185e-4c58-8647-66d8b969a5f8" />

Basically, the errors are saying:
* The VMs have ens33 as the conn_name within rocky-vars, but the actual network interface on the VMs is named something different.

Time to ssh into a machine again and see what it is
* `ip link show`

<img width="986" height="213" alt="image" src="https://github.com/user-attachments/assets/91a756c9-2f92-4019-9afe-cdd86a5f10a3" />

Must've been a typo within rocky-vars.yml, but the correct ens has been added! 

<img width="444" height="191" alt="image" src="https://github.com/user-attachments/assets/ab58f0db-d755-45bc-8f5f-7be43f5b7b57" />

Attempting to use the original command:
* `ansible-playbook -i ./inventories/files/vyos/rocky-vars.yml rocky-provision.yml -k`

Lets gooooooo 

<img width="1146" height="107" alt="image" src="https://github.com/user-attachments/assets/e9ac4bb8-4dc1-4e02-93a0-fa7e930539a4" />


*** 

Continued Rocky Machines 

Command within the directory ansible to start the playbook:
* `ansible-playbook -i ./inventories/files/vyos/rocky-vars.yml rocky-provision.yml -k`

rocky-vars.yml 
* Much like the variable yml file for the previous deliverable
* Is used instead of a text file.

rocky-provision.yml 
* Holds all of the instructions for the VMs to be provisioned 


Link to rocky-vars.yml - [here](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/ansible/inventories/files/vyos/rocky-vars.yml)
Link to rocky-provision.yml - [here](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/ansible/rocky-provision.yml)  

### `Deliverable 2.`  Video demonstration showing successful ansible run for post provisioning of Rocky 1-3.  Walk through your playbook and inventory file for this part of the deliverable

*** 

## Post Provisioning Ubuntu 1-2 with Ansible

Repeat the 7.3 requirements with ubuntu.
* Hint, I've found that templating the netplan configuration works well!

Savannah Ciak was tasked with completing the Ubuntu Inventory and Playbook:

The Link to her notes can be found - [here](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/ansible/inventories/files/vyos/rocky-vars.yml)

### `Deliverable 3.`  Video demonstration showing successful ansible run for post provisioning of Ubuntu 1-2.  Walk through your playbook and inventory file for this part of the deliverable.  Use static IP addresses of 10.0.5.30 and 10.0.5.31 for Ubuntu 1 and 2 respectively.






















