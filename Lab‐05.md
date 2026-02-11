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

















