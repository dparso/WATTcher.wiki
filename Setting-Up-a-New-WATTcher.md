This page details the steps required to go from spare materials to functioning WATTcher.

# What You'll Need
## Primary Materials
* 1 Raspberry Pi Zero
* 1 5V Power Adapter
* 1 32GB SD Card
* 1 Z-Stick*
* 1 USB to MicroUSB converter**
* 1 Black Plastic Case

*If the Z-Stick is not brand new, you must reset it before using it. Failing to do this can result in mismatched sensor IDs in the Z-Wave network and undesired behaviour from the Z-Stick (such as reporting ghost values from sensors it used to be connected to).

**Note that this converter must be able to properly transfer power from the Pi to the Z-Stick. You can test this by plugging in the Z-Stick to the Pi and seeing if the Pi reboots. You can then run `$ls /dev/ttyACM*` and see if `/dev/ttyACM0` or `/dev/ttyACM1` are present. If not, the converter won't work. I recommend sticking with the one that the WATTchers currently use. You can find them [here](https://www.amazon.com/gp/product/B01HYJLZH6/ref=oh_aui_detailpage_o07_s00?ie=UTF8&psc=1), or by name: _LoveRPi MicroUSB to USB 4 Port Black OTG Hub for Raspberry Pi Zero_.

## Secondary Materials
* A machine which has: access to a working copy of the current SD card image; an SD card slot. You must be able to run commands as root on this machine.
* Access to one of [these](Managing-Pi-&-SD-Card#connecting-to-a-pi) methods of editing the SD card
* A drill, or other way of putting a hole in the plastic case
* Screws for the plastic case
* A screwdriver for these screws
* Tape, pen, and paper for labeling WATTcher and sensor

# Setup Steps
1. Connect the target SD card (does not have to be new, but does have to be formatted as FAT32) to your machine, and follow [these](Managing-Pi-&-SD-Card#writing-an-sd-card-image) steps to write the current WATTcher image onto it.
2. Drill a hole in the plastic case big enough to fit the head of the power adapter. See existing WATTchers for a size estimate. Be careful.
3. Link the Z-Stick and sensor. Make sure both are reset. You can reset the Z-Stick manually by pressing a pen/pencil tip into the small opening on the underside of the Z-Stick for 20+ seconds (read the instructions that come in the Z-Stick case for specifics). You can reset the sensor by plugging it in, and holding the top button for 20+ seconds, until it blinks solidly. Note that if you hold it down and it simply flashes for a few seconds, it's already reset. Once both are reset, plug the sensor in, tap the Z-Stick front button so that it blinks blue slowly, then triple-tap the sensor's button. The Z-Stick should flash blue quickly. Again, see the Z-Stick instructions paper for this.
4. On the new SD card, edit `/etc/id_number` to be the number of the new WATTcher. Make sure that `/home/pi/Desktop/python-openzwave/meter-read/data.txt` is empty to avoid accidentally uploading duplicate entries (in fact, you should make sure it's empty on the version you're copying to avoid this altogether).
5. Decide whether your new WATTcher will start in Client Mode or Host Mode. Choose the former if the WATTcher will be deployed to Bowdoin's campus and will _not_ need any new network information. Choose Host Mode otherwise. Run `$sudo /bin/bash /var/www/html/clientmode.sh` (or `hostmode.sh`) to change modes.
6. Assemble the parts. 

     6a. Put the SD card into the Raspberry Pi

     6b. Insert the Z-Stick into the USB hub

     6c. Connect the USB hub to the Raspberry Pi

     6d. Weave the power converter through the hole in the plastic case, then plug it into the Raspberry Pi (**important**: make sure that the power cord goes into the slot marked "Power", and the USB goes into the slot marked "USB". They're right next to each other, but don't swap them).
     6e. Fit everything into the plastic case. Open up an existing WATTcher to see how they fit together. Close and screw shut the plastic case.
7. Label the WATTcher "X" and the sensor "X.2", assuming the sensor is the only one you connected. X is the lowest unused ID number for a new WATTcher.
8. Done! If your WATTcher is in Client Mode, it'll start uploading data from the connected sensor right away. Otherwise, you can bring it to wherever you like and go through the setup phase to put it into Client Mode.