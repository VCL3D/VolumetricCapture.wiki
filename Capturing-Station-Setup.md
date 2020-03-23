Here you can find instructions regarding Hardware setup, and the assembly of the capturing station.

_While the following instructions refer to the Intel Realsense D415 sensors,_ ***the same instructions apply using Kinect Azure sensor.***

Parts List
===========

To assemble the Capturing Station you will need:
* 4 x Intel [Realsense D415 sensors](https://click.intel.com/intelr-realsensetm-depth-camera-d415.html).
* 4 x Intel NUC7i5BNH min PCs:
    * with a Solid State Drive (SSD).
    * 8GB RAM (or more).
    * Windows 10 Pro.
* 4 x Standard Camera Complete Tripod Units with max height of at least 1.6m.
* 4 x vesa 75/100 bracket mounts, [e.g.](https://cpc.farnell.com/pro-signal/psg02632b/bracket-pole-mount-vesa75-100/dp/ST02464)
* 1 x non-blocking Network Switch with at least 1/1GBps bandwidth.
* 1 x Workstation PC:
    * CPU: Intel i7 7700 (or better).
    * RAM: 16GB (or more).
    * GPU: NVIDIA Geforce 1070 (or better).
    * Windows 10 Pro
    * Software Dependencies:
        * [RabbitMQ broker](https://www.rabbitmq.com/)
        * [Erlang Programming Language](https://www.erlang.org/)
        * [NVIDIA CUDA Toolkit 8.0](https://developer.nvidia.com/cuda-80-ga2-download-archive)

Capturing Station Assembly
===========================
* First of all, place each Intel Realsense Device to its corresponding tripod (just like a digital camera), by screwing the Device on the tripod's base.

![]( https://raw.githubusercontent.com/VCL3D/VolumetricCapture/master/doc/RealSense2Tripod.jpg )

* Intel NUCs include a vesa 75/100 base mount. You should screw the vesa mount on the Bracket Mount. In order to do this you will need 4 nuts of the same diameter as the screws (you can use the screws that come with the NUCs), so you can lock the vesa mount on the Bracket Mount (red). Then mount the Bracket Mount on the tripod's main column with the help of the allen screws that come with the bracket mount. Finally, place the NUC on the vesa mount with the help of the longer screws (included in the NUC package),and then slide the NUC on the screw channels (yellow).

![](https://raw.githubusercontent.com/VCL3D/VolumetricCapture/master/doc/BracketMounts2Tripod.jpg)

* Next, connect each Realsense Device with its corresponding NUC, via the USB 3.0 cable, which is provided with the RealSense sensors.

![](https://raw.githubusercontent.com/VCL3D/VolumetricCapture/master/doc/RealSense2NUC.jpg)

* Then, connect each NUC to the Network Switch, with network (CAT5e) cables.

![](https://raw.githubusercontent.com/VCL3D/VolumetricCapture/master/doc/NUC2Switch.jpg)

* Repeat the steps above for any additional Realsense device.

* Finally, connect the Network Switch and the Workstation - PC with another network cable.

![](https://raw.githubusercontent.com/VCL3D/VolumetricCapture/master/doc/Switch2Work.jpg)

The Capturing Station's setup is complete.
(**Note**: __The parts for assembling the Hardware Syncing Cables are [here](https://github.com/VCL3D/VolumetricCapture/wiki/Synchronization-Cables).__)