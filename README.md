# SwitchHub

## Motivation ##
This project was specifically created to address a specific issue I had with programming STM32 micro controllers. The built in USB DFU bootloader has a flaw which means it only works with a native USB2.0 connection. USB3.0 connections have too small an interpacket delay which causes failures within the bootloader.

While developing [SimpleTracker](github.com/miket6000/simpletracker) I needed to connect to multiple trackers and easily update the firmware on them. It's possible to jump straight to the DFU bootloader from within code, but not possible to get back to the application code without cycling power. After a while I got bored of plugging/unplugging the USB cable for development and so this hub was born.

## Usage ##
Usage within Linux is fairly straight forward, you can directly use [uhubctl](https://github.com/mvp/uhubctl) or the python wrapper I created for it, portctrl. portctrl allows you to list the usb ports on your device and turn them on/off/toggle if allowed by the hardware.
```
$ portctrl list
$ portctrl on 3-4.1
$ portctrl off 3-4.1
$ portctrl toggle 3-4.2
```
You will need to ensure portctrl is installed in your path, that you have udevctl installed, and if you want to run without root, you will need a udev rule (see the one in the one in this repository as an example) installed in /etc/udev/rules.d/
