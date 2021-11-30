## Simple SSH Port Forwarding
In order to forward a single port from one remote system to another all we need to do is run these commands:
* `ssh -N -L <port>:10.0.5.32:22 samwise@10.0.5.23`
    * This assumes that we have access to the `10.0.5.23` system.
* `ssh <user of '10.0.5.32'>@127.0.0.1 -p <port>`
    * Execute this command while the other one is running in the background.

The process that was demonstrated looks like this:

![image](https://user-images.githubusercontent.com/31737046/144081266-5afa530f-b5f6-4e3f-9830-0372cdf75cf0.png)

## Pivoting with AWS
After creating a new AWS EC2 Instance, we need to install some Proxies that will allow us to access some of the targets for this lab. Firstly, install **FoxyProxy** on Firefox on the Kali instance. After that, configure the extension's **settings** to match this:

![image](https://user-images.githubusercontent.com/31737046/144078893-0ed34457-e341-4140-9380-a5ad0f6a0523.png)

Once those are set, turn on the Proxy from the Firefox toolbar. After that, navigate to `api.ipify.org` should display our EC2 Instance's IP Address opposed to Champlain's or our ISP. We should also be able to **SSH** into the EC2 Instance using this command:

![image](https://user-images.githubusercontent.com/31737046/144080841-d406f444-93a2-4821-addb-0221a581ffff.png)

## Exploiting Rivendell
TODO - Add information, right now just filling with Pictures

![image](https://user-images.githubusercontent.com/31737046/144081952-b6b17322-e7c9-4c4e-bb4d-0575350e2d98.png)

![image](https://user-images.githubusercontent.com/31737046/144084253-c7f1e851-fbde-4087-bfc9-c23deebdf61f.png)

![image](https://user-images.githubusercontent.com/31737046/144084362-d591b6e1-c86f-420f-a8c5-6b7973e96ff9.png)

