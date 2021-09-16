**Before starting this, make sure to have these installed on the ESXi server from rackstation:**
* SW_DVD5_WIN_ENT_LTSC_2019_64BIT_English_-2_MLF_X22-05056.ISO
* SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO
* VMware-VCSA-all-6.7.0-15976714.iso

## Server19 Creation
We want to create a baseline Windows 2019 Server Virtual Machine that can be deployed to easily create an Active Directory server for our network. Using the second of the three ISO's above, create a new virtual machine with these configurations:

![image](https://user-images.githubusercontent.com/31737046/133601688-5627b784-2817-4c09-b438-301b76946a07.png)

For **Virtual Hardware**:
| Device  | Configuration |
| ------------- | ------------- |
| CPU | 2 |
| Memory | 4 GB |
| Hard Disk #1 | 40 GB (Thin) |
| Hard Disk #2 | 40 GB (Thin) |
| Network Adapter #1 | VM Network |
| CD/DVD Drive #1 | SW_DVD9... |

From here, **power on** the machine and following the installation instructions. Make sure to choose **Desktop Experience**. 

When prompted for the **Administrator** password, we want to make it so there is no password for this user. This can be by done by typing `ctrl+shift+f3`. This reboots and takes us to **audit mode**. It should boot up to the desktop.

Once booted, **move** the SysPrep tool off to the side and open up an **administrator** PowerShell console. Use `sconfig` to enter **Server Configuration**.

Then, we need switch update settings to **manual**, download and install **all updates**, and change the **time zone** to EST. Downloading updates may take multiple reboots and may take some time. Wait until the prompt shows that there are no available updates.

