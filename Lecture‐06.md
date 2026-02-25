# Ansible Notes

## What is Ansible?

Simple IT automation
* Push model via OpenSSH, agentless

Provisioning
* PXE booting and kickstarting bare-metal servers or VMs, or creating virtual or cloud instances from templates

Configuration management
* Idempotent server state definitions

Application deployment
* One-command standard deployments to update applications across many machines

Continuous delivery
* Require the sequential success of multiple processes

Security automation
* Automate and standardize threat-scanning and firewall updates

Orchestration
* Define how multiple configurations interact and ensure the disparate pieces can be managed as a whole


https://docs.ansible.com/ansible/latest/index.html


Ansible is an IT automation tool. It can configure systems, deploy software, and orchestrate more advanced IT tasks such as continuous deployments or zero downtime rolling updates.

Ansible’s main goals are simplicity and ease-of-use. It also has a strong focus on security and reliability, featuring a minimum of moving parts, usage of OpenSSH for transport (with other transports and pull modes as alternatives), and a language that is designed around auditability by humans–even those not familiar with the program.

## How does Ansible work?

Agentless
* Tasks are executed from your machine

Automated
* Reliable and less error prone

Playbooks
* Configuration/Installation/Deployment in a single YAML file, doubles as notes

Inventories
* Tasks can be executed on groups of machines

Module
* Atomic task e.g. Copy file

Task
* Uses a module with arguments

Play
* A series of tasks with designated hosts and user

Playbook
* A series of plays

https://www.ansible.com/overview/how-ansible-works

## How does Ansible work? – Agentless

<img width="618" height="349" alt="image" src="https://github.com/user-attachments/assets/53fe8b53-6853-4407-b7f8-d5b5b9cc2cd0" />

https://www.ansible.com/overview/how-ansible-works

## Ansible Architecture

<img width="433" height="378" alt="image" src="https://github.com/user-attachments/assets/deb0a645-7145-4eff-92ba-e7d1e6103fef" />

<img width="525" height="319" alt="image" src="https://github.com/user-attachments/assets/ce99141f-b606-4e4a-ac0d-8b9993077cc9" />

## Why Ansible 

No Agent
* As long as the box can be ssh'ed into and it has Python, it can be configured with Ansible 

Idempotent 
* Ansible's whole architecture is structured around the concept of idempotency. The core idea here is that you only do things if they are needed and that things are repeatable without side effects 

Declarative Not Procedural 
*  Other configuration tools tend to be procedural, do this, then do that, and so on. Ansible works by you writing a description of the state of the machine that you want, and then it takes the steps to fulfill that description.

Tiny Learning Curve
* Ansible is quite easy to learn. It doesn't require any extra knowledge. 

## Idempotency? 

Means you can run playbook multiple times and it won’t break the things that already worked

If you have a mistake in one task in a playbook, you can update, re-run and it won’t affect all the things that worked previously


## How does Ansible work? – Modules

Used in playbooks or from command line with “-m”

Ones with links will be helpful for Rocky and/or Ubuntu provisioning labs

Module examples
* [template](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/template_module.html#examples) – copy files from control node to target
* [file](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/file_module.html#examples) – set permissions and ownership
* [lineinfile](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/lineinfile_module.html#examples) – manage single lines on existing files
* [blockinfile](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/blockinfile_module.html#examples) – manage multi-line text on existing files
* [hostname](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/hostname_module.html#examples) – Set system hostname
* [Nmcli](https://docs.ansible.com/ansible/latest/collections/community/general/nmcli_module.html#examples) – community module for nmcli (Rocky network config)
* user – manage users and passwords
* Package/yum/apt - install, update, remove tools using target package manager
* service – manage target system services using target init system
* firewalld – manage firewall configuration
* command – allows for arbitrary commands, best practice is to avoid this

## How does Ansible work? – Tasks

Tasks are modules with arguments.

Ansible allows users to create predefined series of tasks in YAML files.

https://docs.ansible.com/ansible/latest/user_guide/index.html#writing-tasks-plays-and-playbooks

<img width="271" height="262" alt="image" src="https://github.com/user-attachments/assets/97c78e64-d519-48e3-95e6-a0b51d171349" />


## How does Ansible work? – Plays

Plays are a series of tasks with a designated hosts and user.

Ansible allows users to create predefined plays in YAML files.

https://docs.ansible.com/ansible/latest/user_guide/index.html#writing-tasks-plays-and-playbooks

<img width="231" height="310" alt="image" src="https://github.com/user-attachments/assets/80f70c1e-0a92-48e2-90e0-695da9f4aa92" />

## How does Ansible work? – Variables

Variables can help prevent typos and make updates simple.

It’s clear that if we can substitute the variables this play is a generic solution for installing and starting a service.

https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html

<img width="276" height="345" alt="image" src="https://github.com/user-attachments/assets/6295bb6e-c905-4e46-8055-4a056f6b0c5f" />


## How does Ansible work? – Playbook


Playbooks define how, in which order, on which machines, and what modules should be executed.

Now we are orchestrating module execution!


What is this magic!?
* ”webservers” and “databases” are are inventories of remote hosts.


https://docs.ansible.com/ansible/latest/user_guide/playbooks_intro.html

<img width="389" height="634" alt="image" src="https://github.com/user-attachments/assets/ff650ce7-3f3f-49b9-b8bf-aaecf0797fa2" />

## How does Ansible work? – Inventory

Specifies hosts to run playbook on

We are using yaml format

[Can be nested using “children”](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html#intro-inventory)

Can add variables to inventory

<img width="540" height="517" alt="image" src="https://github.com/user-attachments/assets/a40552a2-7eae-44d0-8952-e3415514b891" />













