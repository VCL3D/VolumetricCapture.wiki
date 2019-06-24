# Device Repository

This project provides an easy-to-use tool to keep track of device information in a multicamera capturing system such as,
device name, serial number, firmware and more. So far this tool works only for RealSense D-400 Series devices.
Executable can be found under [Releases](https://github.com/VCL3D/VolumetricCapture/releases) in this repository, in the **volumetric_capture_beta_win64.zip** zipped folder, which has to be downloaded and extracted.


## Running
Connect **only one** RealSense device to a capturing PC (e.g. NUC). Then from your Workstation PC (that is connected to all capturing stations via LAN) navigate to the folder that contains the "device_repository.exe" executable.
<br/>In CMD or PowerShell :
**`cd "path_to_executable_folder"`**<br/><br/>
<p align="center"> <img src="https://github.com/VCL3D/VolumetricCapture/blob/master/doc/cd_to_directory.gif" width="500" alt="accessibility text"> </p>

After this, launch the executable with desired command and the corresponding arguments.<br/>
**`.\device_repository.exe command argument`**<br/><br/>
![](https://github.com/VCL3D/VolumetricCapture/blob/master/doc/cd_to_directory.png?raw=true "Title")\
Two options are possible for command argument:
* **ADD**\
Adds the connected device to the list under the name given as argument. Execution exemplar below\
**`.\device_repository.exe add device_name`**\
If there is a device with the same name or the same serial number in the repository, an error message will appear like below.\
![](https://github.com/VCL3D/VolumetricCapture/blob/master/doc/Add.png?raw=true "Title")\
Otherwise, a confirmation message will appear and the device should appear in the device list. After first run, the **device_repository.json** file will be created and will be appended every time a new addition appears.



* **UPDATE**\
Updates the name of a device in the list (argument 1) to the given new name (argument 2)\
**`.\device_repository.exe update old_device_name new_device_name`**<br/>
If there is no **old_device_name** in the list, or **new_device_name** already exists, an error message appears.\
![](https://github.com/VCL3D/VolumetricCapture/blob/master/doc/Update.png?raw=true "Title")<br/>
In any other case, the device list is updated and shown.
