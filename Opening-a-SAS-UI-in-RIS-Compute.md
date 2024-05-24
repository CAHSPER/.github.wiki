There are currently two ways to access SAS with a GUI on RIS Compute. The first is through a command line request. The primary advantage to this method is that it can be opened on any of the four clients, and so may be useful when running resource-intensive code and client 1 is experiencing significant traffic.


## Opening SAS UI Through OOD
Open-on-Demand can be accessed through https://ood.ris.wustl.edu/
You can then either select a module from the "Interactive Apps" dropdown, or go to "My Interactive Sessions"
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/be98d8f8-20a4-4ff3-8281-a11fc75a91aa) <br>
Select the SAS module to prepare to open SAS in RIS Compute.

The only field which must be entered by the user (though it should store it for subsequent sessions) is the Mounts field. 
As described in the "Getting Started" page, use text like the example below, but replace "johnstonkj" with your compute group name:
```text
/storage1/fs1/johnstonkj/Active://storage1.ris.wustl.edu//johnstonkj//Active /scratch1/fs1/johnstonkj:/scratch1/fs1/johnstonkj
```
The rest of the fields do not need to be changed, though you may want to increase the number of hours to keep the session active or the memory allocated, depending on the script you plan to run.<br>
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/d6206839-52b3-44f3-993e-459543bdeb62)<br>

After clicking "Launch", the interface will take a minute or two to start up.
<b>NOTE: The UI does not tell you if there is an error, such as a typo in your mount text. Instead, the session will simply disappear. This is most likely the result of a typo in the startup command, so if this happens, double check the text you have entered for errant spaces, missing colons, etc.</b><br>
Once the session has been loaded, click "Launch SAS"<br>
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/c5c57bed-9cd1-4fdd-ae5b-649a34ac13b3)

After doing so, the RIS SAS environment will launch. Unlike the command line method, you will not need to enter a password here.


## Opening SAS UI Through Command
The RIS compute environment is a virtual image and has its own paths to the RIS Storage filesystem. The first step you will want to take is to establish a mapping of the RIS storage paths so RIS compute can access them, and preferably to make them compatible. To do this, use the following line:
```command
export LSF_DOCKER_VOLUMES='/storage1/fs1/{COMPUTEGROUP}/Active://storage1.ris.wustl.edu//{COMPUTEGROUP}//Active/ /scratch1/fs1/{COMPUTEGROUP}:/scratch1/fs1/{COMPUTEGROUP}'
```
For the Johnston lab - with a compute group of "johnsonkj" - it looks like this:
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/dd727f4f-cd35-403e-b36f-e6722945d6af)
The purpose for this mapping is explain in the "Getting Started with RIS Compute" page.

After establishing the folder mapping, you will need to create a password for the VNC environment you are building. Use the following line in the terminal to do so:
```command
export VNC_PW={password}
```
You can you any password you want here. This will be used to access the web VNC interface once it is established. Next use the below code to build the VNC
```command
/scratch1/fs1/ris/application/bin/sas -G compute-{COMPUTEGROUP}
```
After doing so, you will be provided a link to the VNC SAS environment. It will take a minute or two before the link becomes active, but then simply open it in a browser to access the virtual environment. Don't worry about the perl warning that setting locale failed. This is just something from a RIS setting and doesn't affect anything.

![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/c5de9f2c-deaa-496e-8031-23c4792e0208)<br>
If you highlight the link and click CTRL+C, it may appear as though it did not copy the link, but it did.

Then follow the link and wait for the VNC image to load.
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/49963f03-a13c-4494-97c1-5e31fdc72ce6)<br>
If you forgot to set a VNC password, the job will fail. Once the environment is ready, open it through the link and use the VNC password you set to log in.<br>
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/7d67589c-62dd-4f43-a659-9ec651c3ff78)




## Using the RIS SAS UI

When the SAS environment first opens, you can close the change notice dialog, but keep the others open.<br>
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/5b91e21a-b9d2-4e7e-87c3-3f68481ad73e)<br>
If there is an XTERM widow open, you can minimize this.
On the bottom, on the right end of the toolbar, open the file manager. Then Click on file system. If you did everything correctly, you should see the storage1.ris.wustl.edu folder there, and your RIS storage folders should be available within it. <br>
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/beb8eb8a-7c5b-48f6-8c57-47b1d8c9ad7e) <br>

You can close the file explorer now. 
Now to run your program, click on the SAS Program Editor. If you accidentally closed it, you can open in through the SAS Output window or the SAS explorer under View -> Program Editor. 

In the program editor, go to File -> Open. In the Open dialog box, click on the root directory above “home”, which will be a single forward slash. <br>
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/831db114-0319-4b97-a88c-0cc3462a9a20)![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/ec07c7c4-ac63-4057-9877-ffd5c9b01d9c)
<br>
Double click on the root directory, then scroll down until you find the storage1.ris.wustl.edu folder. From here, you should be able to access the SAS programs you have saved on RIS storage. Once you open a SAS program, you can execute it from Run -> Submit
<br>
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/a1ce25de-910f-4a29-812e-2bb498a4e867)<br>

Once the program is submitted, the text will disappear, and the Program Editor window’s title will say “running” until the program is finished executing. The output can be tracked in the SAS Output window. 
As this is a virtual environment running on the RIS Compute cluster, you can close your computer and disconnect from the internet without interrupting your program from running. You may reconnect to the same environment using the same URL and password used to connect originally. Note that these environments will persist for 24 hours before closing. Any program that will take more than 24 hours to run must be executed through a command line batch job.

_**When you are done, please delete your session from the "My Interactive Sessions" page to release the allocated resources!**_