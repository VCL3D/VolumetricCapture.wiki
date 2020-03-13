# Architecture
For the needs of the capturing system, 4 [Intel NUC](https://www.intel.com/content/www/us/en/products/boards-kits/nuc.html)
,4 [Intel Realsense D-400 Series](https://software.intel.com/en-us/realsense/d400) and a  high-end desktop workstation are required, as well as 4 tripods(standard digital camera tripods [e.g.](https://www.amazon.com/gp/product/B005KP473Q/ref=s9_acsd_top_hd_bw_b25tO_c_x_1_w?pf_rd_m=ATVPDKIKX0DER&pf_rd_s=merchandised-search-3&pf_rd_r=QRSR7NNHN6PCE8ESTKKP&pf_rd_t=101&pf_rd_p=738d674a-f2fe-58fd-ad11-57582fc76288&pf_rd_i=499310)) and [mounting stations](http://cpc.farnell.com/pro-signal/psg02632b/bracket-pole-mount-vesa75-100/dp/ST02464) for the devices and a LAN switch.


## NUC Setup
Our application was built and tested under Windows 10 operating system. In order to use the application, some Windows settings have to be set to each [Intel NUC](https://www.intel.com/content/www/us/en/products/boards-kits/nuc.html) (listed below).<br />

**Steps to setup [Intel NUC](https://www.intel.com/content/www/us/en/products/boards-kits/nuc.html)** :
* Disable Windows Updates. ([how to](https://www.windowscentral.com/how-stop-updates-installing-automatically-windows-10))
* Configure Local Time Zone to all devices.
* Enable Remote Desktop. ([how to](https://docs.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-allow-access))
* Enable High Performance Settings. ([how to](https://www.howtogeek.com/240840/should-you-use-the-balanced-power-saver-or-high-performance-power-plan-on-windows/))
* Disable USB power management. ([how to](https://www.windowscentral.com/how-prevent-windows-10-turning-usb-devices))
* Install remote-eye application and Remote Eye Windows Service. ([how to](https://github.com/VCL3D/VolumetricCapture/wiki/Remote-Service))



## Workstation Setup
* In order to easily represent a device by a user friendly unique name instead of serial number, adding and naming every device to the repository is highly recommended. A detailed manual is present [here](https://github.com/VCL3D/VolumetricCapture/wiki/Device-Repository). 

* The steps to setup the workstation PC are described in detail [here](https://github.com/VCL3D/VolumetricCapture/wiki/Volumetric-Capture-Setup).

# Hardware Sync
We take into serious account the fidelity of our multi-view data during the capturing phase. The simultaneous triggering of all acquizition processes between different cameras is realized with external hardware synchronization cables. In case you need more detailed description regarding the hardware synchronization cables visit our 
[Synchronization Cables Section](https://github.com/VCL3D/VolumetricCapture/wiki/Synchronization-Cables).

## Intel RealSense D415 Setup
Intel RealSense devices offer the option to externally trigger multiple devices (which serve as **Slave** devices) via the signal of another device (that serves as the **Master** device). This done by using the GPIO port placed on top of the device.

![](https://raw.githubusercontent.com/VCL3D/VolumetricCapture/master/doc/gpio.png)

In order to use this option you will have to assemble a set of cables that enable the **Master** device to send trigger signals to the **Slave** devices. Here is the list of materials for a cable that connects **one** master device with **one** slave:

* 2 x [Connector Housing](http://export.farnell.com/jst-japan-solderless-terminals/shr-09v-s-b/connector-housing-9way/dp/1679115).

* If you only want to use the GPIO port for external syncing between the system's devices then you need only two cables. However, if you want to use any features that may become available by Intel (and make use of other pins of the GPIO port) in the future, then you will need 9 cables for each device-to-device connection. We recommend a good shielded 9-core ribbon cable like [this](http://export.farnell.com/3m/3659-9/ribbon-cable-rnd-flat-9way-30/dp/297057?st=3659-9%20RIBBON%20CABLE).

* Additionally, you will have to get 4 (or 18) x [connector contacts](http://export.farnell.com/jst-japan-solderless-terminals/ssh-003t-p0-2/crimp-terminal-sh-series/dp/1679142).

* If you cannot assemble your own cables, there is a chance to find and purchase ready-made cables but with not many options regarding length.

* You can find further instructions about assembling the hardware sync cables in the corresponding [Intel's white paper](https://realsense.intel.com/wp-content/uploads/sites/63/Multiple_Camera_WhitePaper_rev10.pdf). 

## Kinect for Azure Setup 
The hardware synchronization of the Kinect for Azure devices is much easier as the required synchronization cables are standard 3.5-mm audio cables. [Microsoft Docs](https://docs.microsoft.com/en-us/azure/kinect-dk/multi-camera-sync) provide a detailed description of the cables and the hardware cables configuration between multiple devices.

## Running the application
Once all of the above steps are completed, you can launch the application which is under **volumetric_capture** folder at [Releases](https://github.com/VCL3D/VolumetricCapture/releases) by double clicking **volumetric_capture.exe**.
