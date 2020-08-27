General Notes
-------------

Disable power save on wifi:

From: https://docs.nvidia.com/jetson/l4t/index.html#page/Tegra%2520Linux%2520Driver%2520Package%2520Development%2520Guide%2Fpower_management_nano.html

WiFi Power Management

```
If you face WiFi performance issues, you may try disabling WiFi power management to see if that resolves them. Note that disabling WiFi power management increases power consumption.
Documentation about WiFi configuration options, including power management, including wifi.powersave, is available in the ubuntu.com documentation page Edit Connections.
To disable WiFi power management
1.Open the file /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf.
2.Set the option wifi.powersave to 2. (This option’s default value is 3.)
3.Reboot the device or restart network manager.
```

USB power cycle issue:

When soft rebooting the computer, I notice that both the t265 and canable.io devices have trouble starting.  When hard power cycling the machine it seems to help (``sudo reboot`` and the devices fail to enumerate properly, and ``sudo poweroff`` and they do).  Also, when using a usb hub, I notice the t265 can't be connected to.

There are a few issues referring to a race condition in the bootloader for the t265 and USB hubs.
https://github.com/IntelRealSense/librealsense/issues/5527
https://github.com/IntelRealSense/librealsense/issues/6695
https://github.com/IntelRealSense/librealsense/issues/4681

Apparently work around can be accomplished with uhubctl, basically tell the USB to power off and then on, in some magic sequence to get the devices to properly enumerate...  I haven't gotten this to work consistently yet...
https://github.com/mvp/uhubctl

The issue I see when attaching the t265 to a usb hub.
```
 rs-enumerate-devices 
 30/07 16:58:39,496 ERROR [547696295952] (tm-boot.h:39) Error booting T265
```

A partial work around without a hub is here: https://github.com/IntelRealSense/librealsense/issues/4681#issuecomment-666959230
Basically plug into port other than 1 and cycle the power with : ``./uhubctl -l 1-2 -p 1 -a cycle``.

From intel's spec sheet (https://dev.intelrealsense.com/docs/tracking-camera-t265-datasheet)

```
1. If T261/T265 is being connected to host system via USB hub, keep in mind that T261/T265 will enter into USB
enumeration protocol as soon as 5V has been provided on VBUS pin. USB protocol is handled by the Movidius MA215x
device. Make sure USB hub is connected and enumerated to host system prior to power being supplied to T261/T265.
````

Headless Bringup
----------------

Follow guide here:

1. https://www.jetsonhacks.com/2019/08/21/jetson-nano-headless-setup/
  - macosx alternative guide: https://desertbot.io/blog/jetson-nano-headless-wifi-setup

Attach usb and boot nano, then login using screen.  You may have to do this as sudo:

```
sudo screen /dev/ttyACM0 115200
```
Follow steps.
If using the macOS guide above, there is no need to create a swap file so skip step 17.  
The fan is always on in our current setup, so no need for step 18 either.  

Connect to wifi
-----------------
Connect ethernet to router or something that provides DNS, then follow this guide to assoicate with your wifi network:

https://desertbot.io/blog/how-to-add-a-dual-wifi-bluetooth-card-to-a-jetson-nano-intel-8265

Basically:

```bash
sudo nmcli dev wifi connect <wifi SSID> password <PASSWORD> ifname wlan0
```

Clone repository
----------------
```
cd ~/
git clone --recursive https://github.com/farm-ng/tractor
```

Canbus
------
Configure vescs with the vesc-tool:
- app settings -> general -> right motor is vesc id 7
- app settings -> general -> left motor is vesc id 9 (with power switch)
- app settings -> general -> Set Can Status Message Mode CAN_STATUS_1_2_3_4_5 
- app settings -> general -> Ensure can baud rate is 500K
- app settings -> general -> Can status rate 50hz
- Click write app configuration

Bring up canable iface:
```
- cd ~/tractor/app/tractor/driver
- sudo ./bringup_can.sh
```

To monitor status : 
```
- watch ip -details -statistics link show can0
- candump can0
```

Install system dependencies:
```
cd ~/tractor/
./bootstrap.sh
```

Enable bluetooth controller:

```bash
sudo systemctl enable bluetooth
sudo systemctl start bluetooth
```

Pair Bluetooth controller
-------------------------
```bash
sudo bluetoothctl
```

In the terminal it brings up:
```
scan on
```

Press the share button + ps4 button until the controller strobes, it takes few seconds.
When the addr appears as something like "wireless controller":

If the bellow steps fail, enter pairing mode as above and complete the task quickly.
```
pair <ADDR of controller>
connect <ADDR>
trust <ADDR>
```
Subsequent connections may be made simply by pressing the ps4 button while it is near computer.
Type 'quit' to exit bluetoothctl 

Test joystick
-------------
```bash
cd ~/tractor
. setup.bash
python -m farm_ng.joystick
```
You should see value streaming in terminal when buttons or joysticks are actuated on the controller.


Test motors controllers (lift wheels off ground)
------------------------------------------------

First add user to docker group:

```
sudo usermod -aG docker farmer
```
Log out and then back in for it to take effect.

Then build protobuf files:

```bash
cd ~/tractor
make
```

Then run motor api smoke tester.
```bash
cd ~/tractor
. setup.bash
python -m farm_ng.motor
```

Test cameras
------------
Enumerate cameras:
```bash
rs-enumerate-devices
```

If you get the following error, its caused from the devices being plugged in during the udev rules update.  Re-plug the cameras and try again.
```
farmer@tractor0003:~/tractor$ rs-enumerate-devices 
 17/08 18:15:01,415 ERROR [548006784144] (handle-libusb.h:51) failed to open usb interface: 0, error: RS2_USB_STATUS_ACCESS
 17/08 18:15:01,415 ERROR [548006784144] (tm-boot.h:42) Failed to open T265 zero interface
```

Ensure the cameras are plugged directly into one of these three USB ports on the nano, and not a USB hub of any kind.  This is due to the race condition of the bootloader, see https://github.com/IntelRealSense/librealsense/issues/4681
![](https://user-images.githubusercontent.com/153678/89007879-79f5ea00-d2be-11ea-8b8d-31f34be27269.jpg)

Test cameras are sending pose.
```bash
rs-pose
```

Note remove the blue tape from factory off the lens on the t265 or it won't stream.

Build Repo
```bash
cd ~/tractor/
mkdir build
cd build
cmake ..
make
```

Preview Camera Stream

** This command will only work for those doing the bringup on Ubuntu for now **  
```
cpp/farm_ng/farm-ng-tracking_camera
```







