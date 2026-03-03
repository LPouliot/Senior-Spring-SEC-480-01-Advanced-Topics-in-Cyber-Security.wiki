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

## Deliverable 1.  Provide a demo of your two new functions Here's a sample [demo](https://drive.google.com/file/d/1dgpiTkjudn-wFGqUwO5aOlivpatoI4K9/view?usp=sharing)

## 6.2 blueX-fw and more utility functions


























