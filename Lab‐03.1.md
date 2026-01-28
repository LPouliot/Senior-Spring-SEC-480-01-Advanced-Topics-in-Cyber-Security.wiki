# Milestone 2.1 - AD

Milestone 1 should be completed, we are going to augment our architecture further by deploying Windows Domain Controller, sysprepping & imaging, and then configuring AD services from powershell.

***

## Requirements

In this lab you will create a sysprepped windows server 19 baseline.

***

## DC1 / Base Image VM creation 

Installing Win Server 2019:

Pull ISO to your datastore on ESXI
* ISOs: X:\ISOs\S25\SYS480

Create new VM: 
* 2cpu 
* 4gb RAM, 
* 90gb HDD, 
* Network adapter on VMNet for now
* SELECT THIN PROVISION
* * 4gb sounds low, but we will be mostly just interfacing via SSH after install, you can always change these settings later on if it gets laggy

<img width="621" height="322" alt="image" src="https://github.com/user-attachments/assets/10c6bc4e-a153-46f6-8a80-6e0c701e33a2" />

<img width="625" height="122" alt="image" src="https://github.com/user-attachments/assets/957b0426-1879-4ae3-8ee3-21e5a0c54bee" />

<img width="622" height="337" alt="image" src="https://github.com/user-attachments/assets/ead03e03-0218-4235-9205-25f0f6b2bf41" />

<img width="622" height="218" alt="image" src="https://github.com/user-attachments/assets/de0855b0-1eae-42e7-8232-8ef327b1eafc" />

Enter the VM and start 

<img width="623" height="353" alt="image" src="https://github.com/user-attachments/assets/aa3ab771-22d1-49f2-a327-8e91066be09f" />

In the next page, click Install now- the big button in the middle 

Select the Standard Desktop Experience 

<img width="626" height="315" alt="image" src="https://github.com/user-attachments/assets/e2be235e-6063-4b3a-8c56-26558c70d6e6" />

Select the Custom Install Windows Only
* The next page should only have one drive available to be installed on. Click on that

<img width="610" height="254" alt="image" src="https://github.com/user-attachments/assets/6903cb01-a3a8-45b2-a5a1-e169fe808082" />

When prompted to make a password, Don’t set the admin password yet!! 
* On the screen where you are prompted to set an admin password, use `CTRL+SHIFT+F3` to enter audit mode


**Do NOT touch the small open dialogue** (‘system preparation tool) 

<img width="547" height="397" alt="image" src="https://github.com/user-attachments/assets/77e88a11-c3da-481b-9c4d-36d3aba402bc" />

Instead, Open Powershell, enter ‘sconfig’

<img width="570" height="188" alt="image" src="https://github.com/user-attachments/assets/8dd80538-1322-456f-8ca2-8f7251d8e985" />

Select 5: Change to manual windows updates

Select 9: Change timezone to Eastern

<img width="530" height="377" alt="image" src="https://github.com/user-attachments/assets/f0660efc-1273-4135-a3fb-03389a2d4e4a" />

<img width="616" height="346" alt="image" src="https://github.com/user-attachments/assets/2bdc11a3-5994-4288-bab9-c4bd236ee81d" />


Select 6: Install updates - ALL (you will need an internet connection, or it will say ‘no applicable updates’)
* This is going to take multiple reboots, continue rebooting, searching for more updates and installing until no more updates are found!

<img width="624" height="175" alt="image" src="https://github.com/user-attachments/assets/dffd50ac-5887-44d4-9470-573de55db75b" />






