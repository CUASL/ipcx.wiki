# Installation
IPCx is a library based on ROS, so to use our library you must install ROS. We developed IPCx on Windows 10 and WSL Ubuntu 20.04 LTS.
You can see how to install WSL at [https://www.windowscentral.com/install-windows-subsystem-linux-windows-10](https://www.windowscentral.com/install-windows-subsystem-linux-windows-10).
In this document, we will show you how to install ROS on WSL and how to add our library to your project.

**Requirement before install:** 

software|version
----------- | -------------
WSL |Ubuntu 20.04 LTS
Python | Python 3
Matlab| 2020a

* For ROS on matlab (ROS Toolbox) install : [https://www.mathworks.com/help/ros/ug/install-robotics-system-toolbox-support-packages.html](https://www.mathworks.com/help/ros/ug/install-robotics-system-toolbox-support-packages.html)

## ROS on WSL installation
In this tutorial, We will show you how to install ROS on WSL Ubuntu 20.04 LTS.

step 1 open WSL
step 2 run following command

**Setup your sources.list**
Setup your computer to accept software from packages.ros.org.
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```