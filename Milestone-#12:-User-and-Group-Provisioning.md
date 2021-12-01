## Gathering User Data
For my test data, I've found a datasheet online that includes the Players in the English Premier League from the 2017/18 Season. The online source can be found [here](https://www.kaggle.com/mauryashubham/english-premier-league-players-dataset). There is also a raw version in my GitHub, which can be found [here](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/user-group-provisioning/user-data.csv).

It has some data that isn't necessary but overall I can make groups from the teams as well as the positions and nationalities if necessary.

## Creating Users and Groups
By expanding a password generating script that was found [here](https://dev.to/onlyann/user-password-generation-in-powershell-core-1g91), we were able to create our own version parsed through the data from out CSV file to create Active Directory Users and Groups.

This finished script can be seen [here](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/user-group-provisioning/password-gen.ps1).

Below are the two files that were created by the `password-gen.ps1` script:
* [Groups](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/user-group-provisioning/groups.csv)
* [User Accounts](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/user-group-provisioning/accounts.csv)

## Adding AD Users and Groups with Ansible
With Ansible, we can leverage the Accounts and Groups files that we just created to add these users to our Blue4 Active Directory server. 

All of the Ansible files that we used in this process can be found here:
* Add files

The command and some of it's output can be seen here:
🚧 

## Milestone Deliverables
* Develop a test data set containing users and groups. ✔️ 
* Create at least 5 groups and 100 users that span those groups ✔️ 
* Create a new named domain administrator 🟨 
* Add Users to the appropriate Accounts OU
* Create SMB File shares for each group such that group members have full control over their own share.
