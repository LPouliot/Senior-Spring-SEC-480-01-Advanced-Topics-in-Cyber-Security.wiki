# Milestone 6 - Part 2 - Vyos Provisioning with Ansible

This is a continuation of our exploration into Ansible. We’ll be exploring how to drop a vyos configuration with Ansible on a newly deployed VM. In the last lab we cloned your Vyos firewall into a new box for your  blue network. This box should still be untouched! We’re going to explore how to get it configured for your blue network purely with Ansible.

***

## 6.4 Vyos Demo Requirements

Replicate the deployment of the vyos base configuration from the [demo](https://drive.google.com/file/d/14vVMIAGvewJROaTGh6xgG-c7wBc7-h8F/view?usp=sharing).  

Your demo should show:
* The results of getIP before you run the the vyos ansible playbook
* The successful run of the vyos ansible playbook
* The results of getIP after you run the ansible playbook.

## Further Steps

### `Make sure to take snapshot of FW-Blue1 called “before-ansible” because chances are you may need to revert!`

<img width="1074" height="687" alt="image" src="https://github.com/user-attachments/assets/830357b3-06ab-48dd-8a89-3bfe9c4dc1ec" />


Ssh to fw-blue1 and do a “show configure” 
* make a raw text copy of that to use as the basis for `config.boot.j2`

Make sure to include the CIDR mask (/24) on the interfaces 
* Example below 

```
interfaces {
     ethernet eth0 {
         address {{ wan_ip }}/24
     }
     ethernet eth1 {
        address {{ lan_ip}}/24
     }
     loopback lo {
     }
 }
```

## Playbook Requirements 

> Prompts the user for a new Vyos password
>  * Sets that raw password to a sha512 hash implemented into your [jinja template](https://jinja.palletsprojects.com/en/stable/)
>
> Copy your desired Vyos config (make sure it’s been changed from your original config to match the blue network IPs!)
>
> Restarts the box with continuity of the previously run command using sleep
>
> From there, you should be able to SSH into your newly configured box!

In your demo, you should hopefully be able to show your playbook running successfully (showing ‘changes’ from ansible plays) and then immediately ssh into your newly configured box to show IP. 

**Ensure all playbooks, all inventories, templates, deployment files, configurations are synced up with Github and that your tech journal and associated reflections truly capture your progress and your technical steps for this milestone.  Do not put sensitive passwords, hashes or vault files in github.**

## Troubleshooting 

Ran into an error when trying to run the following command:

<img width="877" height="457" alt="image" src="https://github.com/user-attachments/assets/ae1af2f9-0210-4b1b-b8ae-fd648def0ae8" />

I believe that the error is from `inventories/fw-blue1-vars.txt`
* Since I am already running from the inventory directory 

<img width="857" height="47" alt="image" src="https://github.com/user-attachments/assets/27db3d90-a3d3-43e3-9a1b-af19f5a3f281" />

Attempting to try the command with the correction. 

Fixed!

<img width="867" height="502" alt="image" src="https://github.com/user-attachments/assets/7d119835-fc4b-43fb-b0f2-f9d9bbef69aa" />






