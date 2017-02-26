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
</code></pre>

## Terraform Configuration

1. Create a new key pair from the AWS Console
2. You will also need to create ~/.ssh/##key-pair-name##_id_rsa on your machine so Ansible can access it later when provisioning the server (e.g: ~/.ssh/TerraformSftp-Key_id_rsa)
3. The modules-vars.tf file defines the variables required. Configure values for these in a new modules.tfvars file - Note: this should not be committed to source control for security reasons
4. Run the following commands to sync all files from the Vagrant shared folder to a local folder so that terraform is able to create the symlinks its needs to - with a volume mounted from Windows "terraform get" will fail due to lack of permissions to create symlinks
<pre><code>
sudo rsync -r /vagrant/ /vagrant_local_sync 
sudo chmod -R 775 /vagrant_local_sync
sudo chown vagrant /vagrant_local_sync
</code></pre>
5. CD to /vagrant_local_sync/terraform then run the following:
<pre><code>
sudo terraform get
terraform plan -var-file=modules.tfvars
</code></pre>


## Ansible Configuration

1. Run "cd /vagrant/ansible" to change to the local sync of the folder
2. In the all/...yml files you need to set you AWS access key, secret key and region - no need to change anything else here
3. In the aws/...yml or the local/...yml files (depending on what env. you're targetting) you need to se the follows:
a. sftp_directories: Build the default directory structure required for your users to be assigned to
b. sftp_users: Your users, passwords and root folder assignments - NOTE: To generate password you need to use this command: perl -e 'print crypt("password_1", "salt"),"\n"'
c. sftp_user_groupN: At the minute it supports these 3 user groups only - you can modify the roles/sftp/main.yml to add/remove or change name of these user groups - this will be imporved in a future commit
4. Finally you need to use ansible-vault to encrypt the sensitive info contained in all of the vault.yml files under the group_vars folder - keep note of the password as it will be needed later
5. Run "sudo rsync -r /vagrant/ansible /vagrant_local_sync/ansible" to sync all the updated files