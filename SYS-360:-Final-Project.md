**Using previous knowledge from the class, we are to build a LAMP Stack in which the Database (MySQL) is on a separate server on a private subnet from the Web Server.**

## Networking
With Amazon Virtual Private Cloud (VPC), we can create a new Public Cloud, Gateway, Subnets, and Elastic IPs.

### VPC
Navigate to **VPC**, then **Your VPCs**, and select **Create VPC**. Enter the following settings:

![image](https://user-images.githubusercontent.com/31737046/143945846-6c525226-39aa-4155-a0f9-7bde718e1f4d.png)

### Gateway
Navigate to **VPC**, then **Internet Gateways**, and select **Create Internet Gateway**. Once created, attach the Gateway to a VPC using the **Actions** menu.

### Subnets
Navigate to **VPC**, then **Subnets**, and select **Create Subnet**. Enter the following settings:

![image](https://user-images.githubusercontent.com/31737046/143946188-e56ef537-d9d0-4db1-adca-fee1e29b0a20.png)

### Elastic IPs
Navigate to **VPC**, then **Elastic IPs**, and select **Allocate Elastic IP Address**. After creating them on `us-east1`, your screen should look like this:

![image](https://user-images.githubusercontent.com/31737046/143946700-22ac7ec2-f0e3-4a9a-8e25-137b874098a6.png)

## Instances
For this project, we need three new instances; **Web**, **Management**, and **MySQL** machines. For these machines, I used **Amazon Linux 2 AMI (HVM) - Kernel 5.10** and there were a few configuration changes that needed to be made:
* Make sure that the machines are "Free Tier"
* Switch their VPC to the one just created and change the Subnet

After creating the three machines, your **EC2 Instances** page should look like this:

![image](https://user-images.githubusercontent.com/31737046/143947819-1fcb8609-15f4-40f3-9fd9-e594d720b79d.png)

## Security Groups
We also created new security groups for this VPC. One for the public subnet that allows for HTTP to Web and SSH to the Jumpbox. The other is for the private subnet that allows for MySQL only from EC2 Web and SSH to the Jumpbox.

#### Public Security Group
##### Inbound
![image](https://user-images.githubusercontent.com/31737046/143948832-fb76c03d-d9dd-417c-b1a6-c11d35c59c21.png)

##### Outbound
![image](https://user-images.githubusercontent.com/31737046/143948856-b662e962-c126-4b3d-9a1b-0ef8a34cd350.png)

#### Private Security Group
##### Inboud
![image](https://user-images.githubusercontent.com/31737046/143948972-e04a8e61-fb89-4470-ac3e-5817f58f5962.png)

##### Outbound
![image](https://user-images.githubusercontent.com/31737046/143949006-df09635b-c9ee-49d9-addd-d453dcccaf73.png)
