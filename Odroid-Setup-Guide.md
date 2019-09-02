# Flashing a new image

Only Linux/ubuntu kernel 4.14 works with Realsense SDK (VIO solution at the time of documentation). Also, all software setup is known to work with Ubuntu 16.04. The software doesn't require more than 10 GB of space. To be safe install on a 32GB SD card.
- Follow this [link](https://wiki.odroid.com/odroid-xu4/os_images/linux/ubuntu_4.14/ubuntu_4.14#ubuntu_16043_20171212) to download the image. [ubuntu-16.04.3-4.14-mate-odroid-xu4-20171212.img.xz](https://odroid.in/ubuntu_16.04lts/ubuntu-16.04.3-4.14-mate-odroid-xu4-20171212.img.xz)
- Get a micro SD card and insert into your PC. Download [Etcher software](https://www.balena.io/etcher/) to burn the image to the SD card.
- Press **Select Image** and browse to downloaded img.xz file to import the OS image. Press **Select Drive** and choose the inserted SD card on which the OS is to be flashed. Press **Flash** to complete flashing process. (IMAGE NEEDED)
- Insert the SD card onto Odroid and flip the boot switch on the right side of the SD card slot to **uSD** position. (IMAGE NEEDED)
- Power on Odroid.
- Connect Wifi adapter, Monitor through HDMI and other peripherals like keyboard and mouse (mostly need for initial setup only).
- Default password is: **odroid** (and should not be changed). Connect to Lab's wifi network and note down the IP. The IP is dynamic but should remain the same if always connected to the same network. IP is required for SSH (explained later) so rest of the setup can be done without monitor and keyboard/mouse.

# [SSH](https://www.ssh.com/ssh/command/) into the odroid

The odroid could be accessed through the terminal using another computer connected to the same network. 
- To enable ssh service on your own computer, in Ubuntu open terminal and enter the following command (enter password when prompted)
```
sudo apt-get install openssh-server
```
- Now to connect to odroid, power it on (and wait a few seconds) and make sure your computer is on the same network as the odroid. Open your terminal and type the following command
```
ssh odroid@<odroid's IP>
```
- Enter odroid's password (**odroid**) and now you will have access to the odroid via terminal.

# Setting up software

## [ROS (Kinetic)](http://wiki.ros.org/kinetic/Installation/Ubuntu)

The installation steps in the link above work properly. They are repeated again here.
- Once you have access to the odroid (via SSH or directly using a monitor), type in the following commands in order
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```
```
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
```
```
sudo apt-get update
```
```
sudo apt-get install ros-kinetic-desktop-full
```
```
sudo rosdep init
rosdep update
```
```
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
```
```


