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














