Milestone 3 - vCenter Cont. (SSO Intergration)

This is a continuation milestone 3 where we will finish updating vSphere and configuring our SSO (Single-Sign-On) provider

***

## Resources

[vcenter build demo video](https://drive.google.com/file/d/10-ZEVxxzkSnT_oes68sXKnrpwc8jPEZT/view?usp=share_link) 
* (same as milestone 3)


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

***


























