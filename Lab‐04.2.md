# Milestone 4 - PowerCLI and Linked Clones

In this milestone we will install powershell and powercli on xubuntu-wan and hand extract the base VMs from dc1, xubuntu and vyos

***

## Resources

[Milestone 4.2 Powershell, PowerCLI and Our First Clone](https://drive.google.com/file/d/1liFbFGyNPJQTLrEnuhfQrf_aDJTpmwCa/view?usp=sharing)
* Follow Xubuntu dependencies for Powercli and Ansible on xubuntu-wan
> https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies
* Powercli to clone DC1 to make a server2019 base VM
* https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots
> Repeat steps used for DC1 to make vyos and ubuntu base vms

[Milestone 4.3 Ubuntu Server Base VM and Linked Clone](https://drive.google.com/file/d/1QI9hFYprjYJ2Zrel1_W3v6BT-6fhaXV8/view?usp=sharing)
* Create based on instructions at:  https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server
* Now use powercli to make an Ubuntu, vyos, and DC linked clones

[Milestone Overview and Proof](https://drive.google.com/file/d/11faQmK4z9Ys1sIVCFFboCJyU0FvIb245/view?usp=sharing)

*** 

## Download Xubuntu Dependencies or Powercli and Ansible on the Xubuntu-wan

Installing Ansible and the Ansible dependencies

```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```

<img width="780" height="217" alt="image" src="https://github.com/user-attachments/assets/e348edd7-1075-43ce-a5f0-652aa42bdac9" />


Edit the ansible.cfg and change host_key_checking to FALSE

```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

<img width="675" height="106" alt="image" src="https://github.com/user-attachments/assets/719cd784-2f65-4023-b6fe-3000d09f7a99" />

## Install PowerShell and the PowerCLI Libraries.

Powershell Snap

```
sudo snap install powershell --classic
pwsh
Write-Host $PSVersionTable
```

<img width="780" height="140" alt="image" src="https://github.com/user-attachments/assets/54929ca4-cf43-47e4-b1b1-129408e486ec" />

Powershell Libraries 

```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

## Install other Useful Software

Onboard is useful to execute function commands in the vcenter console like F2

```
sudo apt install remmina onboard
sudo snap install code --classic
```

## Testing Connectivity with an ESXi Host

Enter Powershell (If not already in it) 
* `pwsh` 

Connect to .local by creating a variable 
* `Connect-VIServer -Server vcenter.lily.local`

<img width="580" height="272" alt="image" src="https://github.com/user-attachments/assets/72b4f469-3d70-4f7c-bdb4-e67ed18f5dda" />

Show all current VMs (Just to see what is currently there)
* `Get-VM`

<img width="631" height="228" alt="image" src="https://github.com/user-attachments/assets/67684c57-2766-4d04-989a-19bd010e3b15" />

## Create folders within vSphere

Create 3 new VM and Template folders 

<img width="780" height="277" alt="image" src="https://github.com/user-attachments/assets/e0296761-b50c-4685-a5e8-bcce3dde3a34" />

Add the following Folders 
* BASE VMs
* LINKED VMs
* PROD

PROD will hold the already existing VMs

<img width="283" height="345" alt="image" src="https://github.com/user-attachments/assets/117f4ef2-ab5b-4a23-8720-3789eff00fb2" />

## How to manually make a Full Clone

```
#Make Variables to source the VM

$vm = Get-VM -Name (VM here)
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$vmhost = Get-VMHost -Name "192.168.3.224" 
$ids = Get-DataStore -Name "datastore1" #Get-DataStore to check
$linkedClone = "{0}.linked" -f $vm.name 

#Create the tempory base image of the linked clone

$linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ids

#Create the Full VM from that temporary linked clone

$newvm = New-VM -Name "(Name of Base Clone)" -VM $linkedvm -VMHost $vmhost -Datastore $ids

#A new Snap Shot

$newvm | new-Snapshot -Name "Base"

#Cleanup the temporary linked clone

$linkedvm | Remove-VM
```

## How to manually make a Linked Clone

```
#Gather Variables to source the VM

$vm = Get-VM -Name (VM here)
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$vmhost = Get-VMHost -Name "192.168.3.224" #Get-VMHost to find it
$ids = Get-DataStore -Name "datastore1" #Get-DataStore to check

#Name the Linked Clone

$linkedclone = "(Name of Linked Clone)" 

#Creating and snapshotting the linked clone 

$linkedvm = New-VM -LinkedClone -Name $linkedclone -VM $vm -ReferenceSnapshot 
$linkedvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-Interenal
$snapshot -VMHost $vmhost -Datastore $ids 
```

## Create a ps1 script using the command for Full and Linked clones

The full script is in the code section.
* I had help with Natalie Eckles gitbook to make the script! 
* Link [Here](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/VMCloner.ps1)

wget the raw image of the script and run it.
* (Updates were not working with wget, so I just created a VMCloner.ps1 file and copy/pasted)
* `./VMCloner.ps1`


Create **Base and Linked** clones of the following VMs:
* Ubuntu (480-MGMT-lily)
* Vyos (480-FW-lily)
* DC (480-DC01-lily)

***

## Troubleshooting

Keep receiving an error message when trying to create Linked Clones

<img width="606" height="260" alt="image" src="https://github.com/user-attachments/assets/f4a95487-b93c-463a-875e-0a4f29e366f5" />

I have appeared to have added the correct spelling, but my Network Adapter is spelled wrong. So that means the correct spelling is unfortunately wrong. Whoops

Went into ESXi and edited the port group to have the correct name! 

<img width="596" height="267" alt="image" src="https://github.com/user-attachments/assets/314cfe02-b4ed-42ec-bb5f-913f0ed98dc3" />

Then had to manually add my vms back to the correct Network Adapter 

Checked to ensure it changed correctly

<img width="617" height="141" alt="image" src="https://github.com/user-attachments/assets/93d022fb-c751-4c06-a766-64a77f5d1a24" />

It works!

<img width="710" height="195" alt="image" src="https://github.com/user-attachments/assets/143e9a62-16f9-4bd2-b137-c1338e251a34" />

***

## The Result:

<img width="246" height="447" alt="image" src="https://github.com/user-attachments/assets/20e2ea3e-df0e-4620-a21b-3ede6dcdf456" />

***

## Deliverables (1 point)

A professional video demonstration that shows the following deliverables.  Make sure to include voice. 

## Technical Deliverables

From 4.2
* Deliverable 2.  Show the extracted base VMs from vyos, dc1, and ubuntu.  Show the code you used to perform that extraction with a sample run.

4.3
* Show the running linked clones. It should pick up a DHCP ip address on 480-WAN

## Milestone Proof
* Refer to the following [video](https://drive.google.com/file/d/11faQmK4z9Ys1sIVCFFboCJyU0FvIb245/view?usp=sharing).

## Technical Documentation (1 point)
* Include in your video a walkthrough of all the documentation created in support of this milestone to include a walkthrough of your chronological reflections.


















