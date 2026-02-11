# PowerCLI and MOB	

## Why?

Efficient! 

Avoids mistakes and inconsistencies

Untenable to do anything by hand with a massive virtual environment 

Course VMs are provisioned by automation

Automation is a required skill, along with documentation 

## Automating VSphere

Must be connected and undergo authentication and authorization, query the environment, and automate changes to the environment 

Many methods:
* Powercli is popular
* the REST API
* Other bindings for C#, Go, Ruby 


## PowerCLI

Open-Source PowerShell modules for interfacing with the VSphere API

A powerful command-line tool that lets you automate basically 

## Getting Setup

* Install-Module VMware.PowerCLI -Scope CurrentUser

* Get-Module VMware.PowerCLI -ListAvailable

* Set-PowerCLIConfiguration -InvalidCertificateAction Ignore

* Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false

Install IDE like VS code


## Little bit on vSphere Object Model

Manage Objects
* Host system, Virtual Machine, Folder, Network

Managed Object Reference
* Used in OM (Object model) to point to other associated managed networks

Data objects
* Information about the MA (managed object) - aka properties of the MO 


## vSphere Object Model 

<img width="788" height="476" alt="image" src="https://github.com/user-attachments/assets/5c7b853a-72d6-4633-9ddb-ab8e63ede9e7" />


## Viewing with the vSphere Managed Object Browser

Check it out at:
* https://<vcenter-server-IP-or-FQDN>/mob 

Provides a view into the internal structure of a VMware vSphere environment to see the managed objects, their properties, methods, and relationships.

<img width="489" height="351" alt="image" src="https://github.com/user-attachments/assets/0987d889-572f-4bf9-9e6f-6d7776b160cd" />

<img width="586" height="407" alt="image" src="https://github.com/user-attachments/assets/6a2e5202-625f-479e-bacc-9cc734d59118" />


## AboutInfo Data Object in MOB Browser

<img width="801" height="314" alt="image" src="https://github.com/user-attachments/assets/d969e7e3-77bd-4fbf-8b70-38591a43eca6" />


<img width="427" height="355" alt="image" src="https://github.com/user-attachments/assets/ff023b87-a5ec-40db-ac1e-de37abb9fce4" />


# References:

https://developer.broadcom.com/powercli/

https://powercli-core.readthedocs.io/

[Managed Object Browser Guide](https://samperrin.com/posts/how-to-use-the-vcenter-managed-object-browser/)	
