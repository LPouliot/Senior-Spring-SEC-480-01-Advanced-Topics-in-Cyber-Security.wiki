# Milestone 2.2 - vCenter

Milestone 1 and 2 should be completed, we are going to augment our architecture further by deploying vCenter and adding our esxi host to it.

***

## Resources

[vcenter build demo video](https://drive.google.com/file/d/10-ZEVxxzkSnT_oes68sXKnrpwc8jPEZT/view?usp=share_link) 

***

## Requirements

The rough steps you will take, document and test include:
* Download the vCenter to your datastore
* Run the installer on xubuntu-wan
* Create a datacenter called 480-yourname
* Add your superX esxi system to your datacenter as a host

***

## First Step

Note: 
* As of right now, the video references old vSphere/vCenter versions - we’re using 8.0! Also, the video mentions a spreadsheet of individual licenses for each student, that is no longer the case. Ignore licensing for now.

Install VCSA ISO within Datastore2 

<img width="510" height="223" alt="image" src="https://github.com/user-attachments/assets/b0811d37-8e2f-4594-a04a-1851b1c0fbc2" />

Ensure proper connection to & configuration of your domain
* On MGMT1, you will need to change your IPv4 settings use your domain controller as DNS server with a search domain of yourname.local
* `nmtui`

<img width="641" height="361" alt="image" src="https://github.com/user-attachments/assets/266fe6ee-272c-4bfd-997d-2a27fb0f5e55" />


Once that is done, ssh into the domain admin account 
* `LILY/lily-adm@10.0.17.4`

Ensure connectivity and nslookup for your super, which you can do by adding an entry for it in /etc/hosts
* Nslookup to vcenter.yourname.local will need to resolve in order for the vcsa install to work properly

<img width="782" height="302" alt="image" src="https://github.com/user-attachments/assets/94218eb3-6fa2-4ce2-bd3e-95e9c7179ca3" />

Create DNS records for your vCenter & ESXi (if you haven’t done so already)
* VCenter exists within the DNS name for type A entries. 

<img width="780" height="116" alt="image" src="https://github.com/user-attachments/assets/59455c39-31da-4f4d-877a-d660c8d7511d" />

* However, there isn’t one for ESXi. So, one will have to be made! 
* * Taking the IP address from the picture below, since I believe that to be the ESXI host client.

<img width="695" height="50" alt="image" src="https://github.com/user-attachments/assets/0ae8fb86-7f06-43a3-a8ba-478d7f5791b7" />

* * `Add-DnsServerResourceRecordA -Name "ESXi" -ZoneName "lily.local" -IPv4Address “192.168.3.224”`

* Result:

<img width="780" height="112" alt="image" src="https://github.com/user-attachments/assets/b8117553-0326-414d-9e03-f8ca7cd93077" />

Time server settings sync between host & DC are very important!

<img width="780" height="136" alt="image" src="https://github.com/user-attachments/assets/642351d9-25cb-4478-9fe8-66e4e3b0826b" />

Ensure your ESXI host is synched to ntp.org
* Host->manage>time & date> NTP Server: pool.ntp.org

<img width="547" height="286" alt="image" src="https://github.com/user-attachments/assets/bb07cab4-6450-4c01-a069-bf6c1cae759a" />

* Go to services, find NTP service, ensure it is started and set to start/stop with host

<img width="777" height="110" alt="image" src="https://github.com/user-attachments/assets/7c70054a-8f43-4df1-b1c6-891b4ae3e275" />

<img width="578" height="277" alt="image" src="https://github.com/user-attachments/assets/d9143648-efa5-4ee9-9fee-9b605e924259" />

Within MGMT, still ssh-ed into lily-adm, add the following commands to ensure your ESXI host is synced to ntp.org. 

<img width="782" height="333" alt="image" src="https://github.com/user-attachments/assets/23174dfa-4e28-4e14-a455-8feb6fbbb962" />

On MGMT1 - Mount your VCSA ISO 
* Make sure that your CDROM is connected

<img width="623" height="200" alt="image" src="https://github.com/user-attachments/assets/872026dd-a0cb-4e28-9952-01b2aaf53fb7" />

Exit ssh - since this was installed on the mgmt VM. 

Once mounted, navigate to 
* `/media/user/VMWare VCSA/vcsa-ui-installer/lin64`
* Then run `./installer`

<img width="712" height="252" alt="image" src="https://github.com/user-attachments/assets/e0e74fa2-dfda-4033-a60c-8d02cba8bb82" />

*** 

## Troubleshooting:

Ran into a problem where I kept getting this error when trying to run the installer 

<img width="781" height="103" alt="image" src="https://github.com/user-attachments/assets/b792b268-c2f2-4a3e-9a55-07d857e449fe" />

The error is related to the SUID sandbox security feature in Chrome/Chromium. The installer is trying to launch a Chromium-based UI, but it's finding permission issues with the sandbox helper binary.

Solution:
* Run it without a sandbox
```
`./installer  - -no-sandbox`
```
* It gave out an answer as if it was going to fail again, but the installer showed up.

<img width="782" height="298" alt="image" src="https://github.com/user-attachments/assets/b2a27a18-3b28-4ff3-a67a-f0363be44e59" />

***

## Install vCenter 

This process takes 2 stages, each stage will prompt you for some configuration settings, and then grace you with a progress bar. Each stage will typically take 10-20 minutes to finish once you reach the progress bar - grab a coffee and be patient with it!


<img width="538" height="492" alt="image" src="https://github.com/user-attachments/assets/fc678182-8b9c-4219-99d0-f223b054bd83" />

<img width="787" height="317" alt="image" src="https://github.com/user-attachments/assets/baa248a8-9406-4a4e-a828-af1c187055f1" />

New root password for VMware vCenter Server

<img width="771" height="242" alt="image" src="https://github.com/user-attachments/assets/715067f3-3290-437d-b48a-59e336983105" />

<img width="742" height="431" alt="image" src="https://github.com/user-attachments/assets/bd1c6808-9a66-4788-ba47-1e1d242e3224" />


Decided to use datastore1, as it has more space. 
* Include Thin Disk Mode!!

<img width="767" height="393" alt="image" src="https://github.com/user-attachments/assets/be64b504-5890-45b3-8414-c8648b9f4069" />

<img width="752" height="428" alt="image" src="https://github.com/user-attachments/assets/454e0084-08cd-4c46-bf7d-f3279a4c9025" />

<img width="738" height="393" alt="image" src="https://github.com/user-attachments/assets/4e0f44bc-b41f-4910-8290-0e73c1db03f7" />

Result:

<img width="781" height="413" alt="image" src="https://github.com/user-attachments/assets/ec62fc78-2bdf-487e-983e-e2a8666a86e3" />

<img width="777" height="396" alt="image" src="https://github.com/user-attachments/assets/6a8342ce-5449-481a-988b-7b75ffd4aedd" />

<img width="786" height="257" alt="image" src="https://github.com/user-attachments/assets/210a9ff3-bd79-4f26-a4e5-18446e0a5d41" />

<img width="783" height="252" alt="image" src="https://github.com/user-attachments/assets/a943e00b-649c-41b7-ad18-74b5294e9a5b" />

<img width="751" height="308" alt="image" src="https://github.com/user-attachments/assets/9a658bd3-0c5b-442d-a5a8-15dc57a49e8e" />

<img width="782" height="427" alt="image" src="https://github.com/user-attachments/assets/1d9c2890-51c6-4681-a0b2-f9b8eebc09b5" />

<img width="781" height="398" alt="image" src="https://github.com/user-attachments/assets/15cd64bc-6867-4adf-993b-cd5c609e7286" />

<img width="777" height="237" alt="image" src="https://github.com/user-attachments/assets/238f5eb3-e0f4-4480-b532-c70cecd4c1ec" />

***

## Entering vCenter

Use the following https
* `https://vcenter.lily.local:433`


Login using the following user:
* `administrator@vsphere.local`

<img width="783" height="432" alt="image" src="https://github.com/user-attachments/assets/14d1fcfd-64db-40d0-9258-3c37c0c2e76f" />

**If needed**

Enter management portal (uses root as login)
* https://vcenter.lily.local:4580

This lab will pause here and continue in a mini lab that will be tacked onto next week to give some breathing room, but we aren’t done with vCenter! We still need to integrate SSO and do some updates.

***

## Deliverables

Take a quick demo video that shows the running VCSA VM. Upload this video in your text submission or provide a link to your video hosted on google drive or github.
Include in your video a walk through of your techjournal

***

## Grading Criteria.

You must meet all the requirements to move on, this includes comprehensive and professional documentation and journaling.






