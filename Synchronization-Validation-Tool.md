# Synchronization Validation Tool
Validate whether hardware synchronization is working properly.

***
### *What does Synchronization Validation Tool do?*
Synchronization Validation Tool, as its name implies, is a tool to validate the hardware synchronization of our Volumetric Capture system. Hardware synchronization means that every RGBD device in the system is capturing simultaneously, which is a vital requirement in multi-view capturing systems.

### *How does Synchronization Validation Tool work?*
Synchronization Validation Tool works on the assumption that, if all cameras in a system are synchronized, the they ought to capture exactly the same thing. To this end we use a momentary but bright light source (a camera flash), expecting this light to appear simultaneously in all views. Furthermore, inspired by [this](http://cmp.felk.cvut.cz/~smidm/rolling-shutter-camera-synchronization-with-sub-millisecond-accuracy.html) work, we achieve bigger confidence of synchronization validation exploiting the [rolling shutter](https://en.wikipedia.org/wiki/Rolling_shutter) technology, on which [RealSense D415](https://www.intelrealsense.com/depth-camera-d415/) is based and which is our main device for the time. A group of hardware synchronized frame, capture by a rolling shutter-based device looks like this.

<p align="center"> <img src="https://github.com/VCL3D/VolumetricCapture/blob/master/doc/__hw_sync_event.png" width="900" alt="accessibility text"> </p>

Notice that the brightness discontinuity in all frames is at the same position. For further information on this topic please refer to [this work](http://cmp.felk.cvut.cz/~smidm/rolling-shutter-camera-synchronization-with-sub-millisecond-accuracy.html).