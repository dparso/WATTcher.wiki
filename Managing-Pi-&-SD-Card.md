# Connecting to a Pi
There are four main ways you can edit files on a Pi. Each is detailed below.

## Manual Connection
This is the most convenient way to connect. The process is as follows:
1. (Optional) Move the SD card to a Raspberry Pi 3. This will boot faster and perform better overall, and you can just move it back when you're done.
2. Connect an HDMI cable to the Pi. If you're using the Raspberry Pi Zero, you'll need to use the HDMI to Mini HDMI converter that comes in the Pi starter kits.
3. Find the right input on your screen. Note that, unfortunately, there is no way of connecting the HDMI of the Pi to a Mac, as there's no conversion to DisplayPort that works. I found most success with the TV in Searles 116, but any TV (or even projector screen in a classroom) would work.
4. Connect a keyboard to the USB of the Pi. Again, if using the Zero, you'll need to use the USB to Micro USB converter that comes in the starter kit.
5. Explore! You should get the full Raspbian OS, which is Linux-based, so you'll have full control over the filesystem.


## SSH
Another easy way of directly editing a Pi. The Pi in question will need to be in Host Mode (or you'll need to know its IP address if in Client Mode). Connect to the Pi's network, then go to any terminal and run `$ssh pi@raspberrypi.local`. The password is `SUMMERPI`. From here, you can use the terminal to change whatever you want; you can use `sudo` as needed. The only limitation is that there's no editor, so you'll need to get comfortable with Vim, Emacs, nano, etc.

## SD Card Edit
This is only available if you have access to a Linux machine. You can take the SD card out of the Pi and use the MicroSD converter (there should be lots of these floating around, as they come with the MicroSD cards) and insert it into the SD port of a computer. You'll see the partitions boot, root, and SETTINGS. The entire filesystem is contained in the root folder. Note that you will _not_ be able to find these files on a Mac. I use Parallels for a Ubuntu OS, and edit the files there. This lets you do on your own computer essentially what you could do in the Manual Connection option.

## Command Push
This is the clunkiest way to edit a single Pi, but by far the easiest way to push changes to all the Pi's out there. I recommend using one of the above methods to make and test changes to a file, then push the entire file using the command functionality. Here's a full example of doing this. Let's say I've made changes to the file [checknetwork.sh](/wiki/Raspberry-Pi-Files#checknetworksh).