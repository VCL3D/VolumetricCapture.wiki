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
* **ADD**<br/>
**`.\sensor_initialization.exe add device_name`**<br/>



 Choose one of the two commands provided, 
add and update.

Adding a device to the list requires the device name. If name is already taken or device serial number already exists
in the repository, the tool will warn you about this conflict.
![](https://github.com/VCL3D/VolumetricCapture/blob/master/Add.png?raw=true "Title")



If device addition is successfull, the device information is added to the file "device_repository.txt" (created after first device entry).

![](https://github.com/VCL3D/VolumetricCapture/blob/master/List.png?raw=true "Title")




Updating/renaming functionality is also present. If the new name already exists in the repository, a warning is thrown.

![](https://github.com/VCL3D/VolumetricCapture/blob/master/Update.png?raw=true "Title")
