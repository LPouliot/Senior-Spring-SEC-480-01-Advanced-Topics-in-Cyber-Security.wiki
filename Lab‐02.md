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

















