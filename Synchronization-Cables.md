# Kinect Azure Hardware Synchronization Cables
### Parts List
 * N x 3.5-mm audio cable for N - 1 Kinect Azure Sensors.
 * Headphone Splitter (Optionally, if star configuration is used)

### Instructions
The cables should be less than 10 meters long and can be stereo or mono.
You can choose one of the following configuration for you multi-view setup.

<img alt="Daisy-chain" align="center" src="https://docs.microsoft.com/en-us/azure/kinect-dk/media/multicam-sync-daisychain.png" width="45%"/>
<img alt="Star" align="center" src="https://docs.microsoft.com/en-us/azure/kinect-dk/media/multicam-sync-star.png" width="45%" />

For more information regarding the Kinect Azure Hardware Synchronization Cables consider visiting [Microsoft Docs Site](https://docs.microsoft.com/en-us/azure/kinect-dk/multi-camera-sync). The images for the aforementioned configurations were taken by the same link.

# IntelRealSense D415 Hardware Synchronization Cables
Here you can find information about the parts needed to assemble the synchronization cables for the Intel RealSense sensors, and instructions on how to assemble them.

### Parts List
===========
* 3-core shielded cable - 30m (meters). [Recommendation](https://export.farnell.com/belden/76103ws-008100/shld-flex-cable-3cond-26awg-100ft/dp/2800260)
* 4 x [JST SH Connectors](https://export.farnell.com/jst-japan-solderless-terminals/shr-09v-s-b/connector-housing-9way/dp/1679115?st=JST%20SH)
* 12 x [JST SH Crimp pins](https://export.farnell.com/jst-japan-solderless-terminals/ssh-003t-p0-2/contact-socket-32-28awg-crimp/dp/2479942?st=JST%20SH) (You should get a lot more (like 100), because they are really small and break easily if you are not really careful when assembling the connectors - plus they are really cheap -)
* 4 x 20K Resistors and 22nF Capacitors (Again, you should get a lot more; it is easy to make mistakes)
* 1 x [PA-09 Crimping Tool](https://www.amazon.com/Engineer-PA-09-Micro-Connector-Crimpers/dp/B002AVVO7K)

### Instructions

Firstly the pins that need to be connected are pins 1, 5, and 9. 

Pin #1 is the ground pin.

Pin #5 is the synchronization signal pin

Pin #9 is the General Purpose Input/Output (GPIO) pin

* The schematic for the RC-filters is described in Intel's [white paper](https://realsense.intel.com/wp-content/uploads/sites/63/Intel_RealSense_Multi-camera_Webinar.pdf). 

*In order to avoid ESD events (electro-static discharge events)* a simple passive low-pass RC filter is needed.

A simple breadboard illustration is presented bellow:

![](https://github.com/VCL3D/VolumetricCapture/blob/master/doc/bread.png)

Cable length between each sensor should be about 5m long.

![](https://github.com/VCL3D/VolumetricCapture/blob/master/doc/cables2.png)

### Assembly Video (on Youtube)

[Assembly Video](https://youtu.be/E3PzERRZgHU)