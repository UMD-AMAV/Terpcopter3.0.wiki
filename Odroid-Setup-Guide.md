# Flashing a new image

Only Linux/ubuntu kernel 4.14 works with Realsense SDK (VIO solution at the time of documentation). Also, all software setup is known to work with Ubuntu 16.04. The software doesn't require more than 10 GB of space. To be safe install on a 32GB SD card.
- Follow this [link](https://wiki.odroid.com/odroid-xu4/os_images/linux/ubuntu_4.14/ubuntu_4.14#ubuntu_16043_20171212) to download the image. [ubuntu-16.04.3-4.14-mate-odroid-xu4-20171212.img.xz](https://odroid.in/ubuntu_16.04lts/ubuntu-16.04.3-4.14-mate-odroid-xu4-20171212.img.xz)
- Get a micro SD card and insert into your PC. Download [Etcher software](https://www.balena.io/etcher/) to burn the image to the SD card.
- Press **Select Image** and browse to downloaded img.xz file to import the OS image. Press **Select Drive** and choose the inserted SD card on which the OS is to be flashed. Press **Flash** to complete flashing process. (IMAGE NEEDED)
- Insert the SD card onto Odroid and flip the boot switch on the right side of the SD card slot to **uSD** position. (IMAGE NEEDED)
- Power on Odroid.
- Connect Wifi adapter, Monitor through HDMI and other peripherals like keyboard and mouse (mostly need for initial setup only).
- Default password is: **odroid** (and should not be changed). Connect to Lab's wifi network and note down the IP. The IP is dynamic but should remain the same if always connected to the same network. IP is required for SSH (explained later) so rest of the setup can be done without monitor and keyboard/mouse.

# Setting up software

