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

# 9.1 Server Linked Clone & Static IP

### Goals
* Use 480 Utils to spin up a new 2019-server (Linked Clone from your 2019 Server Base) which will be a Domain Controller for the BLUE network (dc-blue1)
* Create a new 480 Utils Function to set a static IP configuration on the new Windows VM (dc-blue1) (if you don’t have this functionality already)

## Tasks

Use 480-utils to create a linked clone of the Server 2019 base (480-DC01-Lily), drop it on the BLUE-LAN, and call it dc-blue1. Function should exist from a prior lab
* Functions:
* * CreateClone -conf $conf
* * SetNetwork -conf $conf

<img width="920" height="385" alt="image" src="https://github.com/user-attachments/assets/671b9297-74f3-43c6-8fed-f69acf25b7d0" />

<img width="818" height="561" alt="image" src="https://github.com/user-attachments/assets/6aec9aa5-6693-4d7e-80e1-d17cefbf8a59" />

Start dc-blue1 (Use Start-VM Function from prior lab)

<img width="821" height="418" alt="image" src="https://github.com/user-attachments/assets/979365f5-edfc-4674-ba81-7b9ca1eae4eb" />

<img width="238" height="125" alt="image" src="https://github.com/user-attachments/assets/7c57e075-b6be-4b52-a3cb-93a7e24761c5" />

<img width="672" height="38" alt="image" src="https://github.com/user-attachments/assets/01fe880c-5e00-4efa-9cf2-cfc4f9563346" />


## New 480-Util Function 

Create a new function in 480-utils that can set a static ip of for windows systems using the Invoke-VMScript powercli function.  
* This function, in addition to guest credentials, can call an operating system command like netsh 
* Set the blue1-dc's static ip to 10.0.5.5, set the netmask, gateway and name server appropriately.

### Tips: 

Research the Invoke-VMScript function and see how it accepts the following parameters

Links: 
* [Invoke-VMScript Overview](https://powercli-core.readthedocs.io/en/latest/cmd_invoke.html#invoke-vmscript)

Research:
* The virtual machines must be powered on and have VMware Tools installed. 
* Network connectivity to the ESX system hosting the virtual machine on port 902 must be present.

> -VM -  Specifies the virtual machines on whose guest operating systems you want to run the script.
>
> -ScriptText - Provides the text of the script you want to run. You can also pass to this parameter a string variable containing the path to the script.
>
> -GuestUser  (e.g. deployer) - Specifies the user name you want to use for authenticating with the virtual machine guest OS.
>
> -GuestPassword  (e.g. deployer’s password) - Specifies the password you want to use for authenticating with the virtual machine guest OS.
>
> -ScriptType - Specifies the type of the script. The valid values are PowerShell, Bat, and Bash. If the virtual machine OS is Windows, the default value is PowerShell. If the virtual machine OS is Linux, the default value is Bash.

* Create a 480-Utils function called something like “set-windows-ip” that accepts the needed Invoke-VMSript parameter values from the 480Drive.ps1 script

* Do not store guest password in script.  Here are some tips for securely handling password in you 480Driver.ps1
> variable using Read-Host and -AsSecureString
> 
> Then convert to a new variable (password object) using System.Net.NetworkCredential…

* netsh interface ip set address … and

* netsh interface ip set dns servers … are helpful commands
* * NOTE: you will need the interface name of the adapter on dc-blue1 - likely “Ethernet0”

* Notes for netsh commands - [here](Specifies the type of the script. The valid values are PowerShell, Bat, and Bash. If the virtual machine OS is Windows, the default value is PowerShell. If the virtual machine OS is Linux, the default value is Bash.)

Steps:
* Select the VM
* Grab Guest username and password
* Password protect
* Set:
* * static ip (10.0.5.5) 
* * netmask (255.255.255.0)
* * gateway (10.0.5.2)
* * name server (10.0.5.2)
* Use the Invoke-VMScript function with the parameters above



### Resources

9.1 [Overview Video](https://drive.google.com/file/d/1djFMPoanQzeIjjKphrKkyYTW6ZAzOGH9/view?usp=sharing)

9.1 [Proof Demonstration](https://drive.google.com/file/d/1FV3wwdU4aVK4qj2u1A9hynCl6WeDsF1Y/view?usp=sharing)


### `Deliverable 1.`  In your video recording, run your set ip function and then ssh into the new ip, do an ipconfig /all.













