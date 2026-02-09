# Milestone 3 - vCenter Cont. (SSO Integration)

This is a continuation of milestone 3, where we will finish updating vSphere and configuring our SSO (Single-Sign-On) provider

***

## Resources

[vcenter build demo video](https://drive.google.com/file/d/10-ZEVxxzkSnT_oes68sXKnrpwc8jPEZT/view?usp=share_link) 

(same as milestone 3)


*** 

## Checking vCenter 

Check the status of vCenter through Server Management

<img width="602" height="422" alt="image" src="https://github.com/user-attachments/assets/f575b213-ea65-479b-bd9d-69cb62a39fd3" />

Be sure to double-check your time server on vCenter; it must be synced to the same NTP server. 
* Checking and fixing the time zone and time synchronization on vCenter: 

<img width="648" height="280" alt="image" src="https://github.com/user-attachments/assets/cbf4059d-289a-44ed-8ad8-b14e965cbe9d" />

***

## Checking the AD Environment (DC1)

The w32tm command-line tool, run in an elevated command prompt, manages the Windows Time Service (w32time)
* `w32tm /query /status`

***

## Troubleshooting 

This sync time is very wrong 

<img width="492" height="203" alt="image" src="https://github.com/user-attachments/assets/1e87b414-281a-469e-8458-9f17293bfbe5" />

And pool.ntp.org appears to be gone? 

<img width="527" height="268" alt="image" src="https://github.com/user-attachments/assets/e86d0723-869d-45aa-83d8-59358f1f6e88" />

The Problem:
* It seems that pool.ntp.org requires UDP port 123 to communicate. And that the port doesn’t seem to be going through the Windows firewall.

<img width="781" height="178" alt="image" src="https://github.com/user-attachments/assets/867abb13-2c7a-459a-ac08-2aa59e71349c" />

Steps to Solution:
* Attempted to allow the 123 udp port within the inbound and outbound of the firewall

<img width="751" height="378" alt="image" src="https://github.com/user-attachments/assets/eca20062-e40a-40c8-9715-1a943304e440" />

<img width="423" height="195" alt="image" src="https://github.com/user-attachments/assets/85ba36ce-9f3e-444a-bd1b-ed15f3138284" />

<img width="447" height="178" alt="image" src="https://github.com/user-attachments/assets/6dd2e549-6314-4261-be4a-b76c9d5ea695" />

Then attempted a forced sync configuration 

<img width="780" height="116" alt="image" src="https://github.com/user-attachments/assets/042d9b45-0530-463b-8677-aa21dab259c3" />

*** 

## Checking the AD Environment (DC1) | Attempt #2 

Using the following code to check the status of the Sync Time
* `w32tm /query /status`

<img width="663" height="273" alt="image" src="https://github.com/user-attachments/assets/0d09a9c5-f6dc-4d11-b510-3306421c4bcd" />

Hurrah!

***

## Add a new Datacenter within vSphere

<img width="657" height="408" alt="image" src="https://github.com/user-attachments/assets/87dcc737-0c71-47ae-ad38-69d29816e043" />

<img width="553" height="235" alt="image" src="https://github.com/user-attachments/assets/3b42d8b2-6994-46e1-b52d-403e667814bf" />

***

## Add a new Host

<img width="272" height="108" alt="image" src="https://github.com/user-attachments/assets/55b8944a-a8c6-43ec-93cb-8ed6a1fd2f3b" />

Utilized the IP address of super24 
* Along with the username and password of the ESXI

<img width="512" height="203" alt="image" src="https://github.com/user-attachments/assets/50597720-f796-465c-8aff-83c0cb5fd88a" />

<img width="537" height="217" alt="image" src="https://github.com/user-attachments/assets/c198ffca-6e45-4f75-a0ad-b5be40a7359b" />

<img width="692" height="346" alt="image" src="https://github.com/user-attachments/assets/f8997b0a-b159-40f1-ac03-8a7791d78b4b" />

<img width="652" height="312" alt="image" src="https://github.com/user-attachments/assets/37ad681c-afbf-4613-a1b5-51c0d3c67f20" />

<img width="665" height="381" alt="image" src="https://github.com/user-attachments/assets/e9065d7a-d9c8-4c09-b36e-53bb6ad569be" />

<img width="763" height="112" alt="image" src="https://github.com/user-attachments/assets/bc1fabf7-a490-483d-b1ab-dc63a489329e" />

<img width="712" height="492" alt="image" src="https://github.com/user-attachments/assets/6340980f-d44d-47c4-9978-ec39a913cd11" />

They are all here!

<img width="432" height="316" alt="image" src="https://github.com/user-attachments/assets/cb90e51e-6877-4b25-95cf-c64845a152c0" />

***

## Joining the lily.local AD Domain

Add lily.local SSO provider as default
* Within vCenter, go to: Administration > Single Sign On > Configuration

<img width="740" height="512" alt="image" src="https://github.com/user-attachments/assets/9692db84-cd65-45a7-a1df-e5df30b95796" />

To join the domain in vCenter, enter creds for your domain admin!

<img width="497" height="308" alt="image" src="https://github.com/user-attachments/assets/c8449a26-a279-4974-80f4-9ffa208878bb" />

Reboot the vCenter Server once more for the identity source to be added
* Use the management interface! Don’t just unplug your server
* Warning: it may take a few minutes, and some errors may pop up, just give it time!

<img width="677" height="378" alt="image" src="https://github.com/user-attachments/assets/4f19e654-ad7b-4f9b-ba9d-ddbb2db0716f" />


*** 

## Add lily.local as an Identity Source 

Go back to Administration > Single Sign On > Configuration > Identity Sources, then ADD

<img width="602" height="437" alt="image" src="https://github.com/user-attachments/assets/35f8d8d3-55b8-4104-800a-acd5724566a1" />

*** 

## Add lily.local to Domain Admins to the vCenter Administrators group

Make sure to select the right domain from the dropdown list

It should be Users and Groups within SSO, specifically Groups.

<img width="582" height="346" alt="image" src="https://github.com/user-attachments/assets/5a8d4fa1-2242-4352-9664-0f36fff707df" />

<img width="552" height="301" alt="image" src="https://github.com/user-attachments/assets/e50e9b69-4854-499d-89d5-d56b88cea93c" />

Logout and login using the named domain administrator

<img width="1875" height="377" alt="image" src="https://github.com/user-attachments/assets/5eb4aec8-31cb-4516-92b6-74730ac6d6e5" />

*** 

## Deliverable 1:

Shows you are signed into a named administrator ([yourname-adm@yourname.local](mailto:yourname-adm@yourname.local)) and shows me your AD connection and identity provider. Upload this video in your text submission or provide a link to your video hosted on google drive or github.

Include in your video a walk through of your techjournal

***

## Grading Criteria.

You must meet all the requirements to move on, this includes comprehensive and professional documentation and journaling.








