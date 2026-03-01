# Milestone 5 - 480-utils.psm1

In a previous milestone, we installed powershell and powercli and accessed vsphere both interactively through commands such as Get-VM as well as through a .ps1 script of your own making.  In this module we will make a powershell module that we will build upon over the course of the semester.

Powershell/PowerCLI is the mechanism we use to deploy and configure the virtual machine and its hardware.  We can also do some interesting things through the VMWare Tools guest integration.

***

## Resources

[Milestone Overview](https://drive.google.com/file/d/15UpcIXDwoxTvH3bPoyHC4niVGy1AntfZ/view?usp=sharing)

[The 480.psm1 Module](https://drive.google.com/file/d/1kbNHpB3e33u4uKJHXUu23PisHxQAWj9y/view?usp=sharing)

[The proof video](https://drive.google.com/file/d/1mGaN5aoO-dqDPvbd_bdeI_BjzShpi-8u/view?usp=sharing)

--

https://developer.broadcom.com/powercli/

https://powercli-core.readthedocs.io/

[Managed Object Browser Guide](https://samperrin.com/posts/how-to-use-the-vcenter-managed-object-browser/)	


***

## Useful Powershell and PowerCLI functions:

These functions will be very useful to you in the development of cloner.
Read-Host
Write-Host
Connect-VIServer
Get-Folder
Get-VM
Get-Snapshot
Get-Datastore
New-VM
Remove-VM (careful here!)

***

## AI Use Policy 

A word on collaboration and academic integrity.  This code should be your own work.  You are welcome to generally discuss this project and Powershell troubleshooting with others.  Sharing and writing of code with others is strictly prohibited.  If you borrow heavily from online resources or another student gives you the golden hint, please put a comment with credits to the appropriate author and a link to the source. Put this in code as well as your wiki documentation and mention it in your video deliverable.

On AI usage: use AI if you choose, but implement & understand the code in the context of code you’ve started yourself. Comment on AI usage and explain code functionality in your own words. You must demonstrate in your demo that you understand code you’ve written through oral narration.

***

## VM Removal 

Since the Base and Linked VMs from the last lab are not exactly needed yet, (and there is a script to quickly get them back), they are being removed for now. 
* They have been removed from inventory 

<img width="337" height="162" alt="image" src="https://github.com/user-attachments/assets/b0fe6319-8324-4397-b9aa-efbc5abc433d" />

## Installations 

vscode and powershell should already be installed and good to go 


## Connecting Github

Ensuring everything is up to date 
* `sudo apt update`

Install Git
* `sudo apt install git`


Connect the Github for source control
* Username and email config within VSCode

`git config --global user.name "username"`

`git config --global user.email "your.email@example.com"`

Set up a new SSH Authentication by generating a new key 
* `ssh-keygen -t ed25519 -C "your_email@example.com"`

Add the new key to GitHub, ensure it is the public key!

Test and add SSH connection on vm side
* `ssh -T git@github.com`

Clone the repo
* `git clone git@github.com:username/repo-name.git`

## Building a module skeleton












