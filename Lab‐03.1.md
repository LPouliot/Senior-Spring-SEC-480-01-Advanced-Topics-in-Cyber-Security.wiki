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

Once that is finally done, it's time to:

Install VMware tools
* Right click in host console, guest OS - install vmware tools, this mounts to VM, then run in OS

<img width="545" height="372" alt="image" src="https://github.com/user-attachments/assets/b155d2ff-6bbd-4bb3-8e58-d6d22133b86c" />

<img width="612" height="398" alt="image" src="https://github.com/user-attachments/assets/93d6b29c-2f08-4af1-8556-750d3389ed0f" />


Typical is fine

<img width="730" height="280" alt="image" src="https://github.com/user-attachments/assets/28e50e48-7763-4e22-91d9-1edcad6c3f53" />

After you have installed all updates, VMWare tools, and restarted, then pull down the following Sysprep script: Sysprep script link: https://tinyurl.com/480sysprep 
* Sysprep generalizes the system. Used for mass deploying/cloning 
* The .sh file can be found within the code section

Use wget to download the file 

<img width="777" height="47" alt="image" src="https://github.com/user-attachments/assets/f6c9346e-5018-46c1-8a58-b90ea437eae1" />

<img width="778" height="488" alt="image" src="https://github.com/user-attachments/assets/c54d12c8-af05-463a-8cce-2c64685471a5" />

**It’s highly recommended to run each line individually in order**
* Some lines are commented; uncomment them before running
* When `$pw = Read-Host -AsSecureString` is reached, create the password then

***

## Troubleshooting:

When I kept trying to add a new password, it would never meet the right requirements.
So 

Solution: 
* I went into a new PowerShell prompt and typed secpol.msc to enter Local Security Policy. Through there, I entered Account Policies > Password Policy > Password must meet complexity requirements. Click that and then change it to disabled. 

<img width="785" height="271" alt="image" src="https://github.com/user-attachments/assets/c2341e87-e66b-4878-87cc-1b30ff213703" />

***

## Continue Installing 

Still going one by one line at a time 


When you reach the following command, stop and reboot.
* `‘C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml’`
* (looks like two commands in the script, but it is one)

<img width="780" height="55" alt="image" src="https://github.com/user-attachments/assets/82b78a13-eddc-448d-b0ae-38127921206b" />

When run, you may encounter a pop-up saying ‘sysprep tool is already running’, if so reboot again and run that sysprep command again manually
* Once you are booting into a normal windows login screen and can no longer enter audit mode, your sysprep has completed

(Since there was one more command in the script, I did it once the bootup was completed)
 
<img width="778" height="57" alt="image" src="https://github.com/user-attachments/assets/4ec38c70-bf88-43dd-88b3-cbf408cb2278" />

Finally, shut down and remove the CD/ISO from the VM in VM settings in ESXI

Remove the Network Adapter and replace it with 480-Internal, then change the MAC address as All Zeros- no MAC address assigned. 

<img width="772" height="357" alt="image" src="https://github.com/user-attachments/assets/39d7fef5-bd17-4e00-b415-4a5da4f58bf2" />

Make sure you’re VM is powered off and take a snapshot, name it ‘Base’

<img width="442" height="325" alt="image" src="https://github.com/user-attachments/assets/ad778759-c9e2-4c1e-9712-8ad679e0c736" />

You now have a clean snapshot of a Windows Server 19 we will use in future labs. You will also continue to use the VM now to set up as DC1 for your core infrastructure, but having that clean snapshot is crucial, especially for future deployment/provisioning labs. Hold on to that clean snapshot, but moving forward we will continue with this VM as normal for setting up AD.

*** 

## Setting up AD for the Windows VM

For this part, there is no demo and I won’t outline the steps other than basic deliverables. You are expected to do the AD setup remotely from your Xubuntu management box via powershell commands and document all of them! 
* you can sign-in to the gui console normally in order to set the IP manually (according to the [IP assignments sheet](https://docs.google.com/spreadsheets/d/1rl8BrMFa16staXtScZQOiQx9QQJQ-XNm-N5b4oof9lY/edit?usp=sharing)), and then proceed with the SSH-only AD configuration.

*** 

## Troubleshooting 

The Network Connections folder was completely gone 

Solution:
* Add another Network Adapter with the 480-Internal  

***

# Continue AD setup

Using the IP assignment sheet, add the following to the IPv4 Properties for the Windows VM

<img width="541" height="502" alt="image" src="https://github.com/user-attachments/assets/36264429-4aec-4107-90c8-d0c5199c9896" />

Using your new baseline (make sure you have that Base snapshot), start it up, set the admin password and IP, and then access it only via SSH from your Xubuntu. You’ll need to make the following configurations:

<img width="777" height="260" alt="image" src="https://github.com/user-attachments/assets/d9855655-8bab-4b7c-8a1c-e9a8eaef2205" />

Via cmd line, type powershell to enter within it. (Or it may automatically move to powershell) 

<img width="747" height="222" alt="image" src="https://github.com/user-attachments/assets/975a0821-7efa-4770-91c2-9af80ac4548e" />

Change the segment to 480-WAN set an ip of 10.0.17.4/24 and a hostname of dc1, you will want DNS and Gateway pointing to vyos:10.0.17.2 initially
* Press 8 to enter Network Settings, then enter the index number of the correct Network Adapter. Add the following requirements: 
* * IP Addr, DNS, and Gateway addresses. 
* Press 4 to return to the main menu.

<img width="635" height="565" alt="image" src="https://github.com/user-attachments/assets/ed1575ca-a4d9-4700-922e-88bc5b84aab7" />


Do remember to rename the computer before installing the forest if you didn't set it already.
* Renamed the computer to 480-DC1-Lily, then exit back to the command line 

<img width="645" height="236" alt="image" src="https://github.com/user-attachments/assets/d8c15c6f-a0cf-4df2-a23a-40f6c37235e0" />

Install adds (yourname.local) Using the command:   
* `Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools`
* This installs the AD Domain Services within Windows and includes management tools 

<img width="667" height="140" alt="image" src="https://github.com/user-attachments/assets/c21568ac-446d-4ffa-b595-151d4916bbd2" />


Using the command:
* `Install-ADDSForest -DomainName "lily.local"`
* Adds a new forest with the domain name “lily.local”

<img width="653" height="118" alt="image" src="https://github.com/user-attachments/assets/9b4520e6-97c8-4f57-b777-db6ec5eef496" />

*** 

## Installing and configuring DNS

Install dns 
* `Install-WindowsFeature -Name DNS -IncludeManagementTools`

<img width="568" height="202" alt="image" src="https://github.com/user-attachments/assets/a04dcd9f-efce-47b0-8fc4-30e01b101c3b" />

Information about dns, A, and PTR can be found - [here](https://learn.microsoft.com/en-us/windows-server/networking/dns/manage-resource-records?tabs=powershell) and [here](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecorda?view=windowsserver2025-ps)

Create a reverse-lookup zone:
* Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Forest"

<img width="778" height="47" alt="image" src="https://github.com/user-attachments/assets/eb599866-3a3a-4ef9-8647-c55e7150b4a0" />

Create A and PTR entries for: 
* vcenter.yourname.local at 10.0.17.3
* 480-fw as 10.0.17.2
* xubuntu-wan at 10.0.17.100
* dc1 (just PTR needs to be added) at 10.0.17.4

Command to add A and PTR at the same time 
* `Add-DnsServerResourceRecordA -Name "ComputerName" -ZoneName "lily.local" -IPv4Address "IPAddr” -CreatePtr` 

Command to only add PTR 
* `Add-DnsServerResourceRecordPtr -Name "#" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc1.lily.local"`


For the following requirements: 

_vcenter.lily.local at:  10.0.17.3_
* Already had an A entry, so had to add a PTR

<img width="780" height="38" alt="image" src="https://github.com/user-attachments/assets/b358f0a8-78d6-412f-b539-ded0f908afe7" />

_480-FW-lily as 10.0.17.2_
* Created both A and PTR entries

<img width="778" height="35" alt="image" src="https://github.com/user-attachments/assets/ad873fe8-78e3-4979-a3bf-a6e5df722ec0" />

_xubuntu-wan at 10.0.17.100_
* Created both A and PTR entries

<img width="780" height="37" alt="image" src="https://github.com/user-attachments/assets/885a3c94-4744-4029-acff-85ac51de215e" />

_dc1 (just PTR needs to be added) at 10.0.17.4_
* Already had an A entry, so had to add a PTR

<img width="780" height="37" alt="image" src="https://github.com/user-attachments/assets/78c764c4-fc43-40f9-ac2e-14c0ea6d56d7" />

Result:

<img width="781" height="258" alt="image" src="https://github.com/user-attachments/assets/cf667142-2a60-4ec2-9392-34bc539a535f" />
 
<img width="702" height="255" alt="image" src="https://github.com/user-attachments/assets/1a1a9c43-b944-46c9-aabd-a8a8349f68ad" />

*** 

## Back to sconfig 

Enable remote desktop via PowerShell
* Selected 7 to enter the Remote Desktop settings
* Selected 1, to allow only clients running Remote Desktop with a network-level authentication. Then exit out of the setting once the config is done loading.

<img width="701" height="353" alt="image" src="https://github.com/user-attachments/assets/cdc418b1-b116-4299-b6cb-3bd05a4010b7" />

*** 

## Installing and configuring DHCP

This is a good [reference](https://medium.com/@droidmlwr/install-ad-ds-dns-and-dhcp-using-powershell-on-windows-server-2016-ac331e5988a7) however, that is protected by a paywall, so this will be used instead. 
* https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-deploy-wps

Install dhcp services with the following command: 
* `Install-WindowsFeature DHCP -IncludeManagementTools` 

<img width="643" height="130" alt="image" src="https://github.com/user-attachments/assets/de34b786-a4bd-464c-8df4-048df6e21b6a" />

Create DHCP security groups 
* Run a Network Shell (netsh) command in Windows PowerShell, and then restart the DHCP service so that the new groups become active. When this is run, the **DHCP Administrators and DHCP Users security groups are created in Local Users and Groups on the DHCP server.**

Command to create security groups
* `netsh dhcp add securitygroups`

<img width="576" height="77" alt="image" src="https://github.com/user-attachments/assets/ed29adb0-3eed-4cfe-afb5-35772c1a020e" />

Command to restart the DHCP service on the local computer
* `Restart-Service dhcpserver`

<img width="591" height="77" alt="image" src="https://github.com/user-attachments/assets/cba0de71-b433-4660-9752-d549ad3df81c" />

Authorize the DHCP server in Active Directory
* To install DHCP in a domain environment, follow the steps to authorize the DHCP server to operate in the domain. 
* Unauthorized DHCP servers that are installed in Active Directory domains cannot function properly and do not lease IP addresses to DHCP clients. The automatic disabling of unauthorized DHCP servers is a security feature that prevents unauthorized DHCP servers from assigning incorrect IP addresses to clients

Command to add the DHCP server to the list of authorized DHCP servers in Active Directory
* `Add-DhcpServerInDC -DnsName lily.local -IPAddress 10.0.0.4`

<img width="778" height="70" alt="image" src="https://github.com/user-attachments/assets/0894a1f1-582a-42cc-9f39-90cca3b79c13" />

To verify that the DHCP server is authorized in Active Directory
* `Get-DhcpServerInDC`

<img width="437" height="130" alt="image" src="https://github.com/user-attachments/assets/c61e6945-9544-4c19-b034-96b46b38d13a" />

*** 

## Troubleshooting

I kept getting a permission denied whenever I tried to add DHCP to the Active Directory, since it kept needing someone with domain admin permissions.  

Solution: 
* Added deployer user to the domain admin group. 
* `Add-ADGroupMember -Identity “Domain Admins” -Members deployer`

* I then exited the SSH and entered via 
* `LILY/deployer@10.0.17.4` 

*** 

## Continue with DNS

Configure the Corpnet Scope
* Use the following commands to configure and activate the Corpnet scope, create an exclusion range for the scope, and configure the DHCP options default gateway, DNS server IP address, and DNS domain name.

Adds the following scope of usable IP addresses: 
* `Add-DhcpServerv4Scope -name "Corpnet" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active`

Excludes a range of IP addresses to be used: 
* `Add-DhcpServerv4ExclusionRange -ScopeID 10.0.17.0 -StartRange 10.0.17.1 -EndRange 10.0.17.100`

Sets the default gateway (router): 
* `Set-DhcpServerv4OptionValue -OptionID 3 -Value 10.0.17.2 -ScopeID 10.0.17.0 -ComputerName lily.local`

Sets the dns server and the domain: 
* `Set-DhcpServerv4OptionValue -DnsDomain lily.local -DnsServer 10.0.17.4`

Result:

<img width="780" height="147" alt="image" src="https://github.com/user-attachments/assets/b6583376-32cb-499b-9b50-1b95e635f777" />

***

## Creating a Domain User

Make sure to create a named domain admin (yourname-adm.yourlastname.local)
Domain admin was already created for Deployer (to finish this lab without any permission troubles), but now it is time to create a new account with domain admin access.

First, create the password variable 
* `$Password = Read-Host -AsSecureString`

<img width="762" height="50" alt="image" src="https://github.com/user-attachments/assets/d0fc98b5-5e51-4873-9aab-11b92e314f41" />

Then, create another variable below to enter the following information

```
$params = @{
    Name        = 'User'
    Password    = $Password
    FullName    = 'Full Name'
    Description = 'Description of this account.'
}
```

<img width="545" height="121" alt="image" src="https://github.com/user-attachments/assets/ddb680a6-6d5b-46e7-87c0-2cef73a719dd" />


To officially add the user
* `New-LocalUser @params`

<img width="507" height="138" alt="image" src="https://github.com/user-attachments/assets/36264268-5896-4592-806e-55608a3da403" />

Add the new user to the domain admin group. 
* `Add-ADGroupMember -Identity “Domain Admins” -Members lily-adm`

<img width="777" height="28" alt="image" src="https://github.com/user-attachments/assets/6b229fa7-8d8b-4440-bf74-b7c3b6858ea9" />


















