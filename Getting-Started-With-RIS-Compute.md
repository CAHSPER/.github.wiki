# Connecting to RIS Compute
Before you can access any RIS service - including the GUI services - you need to connect via the terminal at least once to establish your account.

The first step to connecting to RIS compute is to ensure that your user account has been granted access. If subsequent connection steps result in the connection being automatically closed, it may be the case that you were not actually granted permission. Your PI with the active account must submit a ticket to IT Support to request you be given access here: [(https://jira.wustl.edu/servicedesk/customer/portal/2)](https://washu.atlassian.net/servicedesk/customer/portal/2)

If you are using a Mac or Linux computer, you can use the built-in terminal. If using windows, you will want to install the following 2 items from the Microsoft store:<br>
[Windows Terminal](https://www.microsoft.com/store/productId/9N0DX20HK701) <br>
[Windows Subsystem for Linux - Ubuntu](https://www.microsoft.com/store/productId/9PDXGNCFSCZV)

First you will need to install the Windows subsystem for Linux. To do so, find the Terminal app in your start menu, right click on it and run as administrator. Then run the following commands in PowerShell (the default terminal):
```console
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

```console
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart 
```

Once this has been completed, open the Windows terminal, then open a new Ubuntu tab.
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/df2f0b69-90e2-4011-ab66-c3ebaa419bf9)

If Ubuntu is telling you Linux subsystem is not activated, then you will need to manually change the setting. To do so, search for Control Panel, then go to Programs. Under Programs and Features, select "Turn Windows features on or off".  Scroll down near the bottom and check the box next to "Windows Subsystem for Linux", hit OK, and then reboot your computer. 

After the Ubuntu terminal is running, you may need to wait for a few minutes while it installs. Once this completes, you will be asked to set up a Unix username. You can make it anything, though making it the same as your Windows/WUSTL username is likely the easiest. You will then be asked to set a Unix password. You will likely not need to use this username/password combo again, but should keep track of it regardless just in case. 

Inside the Ubuntu terminal, use one of the following four lines to connect with one of the clusters

```console
ssh {username}@compute1-client-1.ris.wustl.edu
```
```console
ssh {username}@compute1-client-2.ris.wustl.edu
```
```console
ssh {username}@compute1-client-3.ris.wustl.edu
```
```console
ssh {username}@compute1-client-4.ris.wustl.edu
```

![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/8f28b8df-aa4f-41f6-bac2-e0fe09b456db)

You will be prompted for your account password after that - this is your WUSTL account password. Note that unlike Windows, you will not see any asterisk or cursor movement (that's a security feature), but it is being entered. Once done, the command line will now indicate you are working inside the compute environment.


# Mounting Drive Paths
Now that you are connected to RIS Compute, there are a number of ways to execute scripts/programs. The RIS compute environment is a virtual image and has its own paths to the RIS Storage filesystem. The first step you will want to take is to establish a mapping of the RIS storage paths so RIS compute can access them, and preferably to make them compatible. The example below shows how to do so for opening an environment through the command line:

```console
export LSF_DOCKER_VOLUMES='/storage1/fs1/{COMPUTEGROUP}/Active://storage1.ris.wustl.edu///{COMPUTEGROUP} //Active /scratch1/fs1//{COMPUTEGROUP}:/scratch1/fs1//{COMPUTEGROUP}'
```
For the Johnston lab - where the compute group is "johnstonkj" - it looks like this:
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/fccc4bce-21a2-4272-b1d0-4004218cff2b)

While our folder access to the RIS Storage through the Windows files explorer works according to a path such as <br>
<b>\\\storage1.ris.wustl.edu\johnstonkj\Active</b>  <br>
the Linux system image on RIS compute reaches it through <br>
<b>/storage1/fs1/johnstonkj/Active</b> <br>
<br>Using the mapping as shown above is one necessary component of allowing the same programs and scripts to be executable both on your local computer and on RIS compute.

# Writing Cross-compatible Code
As seen above, the file paths don’t just differ by default, but Linux and windows use different separators. The way around this is to use a double forward-slash for all separators. This will be interpreted as a directory separator by both Windows and Linux. Additionally, you cannot use any mapped drives in the file path (e.g. we cannot use R:\Active), but must write out the full path. Below is an example of compatible path code in SAS.
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/8123ba69-1617-492e-8320-6371d0a4af3a)

Remember that RIS Compute can only access files from RIS Storage (and only those with a mapped filepath) – it cannot access anything stored on your computer, Box, OneDrive, etc. Another important note is that when importing files in your script, the Linux environment will be case sensitive. So while NEDS_2019_Core.csv will still pick up NEDS_2019_CORE.csv in Enterprise Guide on Windows, it will not RIS Compute.
