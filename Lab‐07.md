# Milestone 6 - Blue Network and vyos Provisioning with Ansible

The intersection between Virtual Machine Automation and Physical Networking is interesting.  How do you provision a system that is meant to be on another network?  We will use a combination of PowerCLI to control the network the virtual machines are on and Ansible to adjust the actual virtual machine OS settings after deployment or ‘post-provisioning’.

***

## Milestone Overview

This lab we will be starting to branch off from our core environment to develop a new infrastructure for our end users called ‘BlueX’ (where X is your super #)

In order to segment this new environment and its hypothetical users from our existing infrastructure, we’ll segment it with a new virtual switch that we will create by adding the functionality into our 480-utils.

We will also clone a new firewall for our environment and write additional 480 utils functionality to do the following:
* Start & stop VMs by name
* Set VM network adapter settings

Finally, we will get an initial setup for Ansible with Ansible Ping.

***

## Videos

[Milestone 6 - Overview](https://youtu.be/kuusfIjTZ8A)

[Milestone 6.1 - Network Utility Functions](https://youtu.be/SFVOUPHLxvE)

[Milestone 6.2 - Cloning, Networking and Starting fw-blue1](https://youtu.be/9mIGWcfDrIE)

[Milestone 6.3 - Ansible Ping](https://youtu.be/u-PbcdSOk_U)

***

## Some help!

Natlie's GitHub proved to be very helpful and helped push my code in the right direction.
* Thank you! :D

## Link to Code:

[Here!](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/tree/main/Modules)

## 6.1 BlueX Networking

Extend 480-utils.psm1 to 
* Add a new function (e.g. called New-Network) that creates a Virtual Switch and Portgroup
* * Tips on helpful PowerCLI commands
> New-Virtual-Switch
>
> New- VirtualPortGroup
>
> Get-VirtualSwitch…

* Add a new function (e.g. called Get-IP) to get the IP, and MAC address from the first interface of a named VM.
* * Tips on helpful PowerCLI commands
> Get-NetworkAdapter can be used for mac address
>
> vm_object.guest.ipaddress can be used to pull ip
>
> May need to append [0] if multiple adapters and IP

### Deliverable 1.  Provide a demo of your two new functions Here's a sample [demo](https://drive.google.com/file/d/1dgpiTkjudn-wFGqUwO5aOlivpatoI4K9/view?usp=sharing)

***

## 6.2 blueX-fw and more utility functions

### Deliverable 2.  Use your cloning feature to create a new linked clone of your vyos base image called blueX-fw

<img width="788" height="592" alt="image" src="https://github.com/user-attachments/assets/fe27cc81-9e86-49fa-956d-9307c344ebd3" />

<img width="587" height="42" alt="image" src="https://github.com/user-attachments/assets/260f1797-3129-4d70-897d-f79909807570" />

<img width="313" height="183" alt="image" src="https://github.com/user-attachments/assets/f38a6ce2-8837-409c-9172-301071a248fe" />


Leave this VM powered off for now, in Milestone 6.2 we will be automating the vyos configuration with Ansble

### Deliverable 3.  Create a utility function within 480-utils.ps1 that will start a VM or VMs with by name. 

Add functions to start and stop VMs

Tips: 
* Powercli commands are Start-VM and Stop-VM
* Make sure to call your function something different than the PowerCli command as it can cause issues

INFORMATION:
* Had to move the new bluex-fw linked VM to the PROD folder, since it is the only folder connected within the JSON file, not the Linked or Full VM folders.
* This may have to be changed in the future so VMs will not be moved around. 

<img width="780" height="652" alt="image" src="https://github.com/user-attachments/assets/cdcb0e52-d5ee-440b-871d-29773adf2cba" />

<img width="775" height="277" alt="image" src="https://github.com/user-attachments/assets/2b5c2703-13cc-4939-8181-aac5f664cba3" />


### Deliverable 4.  Create a utility function called Set-Network within 480-utils.ps1 that sets a virtual machine network adapter to the network of your choice.  In your video, demonstrate this against the internal eth1 interface on fw-blue1. Here's a [demo](https://drive.google.com/file/d/1dlwClr738ZuB6vjhM4__ifof-lzh9bBg/view?usp=share_link) that covers Deliverables 2,3, and 4.

Add a function (e.g. Called Set-Network)  that lets you set the network on the different interfaces on a VM

Tips:
* Potentially Useful Powercli commands
* Get-VirtualNetwork
* Get-NetworkAdapter
* Set-NetworkAdapter
* For loop for interfaces can let you specify which interfaces you want to set

***

## 6.3 Ansible Ping

### Deliverable 5.  Install ansible and show your first ansible ping.  Here's a sample ([demo](https://drive.google.com/file/d/1dI0I1PW9H_WdrSJV3v7wPZmCcrGzMsYX/view?usp=sharing))

## Ansible Dependencies
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```

<img width="987" height="240" alt="image" src="https://github.com/user-attachments/assets/c6d14dbe-823d-487e-b723-bcf318730856" />


## The CFG Document

(This file already existed for me, but for documentation, this is how it is done)

Writing a new document via the command line. Basically, asking for non-strict host key checking on Ansible.
* Or else this will not work! 

```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

<img width="552" height="87" alt="image" src="https://github.com/user-attachments/assets/0e578e07-67a9-4fec-9225-6dff1e0a0fd4" />

## bluex-fw configuration

As mentioned in the video, the bluex-fw must be configured

Will be following the SP26 - SYS480 Network and Hypervisor Assignments to find the correct assignments, and will be following past documentation to configure this completely.  

Assignments: 	
> fw-bluex(eth0) 480-WAN - 10.0.17.200
>
> fw-bluex(eth1) BLUEX-LAN - 10.0.5.2
>
> Default Gateway - 10.0.17.2
>
> Nameserver - 10.0.17.4 
>
> Domain resolution - 10.0.17.2
>
> Allow forwarding from - 10.0.5.0/24

Things done:
* Changed eth0 and eth1
* Added descriptions to eth0 and eth1
* Set the default gateway
* Configure the domain name server/name controller
* Set DNS forwarding
* Set the listen request for domain resolution 
* Create NAT Rules 
* Change hostname to `bluex-fw`

<img width="865" height="180" alt="image" src="https://github.com/user-attachments/assets/2746d2f5-8281-4bae-aaa9-99000b3131f6" />

## bluex-fw specs

Taken from the GetIP function
>
> IP Address - 10.0.17.200


## Mentions 

As we use Ansible more moving forward, I want you all to keep security in mind. Ensure all playbooks, all inventories, templates, deployment files, configurations are synced up with Github and that your tech journal and associated reflections truly capture your progress and your technical steps for this milestone.  

**Do not put sensitive passwords, hashes or vault files in github.**

## Deliverable 6.  Provide a video overview of the github documentation, source code and reflections authored in support of this milestone.

<img width="877" height="512" alt="image" src="https://github.com/user-attachments/assets/c6f34152-3a51-48b9-b370-33f60dda6799" />


















