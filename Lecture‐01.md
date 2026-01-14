# This course

Cross Listed across the SYS, NET and SEC specializations.

This course is focused on Automation & Virtualization technologies and can roughly be broken into 4  3-4 week long modules that build
* Bare Metal Provisioning
* Automation with PowerShell Core and PowerCLI
* “Heavy” Ansible

# What is DevOps?

* The combination of software development (Dev) and IT Operations (Ops)
* Used primarily to make the systems development life cycle (SDLC) far more efficient in terms of time and resources
* In this class we will use it to make the deployment of systems and their configurations efficient through the use of automation technologies as opposed to the continuous delivery of applications
* Our use case is the automated creation and configuration of complex architectures suitable for a cybersecurity range or lab environment such as cyber.local. (DevSecOps) or its associated ethical hacking range

# Cyber Ranges

* You will be building an environment similar to cyber.local, though it will be a bit smaller
* Extensive use of virtual networking
* Linked Clones
* Deployment and customization via code (that would be Dev and Ops)
* Mimic the deploy of both virtual and physical workstations with ipxe.


# Bare Metal Provisioning

Each student will get their own Server (SuperMicro SuperServer) to configure as a hypervisor.

Install a hypervisor
* Do this via IPMI and external USB stick

Build and snapshot infrastructure Virtual machines
* Router
* Domain controller, DNS Server, Dhcp server
* management box (linux or windows)
* Virtual Network for your internal systems (480-WAN, BLUE1-LAN)
* Management Systems (linux gui)
* PowerCLI deployment of a linux server (VM Automation)

## Real Hardware

Depending on the class size and teaming arrangements, students will have access to their own SuperMicro SuperServer that they can access via VPN, CYBER.LOCAL Workstation, or student configured Remote Access solutions such as Chrome Remote Desktop.

## Advanced Ansible

If you've taken SYS-265 or SEC-350 consider your final architecture that consists of multiple operating systems, configurations and services.

You will use ansible to deploy a moderately complex architecture using automation techniques that discourage the use of one-off commands or mouse clicks.

You will leverage ansible techniques learned in SysAdmin 1 and 2 and extend those across your own enterprise.

## Powershell Core and PowerCLI

Did you know that PowerShell can be run on linux?

PowerShell in conjunction with the vmware PowerCLI libraries are very powerful tools in managing and configuring your virtualization environment and Virtual Machines

## Grading

The course is divided into some ~12 milestones/assignments

Grading is divided into 2 components
* Technical Use Cases are met
* Documentation is complete

Documentation has a huge impact on your grade.  So if you aren't comfortable with technical journaling, you should plan to work on this in the early stages of the semester.

## Attendance

My expectation is that you are in class and that if you aren't, you've communicated with me and discussed your valid reasons for not being there.  Remote attendance of my courses is not currently an option
* On time - minus a window for shuttle mishaps
* > 2 Weeks = 'F'
* Engagement and early departure from class
* Illness

## Assignment Lateness

Late work is penalized at 20%.
* Once midterm weeks starts, I will not accept late work for assignments due in the first half of the semester.
* Once finals weeks starts, I will not accept any late work.


## Journaling

* Comprehensive
* Inventories, notes, detailing in your own words
* Topical
* Reflections
* Captured in Demo Video 
* * link or access required for instructor!

