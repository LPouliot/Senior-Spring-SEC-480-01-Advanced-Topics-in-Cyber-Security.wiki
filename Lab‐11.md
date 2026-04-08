# 480 Milestone 9 - Blue1.local

In this milestone, you will deploy Active Directory Domain Services to our BLUE1-LAN using a combination of PowerCLI and Ansible.

***

## File Configuration

A new and improved (hopefully) file setup for all of the code. 

Removed the files section within Ansible and kept Inventories (Variables) and Vyos (Playbooks). The () can be shifted slightly since not all code may apply directly. 

Modules has been kept the same
 
<img width="171" height="396" alt="image" src="https://github.com/user-attachments/assets/3d28fbb6-0e9e-45d7-9a8b-5ae16eff9a81" />

## Clone Removal

Rocky Clones 2-3 and Ubuntu Clone 1 have been removed for space

***

## 9.1 Server Linked Clone & Static IP

### Goals
* Use 480 Utils to spin up a new 2019-server (Linked Clone from your 2019 Server Base) which will be a Domain Controller for the BLUE network (dc-blue1)
* Create a new 480 Utils Function to set a static IP configuration on the new Windows VM (dc-blue1) (if you don’t have this functionality already)












