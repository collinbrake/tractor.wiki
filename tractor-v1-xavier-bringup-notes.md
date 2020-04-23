Steps for manual configuration, TODO(ethan.rublee) write some automation for this.
# socketcan and canbus

Added 1 can transceiver to can0, and updated the gpio pins according to this (https://elinux.org/Jetson/AGX_Xavier_CAN#Update_Pinmux)  I reflashed the device. DO THIS FIRST or else all things will be wiped out.

Make the canbus come up at boot, following this model: https://medium.com/@ramin.nabati/enabling-can-on-nvidia-jetson-xavier-developer-kit-aaaa3c4d99c9

Add an ``/enable_CAN.sh`` script to the root of the xavier
```bash
#!/bin/bash -ex
# CANBUS modules
modprobe can
modprobe can-raw
modprobe mttcan

ip link set can0 type can bitrate 1000000 berr-reporting off one-shot off restart-ms 5
ip link set can0 up
```
Notice here I have the ``restart-ms 5``, there is something wrong with the first canbus (4/2020) I've setup, as the bus error rate is extremely high, it restarts the bus every minute or so. Need to fix.  This workaround makes the bus communication with the VESC controllers work, but not a long term solution.

Added an ``/etc/rc.local`` so that the enable_CAN comes up on boot.
```bash
#!/bin/bash
sh /enable_CAN.sh &
exit 0
```

# intel realsense support

As of Dec 2019, its pretty easy to get support for the realsense on the Xavier platform through apt-get, without building kernel modules.

Follow instructions on https://github.com/jetsonhacks/installRealSenseSDK

# xbox one s controller

First disable bluetooth ertm as it messes with xbox one and linux bluetooth.  This is handled in the driver service now (https://github.com/farm-ng/tractor/blob/master/app/tractor/driver/bringup_bluetooth.sh)

Pair over the command line, see this for a guide https://approxeng.github.io/approxeng.input/bluetooth.html

First, enter pairing mode by pressing the share + home button.

Then pair using bluetoothctl to scan, pair, connect and trust the device.
```
bluetoothctl
[bluetooth]# scan on
Discovery started
[CHG] Controller 98:3B:8F:C6:06:23 Discovering: yes
[NEW] Device C8:3F:26:E7:23:D4 Xbox Wireless Controller
[bluetooth]# pair C8:3F:26:E7:23:D4
Attempting to pair with C8:3F:26:E7:23:D4
[CHG] Device C8:3F:26:E7:23:D4 Connected: yes
[CHG] Device C8:3F:26:E7:23:D4 Modalias: usb:v045Ep02E0d0903
[CHG] Device C8:3F:26:E7:23:D4 Modalias: usb:v045Ep02FDd0903
[CHG] Device C8:3F:26:E7:23:D4 UUIDs: 00001124-0000-1000-8000-00805f9b34fb
[CHG] Device C8:3F:26:E7:23:D4 UUIDs: 00001200-0000-1000-8000-00805f9b34fb
[CHG] Device C8:3F:26:E7:23:D4 ServicesResolved: yes
[CHG] Device C8:3F:26:E7:23:D4 Paired: yes
Pairing successful
[CHG] Device C8:3F:26:E7:23:D4 ServicesResolved: no
[CHG] Device C8:3F:26:E7:23:D4 Connected: no
[CHG] Device C8:3F:26:E7:23:D4 RSSI: -76
[bluetooth]# connect C8:3F:26:E7:23:D4
Attempting to connect to C8:3F:26:E7:23:D4
[CHG] Device C8:3F:26:E7:23:D4 Connected: yes
Connection successful
[CHG] Device C8:3F:26:E7:23:D4 ServicesResolved: yes
[Xbox Wireless Controller]# trust C8:3F:26:E7:23:D4
[CHG] Device C8:3F:26:E7:23:D4 Trusted: yes
Changing C8:3F:26:E7:23:D4 trust succeeded
```
TODO Add this sequence to the web browser based configuration tool.

# docker

So that docker will start on boot without first issuing a command like ``docker ps``, and successfully bring up the dockers which are the tractor services run this one time:

```
sudo systemctl enable docker
```