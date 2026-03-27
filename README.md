# Ansible examples for working with fapolicyd on RHEL 8,9, and 10 

# Getting Started 
fapolicyd.yml Includes steps for provisioning a RHEL 8,9, and 10 server using RHEL kvm virtualization.  It was tested on a RHEL 10.1 host.  

The steps for enabling fapolicyd using the [RHEL system role](https://console.redhat.com/ansible/automation-hub/collections/published/redhat/rhel_system_roles/documentation/README_fapolicyd?version=) start on line 86 of fapolicyd.yml 

# Using ansible on an fapolicyd enabled RHEL system
The fapolicyd-ansible.yml playbook creates an fapolicyd rule based on examples in the Red Hat fapolicyd documentation for RHEL 10.1.  This allows modern versions of ansible (ansible-core 2.11+) to execute automation on an fapolicyd enabled device.  This is just one example, there are many more ways to craft this rule.  

# custom executable example 
The fapolicyd-ls.yml is created from the working example in the [RHEL 10 Security hardening guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/security_hardening/blocking-and-allowing-applications-by-using-fapolicyd)

This copies the /bin/ls command to /tmp/ls and creates a rule using a sha256 checksum to allow the ls command to execute when copied to /tmp/ls