
## Installing a Stata License
In order to run Stata in the RIS, you must have a license file on RIS storage. The license file is called stata.lic, and can usually be found in C:\Program Files\Stata17 (or similar for other versions of Stata).
It is recommended that you place the license file in /Active/stata_license but any folder on RIS storage can be used as long as the intended user(s) have at least read access to the folder and license file. If you have multiple users using their own licenses, they can be placed in subfolders, and each will use that subfolder for mapping the license directory, as described in later steps.
_Please note that RIS asks that if you will be using the same license file for multiple people, if they will be running Stata at the same time, that you please obtain a multi-user license_

### Creating a License File
If you do not have a license file available, but do have the license document which contains the serial number, authorization, and code, then this can be used to generate a license file using the steps outlined here: https://docs.ris.wustl.edu/doc/compute/recipes/tools/stata-quickstart.html#generating-a-stata-license-file

## Opening Stata through OOD
Stata Open-On-Demand can be accessed here: https://ood.ris.wustl.edu/
Either go to the Interactive Apps menu option and select Stata from the dropdown, or go to My Interactive Sessions and select Stata from the left menu<br>
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/3188913e-ed27-4868-9174-0edf5ef98b8c)
<br>

## Setting up the Stata Session
For Stata, you will need to use the drive and scratch mounts as in other RIS services, but will also need to mount the license file path.
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/7fb4e7f4-018d-498f-b32b-9f4d7cb48cad)<br>
The mount line should follow the following format:
```command
/storage1/fs1/{COMPUTE_GROUP}/Active://storage1.ris.wustl.edu//{COMPUTE_GROUP}//Active /scratch1/fs1/{COMPUTE_GROUP}:/scratch1/fs1/{COMPUTE_GROUP} {PATH_TO_LICENSE_FOLDER_LINUX_FORMAT}:/opt/stata
```
Note that the path to the license folder should follow the RIS format of /storage1/fs1/{COMPUTE_GROUP}/ rather than the Windows format.
For example, for the Johnston lab, using a license path of //storage1.ris.wustl.edu/johnstonkj/Active/stata_license the mount line would be as follows:
```command
/storage1/fs1/johnstonkj/Active://storage1.ris.wustl.edu//johnstonkj//Active /scratch1/fs1/johnstonkj:/scratch1/fs1/johnstonkj /storage1/fs1/johnstonkj/Active/stata_license:/opt/stata
```

In Stata, datasets are held in memory, so you will want to request enough memory to hold the data you will be working with. If you are using the multi-processor edition, you may also want to request additional CPUS. The below example shows 32GB of memory and 8 processors requested
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/f664670a-f95e-421c-bdbb-2cf95c8afc55)<br>
Also be sure to request a sufficiently long session (up to 24 hours) to handle the job you will be running.

Then click "Launch" and wait for the session to be built.
<b>NOTE: The UI does not tell you if there is an error, such as a typo in your mount text. Instead, the session will simply disappear. This is most likely the result of a typo in the startup command, so if this happens, double check the text you have entered for errant spaces, missing colons, etc.<b>

Once the session has been loaded, click "Launch Stata" and a new window/tab will open.

## Accessing Stata
There are multiple license versions of Stata available which use different executables, so you will need to enter the correct one in the command.
When you first open the RIS Stata environment, there will be an xterm window. Type in the following command, based on the highest license level of Stata available to your license, and click enter to open Stata.

Multi-processor:
```command
xstata-mp
```

Standard Edition:
```command
xstata-se
```

Basic:
```command
xstata
```
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/d15c5731-1fb9-4fa9-bb8e-c4960631388d)<br>

A Stata Application window will then open.
Select the "Open" folder icon in the upper left corner, or select File -> Open from the menu and select "File System" from the places menu option on the left. Scroll down and storage1.ris.wustl.edu should be available, where you can access your RIS Storage files. <br>
![image](https://github.com/CAHSPER/MedicareIRL/assets/59625419/ed89196f-c240-43f7-95a3-e4075c51382b)

_**When you are done, please delete your session from the "My Interactive Sessions" page to release the allocated resources!**_
