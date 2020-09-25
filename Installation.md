Installation
============

Tested on Ubuntu 18.04. Some dependencies (like OpenVINO) do not yet support Ubuntu 20.04, causing various non-trivial issues at installation time.

Dependencies
------------

- OpenVINO:

Tested with OpenVINO 2020.4, on Ubuntu 20.04

Follow the steps [here](https://docs.openvinotoolkit.org/2020.4/openvino_docs_install_guides_installing_openvino_linux.html)


Sensors
-------

The ROS4HRI pipeline does not require any specific imaging sensor; it actually only a monocular RGB source of image. The Azure Kinect has been found to perform particularly well, and the ROS driver is officially supported by Microsoft.

### Azure Kinect installation


- install the [Azure Kinect SDK debian packages](https://github.com/microsoft/Azure-Kinect-Sensor-SDK/blob/develop/docs/usage.md#debian-package)
- the [ROS driver](https://github.com/microsoft/Azure_Kinect_ROS_Driver) can then be easily installed, as a regular ROS package.