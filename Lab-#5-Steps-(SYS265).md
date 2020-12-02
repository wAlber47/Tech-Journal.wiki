## Initial Setup
* Configure the three Ansible machines to have IP static IP Addresses, (.90, .91, .92).
* Add DNS records for the new systems.
* Configure a new user, "deplorer", who is a member of the sudo group.
* To test, SSH into .90 and run `nslookup` on the others, as well as ping `champlain.edu`.
## Install Ansible
```
sudo apt-add-repository ppa:ansible/ansible
sudo apt-get update
sudo apt-get install sshpass ansible -y
sudo apt-get install python-pip python-setuptools -y
sudo pip install wheel pywinrm pywinrm[kerberos]
ansible --version
```
## Deployer Passwordless Elevation
* Run `sudo visudo /etc/sudoers.d/sys265`
* Inside the file:
    * `deployer        ALL=(ALL)       NOPASSWD: ALL`
## Passwordless Login
* Create an RSA keypair with `ssh-keygen -t rsa -C "sys265"`, set it to have a passphrase.
* Use `ssh-copy-id -i ~/.ssh/<pub-key> user@host` to send the file to both Ansible01 and Ansible02.
* `ssh-add -t 14400` will set the encryption timer.
* `ssh ansible01-walber` and you should successfully connect. Make sure you are logged into deployer.
## Ansible Basics
* To use Ansible, you have to create an inventory and groups with what hosts you have.
* We created an inventory file and added both our ansible hosts. Once the hosts are configured properly, you can run commands through them.
* `ansible all -a id -i inventory.txt` will return us the ID command after it has been ran on each machine.
* We can also group items in our inventory file and specify them when we run commands. 
* [Ansible Galaxy](https://galaxy.ansible.com/) contains all of the packages that can be run on Ansible.
## Windows Configuration
* Run Powershell as an Administrator
    * `wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1`
* Then run the script that was downloaded.
    * `Unblock-File .\ansible.ps1`
    * `.\ansible.ps1 -Verbose`
* Back on your Ansible Controller:
    * Add the windows host to the inventory file:
         * ``` 
           [Windows]
           mgmt01-walber
           [windows: vars]
           ansible_user=walber-adm@walber.local
           ansible_connection_winrm
           ansible_winrm_server_cert_validation=ignore
           ansible_winrm_transport=ntlm
           ansible_winrm_port=5986
           ```
    * From there, you can run the same Android Galaxy packages and dependencies as on a Linux box.