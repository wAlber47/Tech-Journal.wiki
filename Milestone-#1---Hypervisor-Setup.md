## EXSI Install & Configuration

On the cyber.local network, navigate to `super-ipmi4.cyber.local` and `\\rackstation.cyber.local\isos\F21`.

From there, log in to the IPMI with the credentials provided, and navigate to **Virtual Media** -> **CD-ROM Image**.

Enter the share host as rackstation, and then the path to the image relative to rackstation, then enter your cyber.local credentials.



**Restart** the IPMI, and use **Remote Control** -> **iKVM/HTML5** to remotely manage the server. Once the machine posts, click **F11** and select **ATEN Virtual CDROM YS0J** as the boot device. ESXi should begin installing.

After the first phase of installation completes, follow the prompts and select the **smaller** disk. You should then enter the password, mine is `paSS12345!`. Complete the remaining prompts and ESXi should finish installing.