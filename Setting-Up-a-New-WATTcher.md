This page details the steps required to go from spare materials to functioning WATTcher.

# What You'll Need
## Materials
* 1 Raspberry Pi Zero
* 1 5V Power Adapter
* 1 32GB SD Card
* 1 Z-Stick
* 1 USB to MicroUSB converter*
* 1 Black plastic case








*Note that this converter must be able to properly transfer power from the Pi to the Z-Stick. You can test this by plugging in the Z-Stick to the Pi and seeing if the Pi reboots. You can then run `$ls /dev/ttyACM*` and see if `/dev/ttyACM0` or `/dev/ttyACM1` are present. If not, the converter won't work. I recommend sticking with the one that the WATTchers currently use. You can find them [here](https://www.amazon.com/gp/product/B01HYJLZH6/ref=oh_aui_detailpage_o07_s00?ie=UTF8&psc=1), or by name: _LoveRPi MicroUSB to USB 4 Port Black OTG Hub for Raspberry Pi Zero_.