

# Device Access for mchose Web Driver under Linux

## Overview of udev Rules

udev rules are Linux settings that control how devices, like keyboards or USB drives, are managed when connected. They define permissions and actions, ensuring only authorized users can access specific hardware.

## udev Rules for mchose g3 mouse
you can check your current mouse idVendor by typing `lsusb` with format <vendor id>:<product id>

To configure the mchose g3 mouse, create a file named `99-mouse-mchose.rules` in the `/etc/udev/rules.d/` directory with the following content:

```
# mchose udev rule

SUBSYSTEM=="hidraw", ATTRS{idVendor}=="3837", TAG+="uaccess"
SUBSYSTEM=="usb", ATTRS{idVendor}=="3837", TAG+="uaccess"

```

This must be done with root access since the `/etc/udev/` folder is write protected. The number in the `99-mouse-mchose.rules` decides the order of precedence of execution. So rules that are supposed to executed earlier will be named with a number less than 99. 



## Applying the udev rule

To apply the udev rule you can either : 

- Restart your PC
- Run a command to reload the udev rules


If you do not want to restart your PC for whatever reason then running this command will reload the rules. 

`` 
sudo udevadm control --reload-rules && sudo udevadm trigger
``
