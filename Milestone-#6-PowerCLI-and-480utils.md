## Installing and Configurating Visual Studio
Before starting to work on the 480utils script, there are a few things that need to be done to prepare. We have to install Visual Studio, link GitHub to Visual Studio, and install Powershell onto Visual Studio. All of this is fairly simple and can be done with these steps.

To **install Visual Studio** on `xubuntu-wan`, run `sudo snap install --classic code`.

In order to **link GitHub**, select the **Source Control** section on the left hand pane, from there simply enter the GitHub repo link and select the defaults. The screen should look very similar to this:

![image](https://user-images.githubusercontent.com/31737046/138107914-914f0cea-0e21-4e79-98ce-b1fb75c07012.png)

For the final part, which is to **install PowerShell**,  go to **File** -> **Preferences** -> **Extensions**, and search for Powershell. Then install the extension, the screen post-installation should look like this:

![image](https://user-images.githubusercontent.com/31737046/138109066-814f9107-b0ae-4f64-83f2-2bd549d75b4e.png)

## 480utils Script
The goal for this assignment is to write a Powershell script that prompts a user for all parameters required to create a linked clone. We've done this manually in past labs, so creating the script version of this shouldn't be too hard, however due to my lack of knowledge in this error it will take some trial and error.

#### [Here is where the script can be found within my GitHub.](https://github.com/wAlber47/Tech-Journal/blob/master/net480/480utils.ps1)
