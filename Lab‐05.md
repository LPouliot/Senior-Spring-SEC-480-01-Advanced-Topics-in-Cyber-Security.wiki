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

*** 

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

Then enter the created repo 

<img width="937" height="131" alt="image" src="https://github.com/user-attachments/assets/5679344c-dc96-4053-aef9-ba5858154682" />

***

## Building a module skeleton

Create a new directory called Modules, then a directory within it called 480-Utils, and enter that as well.
* `mkdir Modules`
* cd into Modules
* `mkdir 480-Utils`
* Enter the new directory 

***

## Creating a module manifest

This is a text-based configuration file that serves as an identity card for a module, detailing its metadata, versioning, author, and required dependencies. 

Enter PowerShell to use this command 
* powershell
* New-ModuleManifest -Path .\480-Utils.psd1 -Author 'LPouliot' -CompanyName 'SEC-480' -RootModule '480-Utils.psd1' -Description 'VSphere automation module for sec-480'

<img width="938" height="135" alt="image" src="https://github.com/user-attachments/assets/ed2047d4-10de-4a18-b937-4c3e70418fc5" />

Create an empty file called 480-Utils.psm1
* `touch 480-Utils.psm1`

Exit the two directories 

Enter Visual Studio Code
* `code .`

***

## Visual Code time 

Ensure to install PowerShell 

Modules will hold all of the code 

480-Utils.psd1 already holds some code 

<img width="788" height="291" alt="image" src="https://github.com/user-attachments/assets/375ed46f-99ee-40ad-a687-cb605eaf9b00" />

Will be working with 480-Utils.psm1 and adding some functions to it

<img width="827" height="255" alt="image" src="https://github.com/user-attachments/assets/d7f5b987-603a-4a03-af54-83bdd0bf9943" />

## Within 480-Utils.psm1

Simple function for now 

<img width="518" height="151" alt="image" src="https://github.com/user-attachments/assets/7932837a-5d38-4adc-81f3-42cab81844d3" />

We need this module to be automatically loaded when Visual Studio Code is started

We want a specific path for Visual Studio Code to read 

<img width="856" height="156" alt="image" src="https://github.com/user-attachments/assets/2d7cc816-0721-429f-b7c0-942c8acb4818" />

Time to adjust profile file to tell Visual Studio Code PowerShell where the modules are located.
* `code $profile`

<img width="866" height="337" alt="image" src="https://github.com/user-attachments/assets/0b77c88f-5e18-4df2-9896-a87517818909" />

## Within Microsoft.VSCode_profile.ps1

Enter code that will say that the current PS Module path is the same as the current PS Module path, plus the new GitHub module path that was recently made. 
* `$env:PSModulePath = $env:PSModulePath + ":/home/admin/(name of git repo)/Modules"`

Save and close Visual Studio Code, then open up the program again

Now should be good to go! 

<img width="738" height="127" alt="image" src="https://github.com/user-attachments/assets/ada78311-2c1b-4234-8e90-b1326c83cc15" />

***

## Module Loading

Now it's time to load 480-Utils the module up 
* `Import-Module '480-Utils' -Force`

Will be using `-Force` a lot, as it reloads the code and submits it again. A lot of code changes will take place, so this will be helpful. 

***

## Troubleshooting 

I have received this error while trying to import 480-Utils

<img width="761" height="570" alt="image" src="https://github.com/user-attachments/assets/5a676b90-18c8-4925-a619-4719d3c9cc60" />

Attempted closing PowerShell and restarting it, then trying the command again
* However, this did not work 

Within 480-Utils.psd1, changed the Script module or binary module file associated with his manifest to `480-Utils.psm1`

<img width="717" height="61" alt="image" src="https://github.com/user-attachments/assets/053b5357-76b5-4ac2-86e5-312b6757c46a" />

This worked! 
* Although in the future, this may need to be changed. 

<img width="753" height="77" alt="image" src="https://github.com/user-attachments/assets/133e31f3-5671-4abb-bcd3-e1eef295af20" />


However, now the specific function is not working

<img width="742" height="132" alt="image" src="https://github.com/user-attachments/assets/543a7a75-61aa-456f-aecf-679f571c9f57" />

Checked the 480-Utils.psd1 file and functions to export is set as '*', which means everything

<img width="642" height="65" alt="image" src="https://github.com/user-attachments/assets/058cbaad-3de2-4420-8721-bcac7e82eb86" />

Going to comment it out and save to see if that will help. 
* Unfortunately, this did not work

Attempted to cd directly into the right directory and also Import-Module with the direct path, this did not work. 

<img width="756" height="177" alt="image" src="https://github.com/user-attachments/assets/19310070-e2e1-44ea-86b6-d788c3329f91" />

Strangely enough, I entered psd1 and changed the RootModule to psd1, saved, then changed it back to psm1 again, saved, then went back to psm1 and tried again.
* Perhaps the file didn't completely save on the last attempt.

<img width="826" height="107" alt="image" src="https://github.com/user-attachments/assets/daceb0c1-059a-4e00-a9d2-c627a74b1c0a" />

*** 

## Updating 480-Utils.psm1

Creating a new function called 480Connect, which receives a parameter called $server.  * There is a variable within the function, representing the connection to VCenter, that will check to see if we are already connected to VCenter. 
* If Else statement to see if there is already an established connection
* * If a connection, state there is already one
* * If not, connect to the VCenter server 

```
Function 480Connect([string] $server)
{
   $con = $global:DefaultVIServer
   # Checking for connection
   if ($conn){
      $msg = "Already connected to: {0}" -f $conn
      Write-Host -ForegroundColor Green $msg 
   }else{
      $conn = Connect-VIServer -Server $server
      # if this fails, Connect-VIServer will handle it
   }
}
```

Import the module again and type out the function 
* `480Connect -server "vcenter.lily.local" 

<img width="742" height="322" alt="image" src="https://github.com/user-attachments/assets/e7a033ea-d6ce-4095-afcd-7c5251ea35e7" />

And if it is run again

<img width="751" height="91" alt="image" src="https://github.com/user-attachments/assets/5a2dce75-885c-4a9e-94fe-55ab4c659a13" />

## Adding a JSON file and Get-480Config Function within psm1

This is important, as we may want to have a place to hold important information (such as "vcenter.lily.local" within the 480Connect command above). 

Create two files
* 480-Driver.ps1
* 480.json 

The following input of 480-Driver.ps1:

<img width="848" height="188" alt="image" src="https://github.com/user-attachments/assets/b109f66f-8a91-40b4-aef4-700c36f172a7" />

<img width="785" height="197" alt="image" src="https://github.com/user-attachments/assets/f571354e-a7b9-4843-9422-e26fa4fe5306" />

Time to focus on the JSON file, which will hold and pick parameters.

The following input of 480-Driver.json:

<img width="562" height="145" alt="image" src="https://github.com/user-attachments/assets/98ccf0f9-60ee-41c1-8373-066bda4f17c2" />

Then add the following to the psm1 file:

<img width="853" height="400" alt="image" src="https://github.com/user-attachments/assets/5e20b857-17ff-45a0-9090-f0634004c118" />

Testing the new command, once everything is configured 

<img width="772" height="352" alt="image" src="https://github.com/user-attachments/assets/65b12a91-afda-4f5c-8745-ac835e4b48d4" />

## Select VM Function 

The following will be added to create a function that will grab all VMs within VCenter. 

There will be changes within the .psm1, .json, and .ps1 files. 
* For the full image, take a look at the code section

.psm1

<img width="767" height="647" alt="image" src="https://github.com/user-attachments/assets/3101686b-3797-4d6f-be9d-02db4870f886" />


.json

<img width="543" height="160" alt="image" src="https://github.com/user-attachments/assets/b3db23d4-befd-4906-8416-754ac37b577a" />

.ps1

<img width="828" height="232" alt="image" src="https://github.com/user-attachments/assets/ec16c325-b903-4300-84c6-da4c91e55b33" />


The outcome of the changes is shown below:

<img width="873" height="467" alt="image" src="https://github.com/user-attachments/assets/194772a0-3f84-49e4-a253-a140c7786727" />

***

## Adding the Linked and Full Clone Options

Add functions to your 480Utils.psm1 module that allow you to do the following:
* Create a linked or full clone
* * Note, a full clone should be made from the "Base Snapshot" (which implies you create a temporary linked clone).  This is ideal for "live systems" that have a base snapshot in them like Server 2019 or vyos.
* * A linked clone from the "Base" snapshot

The script will be able to gather other parameters either interactively (Read-Host) or via your configuration file.
* The esxi server on which this clone is to run
* The datastore where the clone should be stored
* It makes sense to ask the user the name of the new clone

The code can be found within the code section of this repo. It will be an extension of the already existing files. 
