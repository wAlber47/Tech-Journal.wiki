1. Install Git on docker01, web01, and mgmt01. Use this [link](https://github.com/wAlber47/Tech-Journal/wiki/Installing-Git) for help.
### docker01
1. Clone the GitHub repository.
1. Inside of the repository create a directory structure:
    1. Add `sys265` as the root.
    1. Inside of `sys265`:
        1. `touch 50-cloud-init.yaml`
        1. `touch cloud.cfg`
        1. `touch docker-compose.yml`
        1. `touch docker.txt`
        1. `mkdir hosts`
1. Commit and push the changes to your repository: 
    1. `git add` all the files
    1. `git commit -m "<description of changes>"`
    1. `git push -u origin master`
    1. Confirm folders are available to view online.
### mgmt01
1. Clone the GitHub repository.
1. Add a new folder inside of sys265 titled `mgmt01`.
1. Create a `README.md` with the hostname in it.
1. Add files, commit, and push the changes to GitHub.
1. Back on docker01, pull the changes. 
### web01
1. Clone the GitHub repository.
1. Inside of sys265, create a new folder structure:
    1. `mkdir -p linux/{public-keys,centos7}`
    1. `cd linux/`
    1. `ls` to confirm folders created properly.
    1. Create a file with [this](https://github.com/wAlber47/Tech-Journal/wiki/secure-ssh.sh-Content) titled `centos7/secure-ssh.sh`.
    1. `chmod +x centos7/secure-ssh.sh`
    1. `cat centos7/secure-ssh.sh` to confirm.
### Creating an RSA Keypair
1. `ssh-keygen -t rsa -C "sys265"`
    1. Leave all the options blank.
1. `cp ~/.ssh/id_rsa.pub .` while you're in `sys265/public-keys`.
### Hardening Script
You are going to need to figure out how to create a user that can only login via an RSA private key using a script. 
