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

## Troubleshooting 

With our environment, the default network adapter inside the cloned Windows Server VM did not initialize correctly, so Windows didn’t detect any usable network interface. 


To fix this, we had to add a second network adapter in vSphere. However, adding a second adapter introduces another issue.
* Windows will often prefer the DHCP address from the first adapter instead of the static IP you configure on the second one. 

To work around this, we set a “fake” static IP on the adapter we intended to use, then disabled or removed the original DHCP adapter. This entire problem would be avoidable if the base VM had VMware Tools installed properly and the network adapter had been recognized on first boot.


### `Deliverable 1.`  In your video recording, run your set ip function and then ssh into the new ip, do an ipconfig /all.


New function within 480-utils.psm1:

```
## Milestone 9 ##

# Function that set a static IP fpr windows systems 
# By ysing the Invoke-VMScript Powercli 
# Can call an OS command like Netsh and setup guest credentials

function Set-WindowsIP {
    Write-Host "Select the VM to set a static IP on" -ForegroundColor Cyan
    $vm = Select-VM

    if (-not $vm) {
        Write-Host "No VM selected." -ForegroundColor Red
        return
    }

    $user = Read-Host "Enter the Windows username"
    $pass = Read-Host "Enter the password for $user" -AsSecureString

    # convert secure password
    $plain = [System.Net.NetworkCredential]::new("", $pass).Password

    # hard-coded for blue1 dc
    $cmd = @"
netsh interface ip set address "Ethernet0" static 10.0.5.5 255.255.255.0 10.0.5.2 1
netsh interface ip set dnsservers "Ethernet0" static 10.0.5.2
ipconfig /all
"@

    Write-Host "Applying static IP settings..." -ForegroundColor Yellow

    $result = Invoke-VMScript -VM $vm `
        -ScriptText $cmd `
        -GuestUser $user `
        -GuestPassword $plain `
        -ScriptType bat

    Write-Host $result.ScriptOutput
    Write-Host "Static IP set successfully." -ForegroundColor Green
}
```

***

## ADDS Deployment over Ansible

Goals:
* Create an Ansible Playbook to do the following on dc-blue1 to do the following
* Set the local admin password
* Set the hostname (followed by reboot)
* Create a New Forest/Domain called something like BLUE.local (reboot)
* Create OU structure in AD


Tasks:

There are multiple ways to complete this deliverable. Researching and using current/updated ansible docs and guides will help

Helpful to create a windows.yml inventory file and a “servers” children group
* Add needed variables

### `The suggested rundown of potential tasks for the playbook:`

Set the Local Administrator's Password:
* Do not code the password in the playbook or inventory - request during execution using “var_prompt” with “private:yes” at start of playbook

Set the hostname:
* See win_hostname:
* The system will need to reboot after hostname change - so can create a task using “win_reboot:”

Create a new forest using an existing ansible module **and store a register  variable indicating the domain was installed:**
* win_domain: 
* Use something like “register: domain_install” to register the variable “domain_install” with results of the task

Another reboot is required after forest creation:
* Create a new task for the reboot
* Can specify the register variable as a condition (e.g. when:domain_install.reboot_required) to work with the win_reboot: module
* you may have to create a **pause** for while dns services start up.
* Using the test_command parameter with win_reboot: such as         test_command: 'exit (Get-Service -Name DNS).Status -ne "Running"'

Add a DNS Server Forwarder
* win_shell:
>
> To call Add-DnsServerForwarder

Create an OU structure (there are many ways to do this) similar to this:

blue1
* * Accounts
> 
> Groups

Computers
> Servers
> 
> Workstations

Can create a ps1 script and call it with ansible

Or can use “win_psmodule:” with ActiveDirectoryDCS ps module and win_dsc: in ansible

### Ansible Files:

The following four Ansible files were created to complete the following tasks: 


`windows.yml` - Ansible Inventory 
* The Ansible inventory file listing the Windows host. This tells Ansible where the DC is and is used by dc-setup.yml to target the host.


`servers.yml` - Group Variables 
* A variable file for all hosts in the servers group. dc-setup.yml reads these values when renaming the host and creating the domain.


`dc-setup.yml` - The Playbook 
* The main Ansible playbook that automates the entire domain controller setup. It uses variables from servers.yml, targets the host defined in windows.yml, and copies and executes the OU script ou.ps1.j2


`ou.ps1.j2` - OU Script 
* A PowerShell script template that creates the BLUE1 OU structure. Copied to the Windows Server by dc-setup.yml and is executed after AD DS is fully initialized.
* The OU script creates the folder‑like structure inside Active Directory where all BLUE1 users, computers, and groups will eventually live. It’s kept as its own script because PowerShell handles nested OU creation more reliably than Ansible.

### WinRM Setup

When attempting to establish a connection with the Windows DC1 blue server, this kept failing. We have come to the conclusion that the Windows server needed to have [WinRM](https://oneuptime.com/blog/post/2026-02-21-how-to-use-ansible-to-manage-windows-hosts-with-https-winrm/view) setup for Ansible to communicate properly.

Within the Windows Server:
```
Set-Item WSMan:\localhost\Service\Auth\Basic -Value $true
Set-Item WSMan:\localhost\Service\AllowUnencrypted -Value $true
netsh advfirewall firewall add rule name="WinRM HTTP" dir=in action=allow protocol=TCP localport=5985
Restart-Service WinRM
```

To test the connection to Ansible:
```
ansible -i inventories/windows.yml servers -m ansible.windows.win_ping
```

### SSH Setup

As the lab requires an SSH login, it must be set up within the Windows Server

Run the following:

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

Start-Service sshd
Set-Service -Name sshd -StartupType Automatic

New-NetFirewallRule -Name sshd -DisplayName "OpenSSH Server" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```

Update the SSHD Config:

```
notepad "C:\ProgramData\ssh\sshd_config"

# Uncomment the lines: 
# PasswordAuthentication yes
# PubkeyAuthentication yes

Restart-Service sshd
```

## Resources:
[9.2 Overview Video](https://drive.google.com/file/d/1KKT6fJyuR3dEIVty6bsmylJY1UTOqxTb/view?usp=sharing)

[9.2 Proof Demonstration](https://drive.google.com/file/d/19uv85_uH8rru1yxwc88yslBtmhGJtqno/view?usp=sharing)


### `Deliverable 2.`  In your video recording, show the successful execution of your playbook, login as a domain administrator via SSH and issue the following commands.

Run the Ansible Playbook:
```
ansible-playbook -i inventories/windows.yml dc-setup.yml --ask-pass
```

SSH into the Windows Server:
```
ssh 'BLUE\Administrator'@10.0.5.5
```

The following lab required commands: 
```
hostname

whoami

Get-ADGroupMember -Identity "Domain Admins"

Get-ADOrganizationalUnit -LDAPFilter '(name=*)' -SearchBase 'OU=BLUE1,DC=BLUE1,DC=LOCAL' | Format-Table Name
```

### `Deliverable 3.`  In your video recording, walk your instructor through your 480Utils modifications as well as your ansible playbook, inventory files, and any jinja templates used for deliverable 2.



