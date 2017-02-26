# NOTE

THIS IS STILL A WORK IN PROGRESS - THE INTENTION IS TO REDUCE THE NUMBER OF MANUAL STEPS LISTED HERE ONCE ALL ISSUES HAS BEEN RESOLVED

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
2. You will also need to create **~/.ssh/##key-pair-name##_id_rsa** on your machine so Ansible can access it later when provisioning the server (e.g: ~/.ssh/TerraformSftp-Key_id_rsa)
3. The **modules-vars.tf file** defines the variables required. Configure values for these in a new **modules.tfvars** file - Note: this should not be committed to source control for security reasons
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

**_NOTE: We have committed the vault.yml files without encrypting with ansible-vault - since these are only example values you should not do the same - be sure to encrypt these files before committing_**

1. Run **"cd /vagrant/ansible"** to change to the local sync of the folder
2. In the **all/...yml** files you need to set you AWS access key, secret key and region - no need to change anything else here
3. In the **aws/...yml** or the **local/...yml** files (depending on what env. you're targeting) you need to set the following:
a. **sftp_directories**: Build the default directory structure required for your users to be assigned to
b. **sftp_users**: Your users, passwords and root folder assignments - NOTE: To generate password you need to use this command: **_perl -e 'print crypt("password_1", "salt"),"\n"'_**
c. **sftp_user_groupN**: At the minute it supports these 3 user groups only - you can modify the roles/sftp/main.yml to add/remove or change name of these user groups - this will be imporved in a future commit
4. Finally you need to use ansible-vault to encrypt the sensitive info contained in all of the vault.yml files under the group_vars folder - keep note of the password as it will be needed later
5. Run **"sudo rsync -r /vagrant/ansible /vagrant_local_sync/ansible"** to sync all the updated files

## Provision on Vagrant

_Note: DO NOT run this on your local machine if using Mac and Linx, only target a vagrant VM as it will configure the environment with SFTP access_

1. Execute **"run-playbook.sh local ##ansible-vault-password##"** from the /vagrant_local_sync/ansible folder - this will provision the local vagrant host


## Provision on AWS

1. Run **"cd /vagrant_local_sync/terraform"** to change to the local sync of the folder
2. Run **"sudo terraform apply -var-file=modules.tfvars"** from the terraform folder - this will provision the VPC and EC2 Instance on AWS
3. Update the **ansible/inventory** file: 
a. Set the IP address of the 'sftpserver-aws' instance:
b. Set the private key file **~/.ssh/##key-pair-name##_id_rsa** of the key pair created during Terraform Configuration
4. Run **"sudo rsync -r /vagrant/ansible /vagrant_local_sync"** to sync all the updated files
5. Run **"cd /vagrant_local_sync/ansible"** to change to the local sync of the folder
6. Execute **"./run-playbook.sh aws ##ansible-vault-password##"** from the ansible folder - this will provision the server on AWS


## Potential Issues & Workarounds

1. IP address used in vagrant file already allocated to another machine on your network - fix is to change the IP in the Vagrantfile and the ansible inventory file
2. You may need to convert Windows line endings to Unix for all files depending on your git checkout settings - Run "find . -type f -print0 | xargs -0 dos2unix" at the repo root