## Leveraging AD with vSphere
For this, we are going to use our Active Directory accounts in order to log in to vSphere.

To start, go to **Menu** -> **Administration**, then find **Single Sign On Configuration**.

From there, head to **Active Directory Domain** and follow the steps to join the domain. Once joined, we have to **reboot** vCenter. To do this, go to **Deployment**, then select the `alber.local` node. 

This can also be done from the **Management Interface**, (using port 5480). Then select **Actions** -> **Reboot**. This will take some time.

Now, we are going to associate a group on Active Directory with a user group on vCenter. Meaning that members of the Domain Admins group in Active Directory will be part of the Administrator group of vCenter.

**Before** adding in our groups, we need to set the **domain** as an **identity source**. To do this, go back to the **configuration menu** that were accessed earlier. The settings should look like this, make sure to set it as default:

![image](https://user-images.githubusercontent.com/31737046/134524644-fb612658-6139-4266-92a4-71ecc18784d5.png)

Head to **Users and Groups**, then select **Groups**, find the **Administrators** group. Now click **Add a Member**, but instead of choosing **vsphere.local**, select our local domain. Then search **Domain** and add the **Domain Admins** like this:

![image](https://user-images.githubusercontent.com/31737046/134524957-8e8c3cd8-9637-42b8-9173-33a4ee67801e.png)

We should now be able to **log in** as a named **Domain Administrator**.

![image](https://user-images.githubusercontent.com/31737046/134525188-a7ed6cb3-2238-4897-b0f9-0168f2871ce9.png)

## Licensing vCenter and vSphere
Going to license vCenter and vSphere (super4) in this section of the Milestone.

### vCenter Licensing
Fairly straightforward, follow the steps as follows:
- **Right Click** on `vcenter.alber.local` within vSphere client. 
- Select the **Add a License** button, then **New License**.
- Copy the **vCenter Key** into the box. After doing this, everything should be populated.
- Change the **License Name** to `vCenter-480-F21`.

![image](https://user-images.githubusercontent.com/31737046/134526345-fe2bbd13-571a-46d9-8431-84f024ce111d.png)

### vSphere
Fairly straightforward, follow the steps as follows:
- Open up the hierarchy menu until **super4** is visible.
- **Right Click** on `super4` within vSphere client. 
- Select the **Add a License** button, then **New License**.
- Copy the **vSphere Key** into the box. After doing this, everything should be populated.
- Change the **License Name** to `super4-480-F21`. This license will apply to **eight different** `superX` systems.

![image](https://user-images.githubusercontent.com/31737046/134527121-276e2ab7-baf3-420b-b05b-ecc331289bda.png)

This should prevent the licensing warnings from popping up in the future.