**This page displays the deliverables for this milestone, rather than documentation. As the documentation is fairly straightforward in terms of running ansible playbooks and deploying new virtual machines.**

## File Server
Firstly, create a new VM named `fs-blue4`:

![image](https://user-images.githubusercontent.com/31737046/142729373-422c8ed1-b294-4417-b6ea-efef7eb24f81.png)

Place the VM on the `blue4-wan` network, leave it powered off:

![image](https://user-images.githubusercontent.com/31737046/142729386-496eb9b1-259d-40fa-952b-45ca6153a496.png)

Make the static addressing for the machine, using our `vyos-utils`:

![image](https://user-images.githubusercontent.com/31737046/142729631-d12ce960-cf2c-4cb6-9c33-b31943c3540d.png)

Couldn't get this to work no matter what I tried, so I just manually entered them and would circle back later to figure this out:

![image](https://user-images.githubusercontent.com/31737046/142729658-840d34fb-710b-4c56-99c5-7188f098422e.png)

Then, start the VM and wait for it to get an IP Address, runing `ipconfig /all` on `fs-blue4`:

![image](https://user-images.githubusercontent.com/31737046/142729911-cdd90beb-944a-404e-a687-46f0a9fc4dfb.png)

Running the [windows-networking.yaml](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/windows-networking.yaml) playbook with the [windows.yaml](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/inventories/windows.yaml) inventory file that adjusts the IP to static:

![image](https://user-images.githubusercontent.com/31737046/142730509-bdc6c179-2898-4e47-8ead-f714eaa01f2d.png)

Re-running `ipconfig /all` on `fs-blue4` to check that DHCP isn't enabled:

![image](https://user-images.githubusercontent.com/31737046/142730864-32fa615b-ee84-4776-af96-763877cc1a3c.png)

# [Domain Joiner](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/domain-joiner.yaml)

Successfully Running Playbook:

![image](https://user-images.githubusercontent.com/31737046/142732176-1b62014d-340b-4800-a717-73d121a3f6e1.png)

Running `Get-ADComputer` on `dc-blue4`, showing that fs01 is joined and in the correct OU:

![image](https://user-images.githubusercontent.com/31737046/142732112-bde17557-abc8-4be0-a62d-25c5d3bea682.png)

SSH into `fs-blue4` using the `deployer` domain account:

![image](https://user-images.githubusercontent.com/31737046/142732243-357c6422-cec7-4da9-91ef-c0469a2613e2.png)

## WKS01 + WKS02

Deploying two Windows 10 Linked Clones to Blue4-WAN:

![image](https://user-images.githubusercontent.com/31737046/142732309-d5845c66-3224-4a8d-bf0e-cd50f9ab0029.png)
![image](https://user-images.githubusercontent.com/31737046/142732342-d31f7644-f7f6-4527-9cb3-5741a2fc3e0b.png)

Using `480utils.ps1` to get the IP Address of the systems:

![image](https://user-images.githubusercontent.com/31737046/142732439-916e76a4-4199-45fe-883e-7f33dd5ce884.png)
![image](https://user-images.githubusercontent.com/31737046/142732451-f612c6f8-c7e4-4992-9eae-84696566062f.png)

Running Domain Joiner on `wks1` and `wks2`:

![image](https://user-images.githubusercontent.com/31737046/142732561-f078e2e0-17c2-4876-bb46-6f45f5127aa4.png)

SSH into `wks1`:

![image](https://user-images.githubusercontent.com/31737046/142732604-0da02ae2-deab-470b-8e93-f8cbce18648f.png)

SSH into `wks2`:

![image](https://user-images.githubusercontent.com/31737046/142732622-3e4aed7e-0ac6-4e05-bd27-9e6d4ce16b9e.png)

Showing `wks1`+`wks2` using `Get-AD Computer`:

![image](https://user-images.githubusercontent.com/31737046/142732655-7f2aec2f-46fe-4ff4-b2f9-0de4318d027c.png)

# [windows-remote-access.yaml](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/windows-remote-access.yaml)

RDP Session into `wks1` showing Power Profile

![image](https://user-images.githubusercontent.com/31737046/142733418-15178281-09c1-409b-9ab0-98a3a803b2ee.png)

# [windows-software](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/windows-software.yaml)

`windows-software.yaml` playbook successfully running for Chrome:

![image](https://user-images.githubusercontent.com/31737046/142734082-41dcc259-072d-4015-b48b-5c741190c4cc.png)

Chrome on `wks1`:

![image](https://user-images.githubusercontent.com/31737046/142734074-97c9bcce-da66-454a-b246-fbf98097b0ea.png)

`windows-software.yaml` installing Putty and Wireshark:

![image](https://user-images.githubusercontent.com/31737046/142734379-13ff7dc0-31fe-4fc0-9533-a5a7fccb2b6b.png)

Putty and Wireshark on `wks1`:

![image](https://user-images.githubusercontent.com/31737046/142734334-5df829aa-1d4b-47e4-b5ae-b5eb8033ab68.png)
![image](https://user-images.githubusercontent.com/31737046/142734356-4832a24f-b8ac-4e78-b738-63d9f3bde316.png)

