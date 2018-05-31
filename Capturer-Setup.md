# Architecture
For the needs of the capturing system, 4 [Intel NUC](https://www.intel.com/content/www/us/en/products/boards-kits/nuc.html)
,4 [Intel Realsense D-400 Series](https://software.intel.com/en-us/realsense/d400) and a  high-end desktop workstation are required.

## NUC Setup
Our application runs under Windows 10 operating system, due to [Intel Realsense D-400 Series](https://software.intel.com/en-us/realsense/d400) requirement for hardware timestamping(auto den xreiazetai 99.5%).
Steps to setup [Intel NUC](https://www.intel.com/content/www/us/en/products/boards-kits/nuc.html):
* Disable Windows Update. ([how to](https://www.windowscentral.com/how-stop-updates-installing-automatically-windows-10))
* Configure Local Time Zone to all devices.
* Enable Remote Desktop. ([how to](https://docs.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-allow-access))
* Enable High Performance Settings. ([how to](https://www.howtogeek.com/240840/should-you-use-the-balanced-power-saver-or-high-performance-power-plan-on-windows/))
* Disable USB power management. ([how to](https://www.windowscentral.com/how-prevent-windows-10-turning-usb-devices))
* In order to easily access the NUCs , [Teamviewer](https://www.teamviewer.com/en/) is recommended.

(**edw mpainoun to installation/run toy service kai to port p den kserw**)
## Naming the D-400 Devices
In order to easily represent a device by an unique name instead of serial number, adding and naming every device to the repository is highly recommended. A detailed manual is present [here](https://github.com/VCL3D/VolumetricCapture/wiki/Device-Repository). 


