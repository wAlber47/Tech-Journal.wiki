## Gathering User Data
For my test data, I've found a datasheet online that includes the Players in the English Premier League from the 2017/18 Season. The online source can be found [here](https://www.kaggle.com/mauryashubham/english-premier-league-players-dataset). There is also a raw version in my GitHub, which can be found [here](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/user-group-provisioning/user-data.csv).

It has some data that isn't necessary but overall I can make groups from the teams as well as the positions and nationalities if necessary.

## Creating Users and Groups
By expanding a password generating script that was found [here](https://dev.to/onlyann/user-password-generation-in-powershell-core-1g91), we were able to create our own version parsed through the data from out CSV file to create Active Directory Users and Groups.

This finished script can be seen [here](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/user-group-provisioning/password-gen.ps1).

Below are the two files that were created by the `password-gen.ps1` script:
* [Groups](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/user-group-provisioning/groups.txt)
* [User Accounts](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/user-group-provisioning/accounts.csv)

## Adding AD Users and Groups with Ansible
With Ansible, we can leverage the Accounts and Groups files that we just created to add these users to our Blue4 Active Directory server. 

The playbook used to execute this process can be found [here](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/user-group-provisioning/parse_csv.yaml).

The command and some of it's output can be seen here:

![image](https://user-images.githubusercontent.com/31737046/144680842-502a7fab-1713-4edc-90a3-df536f3879da.png)

![image](https://user-images.githubusercontent.com/31737046/144680948-92c2af18-694c-430b-b1fc-f9f2c2540455.png)

![image](https://user-images.githubusercontent.com/31737046/144681718-8238d753-0405-4f4d-839f-155ce513b1e3.png)

By running this playbook, we successfully created **20 Groups** and around **400 Users** on the Blue4 Domain. 

## Creating an SMB File Share
Here, we used `fs-blue4` to host a File Share Server on the domain. Using Ansible we created a new folder for each group that only members of that group have access to. 

The playbook used to execute this process can be found [here](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/user-group-provisioning/smb-share.yaml).

Below are the outputs of running that playbook: 

![image](https://user-images.githubusercontent.com/31737046/144686268-7415a1b6-5b74-4893-98cd-664e5495d8c1.png)

![image](https://user-images.githubusercontent.com/31737046/144686280-85200b78-07fd-441b-afe2-4187331be233.png)
