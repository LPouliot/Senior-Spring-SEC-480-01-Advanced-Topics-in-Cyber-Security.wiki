# Milestone 6 - Part 2 - Vyos Provisioning with Ansible

This is a continuation of our exploration into Ansible. We’ll be exploring how to drop a vyos configuration with Ansible on a newly deployed VM. In the last lab we cloned your Vyos firewall into a new box for your  blue network. This box should still be untouched! We’re going to explore how to get it configured for your blue network purely with Ansible.

***

## 6.4 Vyos Configurations

Replicate the deployment of the vyos base configuration from the [demo](https://drive.google.com/file/d/14vVMIAGvewJROaTGh6xgG-c7wBc7-h8F/view?usp=sharing).  

Your demo should show:
* The results of getIP before you run the the vyos ansible playbook
* The successful run of the vyos ansible playbook
* The results of getIP after you run the ansible playbook.


### `Make sure to take snapshot of FW-Blue1 called “before-ansible” because chances are you may need to revert!`







jinja template

https://jinja.palletsprojects.com/en/stable/
