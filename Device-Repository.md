# Device Repository

This project provides an easy-to-use tool to keep track of device information in a multicamera capturing system such as,
device name, serial number, firmware and more. So far this tool works only for RealSense D-400 Series devices.


### Prerequisites
For RealSense D-400 Series devices, [RealSense Library](https://github.com/IntelRealSense/librealsense) must be installed (optional) and the **realsense2.dll** must be present in the folder of the executable, as shown below.

![](https://github.com/VCL3D/VolumetricCapture/blob/master/device_init.png?raw=true)



## Running
Connect **only one** RealSense device to your computer and navigate to folder which contains the executable.
<br/>In CMD or PowerShell :
**`cd "path_to_executable_folder"`**<br/><br/>

After this, launch the executable with desired command and the corresponding arguments.<br/>
**`.\sensor_initialization.exe command argument`**<br/><br/>

Two options are possible for command argument:
* **ADD**\
Adds the connected device to the list under the name given as argument. Execution exemplar below\
**`.\sensor_initialization.exe add device_name`**\
If there is a device with the same name or the same serial number in the repository, an error message will appear like below.\
![](https://github.com/VCL3D/VolumetricCapture/blob/master/Add.png?raw=true "Title")\
Otherwise, a confirmation message will appear and the device should appear in the device list. After first run, the **device_repository.txt** file will be created and will be appended every time a new addition appears.\
![](https://github.com/VCL3D/VolumetricCapture/blob/master/file.png?raw=true "Title")<br/>



* **UPDATE**\
Updates the name of a device in the list (argument 1) to the given new name (argument 2)\
**`.\sensor_initialization.exe update old_device_name new_device_name`**<br/>
If there is no **old_device_name** in the list, or **new_device_name** already exists, an error message appears.\
![](https://github.com/VCL3D/VolumetricCapture/blob/master/Update.png?raw=true "Title")<br/>
In any other case, the device list is updated and shown.\


Here is an exemplar of the **device_repository.txt**
![](https://github.com/VCL3D/VolumetricCapture/blob/master/List.png?raw=true "Title")