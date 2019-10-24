# Synchronization Validation Tool
Validate whether hardware synchronization is working properly.

***
### *When to use Synchronization Validation Tool?*
Whenever a recording session is required with the requirement of hardware synchronization of the RGBD devices. It is suggested to use the Synchronization Validation Tool before every recording session. 

### *What does Synchronization Validation Tool do?*
Synchronization Validation Tool, as its name implies, is a tool to validate the hardware synchronization of our Volumetric Capture system. Hardware synchronization means that every RGBD device in the system is capturing simultaneously, which is a vital requirement in multi-view capturing systems.

### *How does Synchronization Validation Tool work?*
Synchronization Validation Tool works on the assumption that, if all cameras in a system are synchronized, the they ought to capture exactly the same thing. To this end we use a momentary but bright light source (a camera flash), expecting this light to appear simultaneously in all views. Furthermore, inspired by [this work](http://cmp.felk.cvut.cz/~smidm/rolling-shutter-camera-synchronization-with-sub-millisecond-accuracy.html), we achieve bigger confidence of synchronization validation exploiting the [rolling shutter](https://en.wikipedia.org/wiki/Rolling_shutter) technology, on which [RealSense D415](https://www.intelrealsense.com/depth-camera-d415/) is based and which is our main device for the time. A group of hardware synchronized frame, capture by a rolling shutter-based device looks like this.
<p align="center"> <img src="https://github.com/VCL3D/VolumetricCapture/blob/master/doc/__hw_sync_event.png" width="900" alt="accessibility text"> </p>

Notice that the brightness discontinuity in all frames is at the same position. For further information on this topic please refer to [this work](http://cmp.felk.cvut.cz/~smidm/rolling-shutter-camera-synchronization-with-sub-millisecond-accuracy.html).

### *How to use Synchronization Validation Tool?*
In order to use Synchronization Validation Tool, some very concrete steps must be followed. Firstly, the Volumetric Capture end must be set as follows:
* Connect all devices and interconnect them with the [hardware sync cable]()
* Choose a Master device for hardware synchronization (see more details [here]())
* Choose a stream that has RGBIR as its color stream
* Connect the devices
* Synchronize the remote nodes
* Start the synchronization process
* Start publishing synchronized frames 

<p align="center"> <img src="https://github.com/VCL3D/VolumetricCapture/blob/master/doc/__hw_synch_volumetric.gif" width="900" alt="accessibility text"> </p>

Once the above steps have been successfully done, it is time to use the Synchronization Validation Tool. Upon running the executable, a login-like window will show up, where the broker information must be inserted.
<p align="center"> <img src="https://github.com/VCL3D/VolumetricCapture/blob/master/doc/__hw_sync_login.png" width="500" alt="accessibility text"> </p>

Once connected to the broker, grouped frames should appear in the application window. Next step is to adjust the MAD factor as described at the troubleshooting window in the software. When the appropriate MAD factor is selected, user can use a flash (or something with similar behavior to produce momentary bright light), preferably towards the center of the capturing station. Once flash event is detected, another windows will appear that stores the grouped frames that contain a flash event. Examination of these frames by the user, to determine whether hardware synchronization is working (as explained in the <b><i>"How does Synchronization Validation Tool work?"</i></b> section.

<p align="center"> <img src="https://github.com/VCL3D/VolumetricCapture/blob/master/doc/__hw_synch_tool.gif" width="900" alt="accessibility text"> </p>
 

