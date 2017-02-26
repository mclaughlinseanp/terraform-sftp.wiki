## Pre-requisites

_Note: First 2 steps for Windows users only. For Linux and Mac users you should just be able to install Ansible & Terraform directory onto your machines_

1. Install latest version of VirtualBox on your Windows machine
2. Install latest version of Vagrant on your Windows machine
3. Install Terraform (optional if using vagrant as already covered by vagrant init script)
4. Install Ansible (optional if using vagrant as already covered by vagrant init script)


## Vagrant Setup

_Note: This is only for Windows users. For Linux and Mac users you should just be able to install Ansible & Terraform directory onto your machines_

1. Run vagrant up from the repository root directory to provision your Ubuntu VM - this will take a few mins so be patient
2. ssh into the machine using vagrant ssh using something like Cygwin, Babun or even just the git bash command line
3. Run the following to add the current Vagrant IP address to known hosts so local provisioning will work

<pre><code>
    known_hosts_file=~/.ssh/known_hosts
    vagrant_ip=192.168.88.101
    touch $known_hosts_file
    ssh-keygen -R $vagrant_ip
    ssh-keyscan -H $vagrant_ip >> $known_hosts_file
</code><pre>