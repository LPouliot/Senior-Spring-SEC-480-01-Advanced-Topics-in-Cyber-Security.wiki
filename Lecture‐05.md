# Title?	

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

Install-Module VMware.PowerCLI -Scope CurrentUser

....

## Little bit on vSphere Object Model

Manage Objects
* Host system, Virtual Machine, Folder, Network

Managed Object Reference
* Used in OM (Object model) to point to other associated managed networks

Data objects
* Information about the MA (managed object) - aka properties of the MO 


## vSphere Object Model 

(picture)

## Viewing with the vSphere Managed Object Browser

Check it out at:
* https://<vcenter-server-IP-or-FQDN>/mob 








# References:

https://developer.broadcom.com/powercli/

https://powercli-core.readthedocs.io/

Managed Object Browser Guide	
