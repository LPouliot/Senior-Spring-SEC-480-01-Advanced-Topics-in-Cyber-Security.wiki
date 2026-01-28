# Milestone Bare Metal 1 - ESXi Setup

You have been assigned your own physical server, located in a tiny data center in Freeman. Your job will be to access and install ESXi 8.x on this server and deploy basic services such as networking, firewall and a management virtual machine.

Reminder: 
* Some labs may have instructor guides and video demos that have audio, please try to bring a pair of headphones that you can easily connect to one of the lab computers to each class. If you do not have headphones, please let your instructor know directly.

*** 

## Resources

* [Network Assignments](https://docs.google.com/spreadsheets/d/1rl8BrMFa16staXtScZQOiQx9QQJQ-XNm-N5b4oof9lY/edit?gid=0#gid=0)
* [Tech Journaling Modules](https://docs.google.com/document/d/1F1VYJZF-9Kv0YPG9NZG0iDYHYI1yMJMs4IWZtpxXwRo/edit?usp=sharing) (optional)
* [xubuntu script for base-vms](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh)

## Demonstrations

* [Milestone Overview (We will also go over this in class)](https://drive.google.com/file/d/1cAGduRLCrwJd2lRQv8q9i78Phpep7mxN/view?usp=sharing)
* [ESXi Installation](https://drive.google.com/file/d/1OwQUJdpXXfMMdf018irpp79HFbXO29hb/view?usp=sharing)
* [ISOs and Networking](https://drive.google.com/file/d/1bh5nMNTw9JsaQ5B7mDR-tQSGX2HTuvHn/view?usp=sharing)
* * Note: This demo utilizes class webserver, well utilize X: drive
* [480-fw](https://drive.google.com/file/d/1nZjFkuCRGf1iXQDpnzGLuf8syLOhTx9R/view?usp=sharing)
* [xubuntu and proof](https://drive.google.com/file/d/1ROPsYpkJQ1UdHI7_QthZ179287Xf-UBS/view?usp=sharing)

***

# Network Diagram

<img width="782" height="637" alt="image" src="https://github.com/user-attachments/assets/99841d5c-dc94-461c-a37a-4992341510ec" />

***

## Requirements

The rough steps you will take, document and test include. 
Access the server console iKVM 

Boot to an ESXi8 Installer USB Stick 
* Use RUFUS to create the bootable USB, download from Microsoft store
* * https://rufus.ie/en/ 
* You may also use alternatives like Ventoy or BalenaEtcher 

Install ESXi 

Configure the Management Network 
* You may or may not get a DHCP assignment, regardless, use a static assignment based on the host IP given to you in the course IP spreadsheet

Access the ESXi web interface 

Remove the IPMI interface connection
* This is optional, we currently have enough interfaces on our switches in the course rack for everyone to leave in the IPMI connection if you choose. (don’t need to do)

Configure any secondary datastores available 
* You may have a secondary datastore that has existing files, VMs, or partitions. If so, please delete that datastore entirely and recreate

Create a virtual 480-WAN 
* Use ISOs & Networking demo above

Deploy your cyber.local gateway system called 480-fw 

Deploy a 480-WAN based virtual machine (xubuntu-wan)  

***

## SEC480 Folder within Cyber-Share

<img width="647" height="553" alt="image" src="https://github.com/user-attachments/assets/d7f3f072-24d1-46d1-ab6c-fc39397c5092" />

What will be used in this lab:
* ESXI-Installer 
* xbuntu-25.04-desktop
* vyos
* WINDOWS_SERVER

*** 

## USB 

Download the following:
* [Rufus](https://rufus.ie/en/)
* The ESXI-Installer within the folder 

<img width="450" height="552" alt="image" src="https://github.com/user-attachments/assets/5229d909-8171-4b4e-85a5-7964a42f4999" />

Then plug in the USB into the Server!

*** 

## Supermicro 

(Will be a gateway into the USB)

Enter Supermicro using the assignment spreadsheet section D, the given IP address, along with the given username and password. 
* Given via Email

Enter iKVM/HTML5 and then Remote Control to access a control panel. 
* Ctrl then click IKVM/HTML5 to enter into a new tab 
* Then restarted via Power Control and Set Power Reset

<img width="632" height="282" alt="image" src="https://github.com/user-attachments/assets/8f3fab4d-bb8f-4ca4-bca9-3b20333b5de3" />


Select the smallest size out of the two
* Note: If there is an * next to the USB, that means there is already one there (someone didn’t wipe out theirs correctly) 

<img width="630" height="281" alt="image" src="https://github.com/user-attachments/assets/375db793-6a33-4e0e-8b29-6ba4f7e04fbd" />

Create a Root Password, then confirm the install 

<img width="527" height="165" alt="image" src="https://github.com/user-attachments/assets/cb0f480c-cb45-4771-81a6-9b93f10d5bfa" />


Remove the USB from the server and then press Enter for Reboot

<img width="511" height="316" alt="image" src="https://github.com/user-attachments/assets/46fbcb7c-2d0f-4dd3-a324-edad19661526" />

The Supermicro Super Server main page should show up next
* Press F2 to customize the System/View Logs

<img width="603" height="437" alt="image" src="https://github.com/user-attachments/assets/cd656c29-105c-4f3d-83ec-ff46f2ae8b69" />


Enter configure management network 

<img width="672" height="275" alt="image" src="https://github.com/user-attachments/assets/f6f1aa35-8e90-4e75-bf79-4ad7a471ee6a" />


Enter Network Adapters

<img width="707" height="165" alt="image" src="https://github.com/user-attachments/assets/e2fee302-c11d-4677-93b3-2309c388655e" />


Within Network Adapters, select the connected one vmnic1
* Press Space to toggle 
* Esc to cancel 

<img width="647" height="347" alt="image" src="https://github.com/user-attachments/assets/83978b2c-c1b2-4605-8519-1f0a08346fc9" />


Enter IPv4 Configuration 

<img width="717" height="220" alt="image" src="https://github.com/user-attachments/assets/c42e7da7-4be0-43fa-87a4-768120d414c7" />


Changed the IPv4 Address to the given IP address (section E) and used the room gateway as the Default Gateway within the Network Spreadsheet

<img width="642" height="303" alt="image" src="https://github.com/user-attachments/assets/6540af4e-5cb5-4753-b5e0-772b6d359813" />

Exit the page and double check IPV4 Config toggle, where it should show that the new IP addresses should be saved

<img width="320" height="167" alt="image" src="https://github.com/user-attachments/assets/6b13aad1-f1eb-43d8-93d5-bc901ca03aab" />

Enter DNS Configuration 

<img width="317" height="197" alt="image" src="https://github.com/user-attachments/assets/79d44314-edd7-47be-bba2-3238171ef802" />

Enter DNS configuration using Cyber DNS within the Network Spreadsheet  and change hostname 

<img width="657" height="272" alt="image" src="https://github.com/user-attachments/assets/f7ae727d-8648-47fc-91fb-19ff5e8bc8cd" />

<img width="237" height="226" alt="image" src="https://github.com/user-attachments/assets/2f226262-c83c-4afd-8a2c-3e545189143f" />


Escape and apply changes to the network

<img width="567" height="242" alt="image" src="https://github.com/user-attachments/assets/ae89b29f-e868-4657-8fd9-31046f9b45e5" />

This should be the page once everything has been changed!

<img width="655" height="236" alt="image" src="https://github.com/user-attachments/assets/1f631d1e-63c2-4cb8-aa0e-cf191a7969fe" />

*** 

## Vmware ESXi Host Client

Login using the root and new password! 

<img width="472" height="177" alt="image" src="https://github.com/user-attachments/assets/917327f1-fc6d-4074-83c6-cea665ac98a2" />

Created a new data storage for future ISOs or VM files, and just to have more space!
* Named Datastore2 
* Will host ISOs for the VMs here

<img width="623" height="397" alt="image" src="https://github.com/user-attachments/assets/ca4691f6-4890-4813-9ea0-f41345feefe7" />

<img width="780" height="82" alt="image" src="https://github.com/user-attachments/assets/96bc9956-532e-4d0c-932f-36d03985ea32" />

### **Leave the management network alone**

<img width="636" height="361" alt="image" src="https://github.com/user-attachments/assets/90542319-7265-4344-825b-4daa1c32ed2a" />

Select add standard virtual switch to create a new one

<img width="643" height="227" alt="image" src="https://github.com/user-attachments/assets/2c92491f-6a92-468f-bf34-91f1ae68df14" />

This is the 480-Internal, or the WAN (Wide Area Network)

Remove the physical uplink, then click ADD

<img width="562" height="357" alt="image" src="https://github.com/user-attachments/assets/63fe841a-58ef-44a3-bf8d-87b194ba0bce" />

Click add new port group

<img width="712" height="188" alt="image" src="https://github.com/user-attachments/assets/0373eeaf-af40-4f9f-a1eb-f61a05091503" />

Change Virtual Switch to 480-Internal and click add

<img width="481" height="482" alt="image" src="https://github.com/user-attachments/assets/ffb51559-5f7a-4503-ba1c-d7915f946efb" />

Creating a new directory named ISOs, where Xbuntu, Windows Server, and Vyos will be downloaded.

<img width="692" height="416" alt="image" src="https://github.com/user-attachments/assets/96a32dd3-63bc-4f96-ba36-74a60b67c6c1" />

Name the new directory ISO, and place the Xbuntu, Windows Server, and Vyos downloads within

<img width="757" height="256" alt="image" src="https://github.com/user-attachments/assets/7070c1aa-531c-4bd5-9876-23114e43d425" />

*** 

## Create a MGMT/WAN VM Machine

* Linux - Ubuntu Linux 64-bit
* Datastore 2
* CPU - 2
* Memory - 3 GB
* HardDisk - 25
* **Thin Provision**
* Network adapter 1 - VM Network (This will be changed later)
* CD/Rom - Datastore - ISO - xubuntu (This will be changed later)

Connect at power on 

<img width="690" height="273" alt="image" src="https://github.com/user-attachments/assets/2ff551f6-c854-4193-8f1a-0269b45f09f0" />

<img width="597" height="102" alt="image" src="https://github.com/user-attachments/assets/7b1219c9-2fa5-4294-aaaa-0645919b974f" />

<img width="642" height="515" alt="image" src="https://github.com/user-attachments/assets/8b89387f-ea92-44b2-9163-1c82ef7d3290" />

<img width="610" height="411" alt="image" src="https://github.com/user-attachments/assets/e7089207-ab6c-4d3d-bb44-6b26a86e251c" />


*** 

## Create a FW (Firewall) VM Machine

* Linux - Debian GNU/Lunix 10  64 bit OR Other 5.xLinux 64-bit
* Datastore 2
* CPU - 1
* HardDisk -10
* Thin Provision
* Network adapter 1 - 480-Internal 
* Add Network Adapter
* New Network adapter - VM Network
* Make sure both adapters are connected 
* CD/Rom - Datastore - ISO - Vyos 

Connect at power on 

<img width="591" height="443" alt="image" src="https://github.com/user-attachments/assets/7f4db88b-a691-4d25-a070-d8cf74dca192" />

<img width="607" height="147" alt="image" src="https://github.com/user-attachments/assets/54719c73-20e2-4c9a-9e06-14ba6f576f63" />

<img width="577" height="360" alt="image" src="https://github.com/user-attachments/assets/c17dd97f-0868-4e53-9b5b-9871e821c485" />

<img width="596" height="335" alt="image" src="https://github.com/user-attachments/assets/7d01aa46-0488-4209-afc8-3536822308c0" />

***

## Result of VM Creation 

<img width="778" height="102" alt="image" src="https://github.com/user-attachments/assets/0ba23bed-8e4f-4940-89d1-d5718b334b19" />

***

## Within the Firewall Machine 

Entering VyOS Firewall VM
* Enter the default username and password 

Install the image 
* `Install Image`

<img width="777" height="127" alt="image" src="https://github.com/user-attachments/assets/b0bd5919-a6a0-4447-b402-f27924f58be6" />

Pick all defaults when there are questions to answer 

<img width="778" height="422" alt="image" src="https://github.com/user-attachments/assets/16793ff7-a657-467d-b1b8-7e4a107e1b60" />

Create a new user and password for the administrator account 

<img width="780" height="105" alt="image" src="https://github.com/user-attachments/assets/33e645ea-a126-4429-8b10-6a96f7f6d168" />

Reboot the system once it is complete 

<img width="767" height="108" alt="image" src="https://github.com/user-attachments/assets/7d3ec5ab-6224-4375-95a3-52792c56ccca" />

Now FW has to be configured, because there is a problem with how it is currently configured- the MAC and IP addresses are within the configuration, which can cause problems with cloning, since there are now duplicate layer-two addresses. Networking issues should be avoided. 

Configure, which is a mode to configure or change VM settings, similar to CISCO conf command 
* `configure`

<img width="347" height="77" alt="image" src="https://github.com/user-attachments/assets/8f25e737-e5be-41a0-b5b1-d4b14905d1b2" />

Remove the two existing eth hw-id 
* `show interfaces`
* `delete interfaces ethernet eth0 hw-id`
* `delete interfaces ethernet eth1 hw-id`

<img width="728" height="373" alt="image" src="https://github.com/user-attachments/assets/269c4b53-d9ad-412c-aa57-10ec59fe46c6" />

Whenever any changes are made, always commit and save them to keep the changes

<img width="737" height="132" alt="image" src="https://github.com/user-attachments/assets/6f6484d1-b245-4cd3-880b-223572820733" />

Since it saved, there now shouldn’t be any saved interfaces 

<img width="428" height="215" alt="image" src="https://github.com/user-attachments/assets/9e60d865-2403-4f93-9bf0-5c477b8cd174" />


We want eth0 to pick up a DHCP address automatically 

Set the Ethernet eth0 address to DHCP 
* `set interfaces ethernet eth0 address dhcp`

<img width="782" height="48" alt="image" src="https://github.com/user-attachments/assets/16120fee-f116-4294-917e-c9fabd32e9a5" />

Right now, ssh is not set up, so it has to be set up for listening. This will allow us to ssh into VyOS once the IP address is located, and will make it easier for automation. 
* `set service ssh listen-address 0.0.0.0`

Always commit and save afterwards 

<img width="778" height="60" alt="image" src="https://github.com/user-attachments/assets/be55b5f8-0759-4378-ac31-8467134b815b" />


Ensure to exit, so there are no more configurations to the machine, and then poweroff the system for it to reset 

<img width="778" height="97" alt="image" src="https://github.com/user-attachments/assets/b38b9c28-1017-4582-b629-3d4aa64478c1" />

Now the CD-ROM, the Compact Disc-Read Only Memory, needs to be removed to avoid cloning issues. 

Exit out of the VM, as it should be powered off, and head to the edit settings

Change the CD/DVD Drive 1 to Host Device, and then save

<img width="776" height="92" alt="image" src="https://github.com/user-attachments/assets/d01476d8-49a7-4f6f-861a-d14a4873bb0a" />

### Take a snapshot! Save the work! 

<img width="401" height="286" alt="image" src="https://github.com/user-attachments/assets/28e4f35a-6b68-4426-9742-7fe3021578c5" />

Go back into the VM settings and switch the network adapters around. Eth0 did not gain an address until it was switched. 

<img width="627" height="158" alt="image" src="https://github.com/user-attachments/assets/0452fd75-ca35-46cc-9e73-51eb3c23b60f" />

Now there is an address for eth0! Can ssh to use copy and paste, which will be helpful later!

<img width="778" height="156" alt="image" src="https://github.com/user-attachments/assets/c6702be4-d77c-4e2a-ab54-7c403c80d253" />

(Just in case, how to change the password)
* configure 
* set system login user vyos authentication plaintext-password [password] 
* commit 
* save 


Now will be conjuring the IP address for the VM, 480-FW-Lily IP addresses are: 
* eth0 = 192.168.3.34/24
* eth1 = 10.0.17.2/24

`set interfaces ethernet eth# address ##.##.##.##/##`

<img width="627" height="191" alt="image" src="https://github.com/user-attachments/assets/e5616856-abcd-4b01-9b09-73de3aa64dc9" />


Test pinging the room/default gateway: 192.168.3.250

<img width="632" height="160" alt="image" src="https://github.com/user-attachments/assets/09861e80-3867-40c3-b37c-d002cbcdf002" />

Adding description to eth0 and eth1 for a better understanding of where they go.

<img width="777" height="77" alt="image" src="https://github.com/user-attachments/assets/a30853bd-7ada-4829-824e-81ee1aca3a8d" />

Setting the default gateway, so any VM that wants to broadcast out and go past the FW is able to do so. 

<img width="780" height="42" alt="image" src="https://github.com/user-attachments/assets/9894fea5-ab5d-4e8d-b912-3ff4b56e4b08" />

Configuring the domain name servers/name controllers, which are the cyberlocal ones:
* 192.168.4.4
* 192.168.4.5

<img width="602" height="97" alt="image" src="https://github.com/user-attachments/assets/77235f15-e97b-48da-9ede-faa2922872ee" />

Set DNS forwarding, and set the listen request for domain resolution on 10.0.17.2

Also set the allow from anyone using 10.0.17.0/24

<img width="730" height="120" alt="image" src="https://github.com/user-attachments/assets/2e0daa64-bc3b-48f5-9a80-03293acf9479" />

Creating NAT Rules
* The idea is that it will see any 10.0.17.# and then masquerade that IP address as the router IP address when it is set out to the WAN. 
* Can increment the rules by 10 - as shown in the first rule
* The 2nd command shows that the outbound interface will connect to the cyber network 
* The 3rd command shows the masquerading translation

<img width="781" height="132" alt="image" src="https://github.com/user-attachments/assets/04e90957-3ff2-49ea-824c-99cbbcb4fdf4" />

Changing the hostname to 480-FW-Lily
* Then Commit, Save, exit!

<img width="660" height="60" alt="image" src="https://github.com/user-attachments/assets/10250281-480f-420f-ad96-3612ed6f57ed" />

Testing by pinging Google

<img width="662" height="188" alt="image" src="https://github.com/user-attachments/assets/cf219f4d-163e-4981-8f76-1e8959e8f6b9" />

Result after everything:

<img width="777" height="146" alt="image" src="https://github.com/user-attachments/assets/d1b52b82-1fc2-4b90-8260-dbf36082bfed" />

*** 

## MGMT/WAN VM

Enter the Machine 

Install Xbuntu using the Installer below
* Stick with the defaults until very specific questions arise 

<img width="96" height="95" alt="image" src="https://github.com/user-attachments/assets/a3e36e84-8d8f-4455-8699-a051c754b64e" />

Creating the champuser account

<img width="480" height="228" alt="image" src="https://github.com/user-attachments/assets/11dff2cd-4700-47f8-a066-408de7dc075c" />

Review of everything

<img width="421" height="417" alt="image" src="https://github.com/user-attachments/assets/57f3234e-baee-404b-9b66-d61d063df0e4" />

Once it is finally installed, move on to configuration


Xubuntu-wan MGMT: 
* IP address = 10.0.17.100/24
* Gateway = 10.0.17.2

Link to Documentation for xUbuntu Setup 
* [Lab-1](https://github.com/LPouliot/Junior-Spring-SEC-350-Enterprise-and-Network-Security-Controls/wiki/Lab%E2%80%9001)
* [Lab-2](https://github.com/LPouliot/Junior-Spring-SEC-350-Enterprise-and-Network-Security-Controls/wiki/Lab%E2%80%9002%E2%80%902)

<img width="528" height="277" alt="image" src="https://github.com/user-attachments/assets/c4d5f40c-9415-4bd8-94cf-ca12bba2cf8d" />

Make sure it is selected instead of the other connections 

<img width="157" height="70" alt="image" src="https://github.com/user-attachments/assets/389b107e-70bc-4b97-ba3d-c04824e8d61e" />

The new IP is up and running! 

<img width="581" height="197" alt="image" src="https://github.com/user-attachments/assets/79038b17-8145-4a93-b2d9-b9a452ec4942" />

Adding a new admin user and making them a usermod with sudo privileges
* `sudo adduser admin`
* `sudo usermod -aG sudo admin`

<img width="512" height="358" alt="image" src="https://github.com/user-attachments/assets/8ed0cbe1-7231-434d-a114-1ccb15c69c26" />

Now it’s time to use the given script at the start of the lab:
* https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh 

What the script completes:
* Update and upgrade apps 
* Installs remote desktop 
* Installs ssh, removes old keys, 
* Ensures MAC addresses are not captured in udev 
* Echoing the Xubuntu hostname
* Cleaning apt-get 
* Remove machine-id 

Command to enter root:
* `Sudo -i`


wget the **raw** https of the script, which was posted on GitHub code section
* Beside the edit code, there is a button called raw

The name of the .sh file is Ubuntu-Script 

<img width="778" height="130" alt="image" src="https://github.com/user-attachments/assets/5e29f6cb-05e9-416a-ab70-aa81a18620af" />

Turning the ubuntu-desktop.sh into an executable 

Then executing the program located in the current directory (which is the Ubuntu Script)

<img width="353" height="36" alt="image" src="https://github.com/user-attachments/assets/e525a726-f284-452c-a430-4a87402190df" />

Once it finally downloads, remove .deb files that were left over from the installation 

<img width="780" height="67" alt="image" src="https://github.com/user-attachments/assets/3388207d-e0b9-4f54-ad22-2ac15241c041" />

Then shutdown!

<img width="282" height="16" alt="image" src="https://github.com/user-attachments/assets/048be5a7-1634-43a8-92f1-c83189ae7424" />

Edit the settings of the MGMT VM and remove the CD-ROM, changing it to Host Device

<img width="776" height="96" alt="image" src="https://github.com/user-attachments/assets/f966395a-77d6-4439-9844-39a9b8141ecd" />

Then take a new snapshot 

<img width="571" height="262" alt="image" src="https://github.com/user-attachments/assets/013cbcaa-cfaf-4cb1-a9c9-bc2292573e6d" />

Head back to settings and change the Network Adapter from VM Network to 480-Internal/WAN 

<img width="602" height="67" alt="image" src="https://github.com/user-attachments/assets/77a62796-afeb-4f58-a959-762228bee2c1" />

Log in using the new Admin account, and also apply the new system hostname 

<img width="576" height="86" alt="image" src="https://github.com/user-attachments/assets/79076bd7-ad18-4b4a-968a-87e0605df4b8" />

*** 

### Troubleshooting

When attempting to enter Firefox to look up champlain.edu, it kept failing. Tested:
* Pinging 8.8.8.8 
* Pinging 10.0.17.2 (the gateway)

But both pings failed. However, pinging the MGMT-VM from the Firewall VM was successful, showing that it was a problem within the MGMT-VM. 

The network configuration for the VM was unchanged. 

Steps to Solution:
* ip neigh show - a command that displays ARP resolution
* * When the command was used, it displayed STABLE, which means the machine had previously communicated, but the ARP entry hadn’t been refreshed. 

<img width="650" height="52" alt="image" src="https://github.com/user-attachments/assets/1359f425-6cdd-4668-9198-8c8f288661e0" />

**Solution:**
* sudo ip neigh flush dev ens34
* ping 10.0.17.2
* ip neigh show
* * ARP (Address Resolution Protocol) is how devices find each other’s MAC addresses within a local network. The command clears the ARP cache for the ens34 interface, allowing the outdated connection to be removed and re-learning the gateway MAC address. 

<img width="777" height="342" alt="image" src="https://github.com/user-attachments/assets/a3063e9c-353e-4de3-a8c7-e3ca4a379814" />

*** 

## IMPORTANT / Another Solution to the problem 

**Do not suspend VMs while working**; suspension completely freezes the VM and network connection.

Suspending the FW-VM freezes the connection, so MGMT was unable to reach the firewall and beyond because of it. 

Solution:
* Snapshots! 

***

## Deliverables

You do need to capture in your video a structured walk through of the content you've authored for this assignment.  Make sure to meet the journal requirements specified below.  Work on your production values because in this day and age, video demonstrations are a valid means to communicate.

Include: Link to TechJournal and share Github to Ryan, along with the video 
* Ryan’s Git: rtgillien 

A video that demonstrates the test case shown in the proof video

Make sure to demonstrate
* from xubuntu-wan tracepath to champlain.edu with 4 hops, print out the IP address as well (see switches in video)
* Named xubuntu-wan administrative user
* Your IP is 10.0.17.100
* browse to or curl champlain.edu 

At the end of your video demonstration, capture a structured walk through of all the wiki content you generated in support of this milestone
* Expectations and advice for your tech journal can be found in this [document](https://docs.google.com/document/d/1F1VYJZF-9Kv0YPG9NZG0iDYHYI1yMJMs4IWZtpxXwRo/edit?usp=sharing) and include:
* * Detailed configuration and build steps to include links to any configuration files you need to generate.
* * A chronological diary of events by day that indicate those things you accomplished.

Grading Criteria.
* You must meet all the requirements to move on, this includes evidence of comprehensive and professional documentation and journaling.

## [Link to Video](https://drive.google.com/file/d/14UmSXhqFaFLVudyO55lz9TFrSAApD_GC/view?usp=sharing)

***
