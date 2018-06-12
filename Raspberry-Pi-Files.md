A note on network configuration: the Pi is very customizable. There are thousands of options and configurations, especially when it comes to network configuration. There are several files that are key to maintaining proper network behaviour. These are:
`/usr/local/bin/hostapdstart`, `/etc/network/interfaces`, `/etc/hostapd.conf`, and `/etc/dnsmasq.conf`. These all work together in a very fragile manner to get the desired network behaviour like allowing connections in Host Mode and then being able to connect to external networks in Client Mode. The precise configuration of these files is exactly what stops me from being able to easily switch modes without a reboot. A lot of work goes on behind the scenes in a reboot that make things work after an rc.local file switch that I’m not able to replicate without rebooting. The point is, changing any of these files can have drastic effects on the cooperation of all of them, and ruin the network configuration of the Pi. Modify them at your own risk. You have been warned.

Directory:

WRITE DIRECTORY





# /var/www/html/
This is the center of operation of Pi files. The only files that really need to be in this directory are those relating to its Apache webpage, like `index.php`. The rest are important files kept here for the sake of consolidation.

## addNode.sh
This is just a short intermediate script that runs the [addDevice](#adddevice) script with the given argument. The argument is the name of the device, which is no longer relevant (since labels are given on the website).

## clientFlag.txt
This file simply serves as a flag to indicate whether the Pi is in Client or Host Mode. It’s used in scripts like [readdata.sh](#readdatash) and [fastCheck.sh](#fastchecksh) to only execute certain functions in client mode (for example, data uploading can’t happen in Host Mode).

## clientmode.sh
One of the two mode-switching scripts. Effectively, the only thing distinguishing which mode the Pi is in is which version of [/etc/rc.local](#rclocal) it’s running (whether or not `hostapd` is started). `clientmode.sh` first writes an entry to the [wpa_supplicant.conf](#wpa_supplicantwpa_supplicantconf) file, if applicable, then overwrites the current version of `rc.local`, creates the file [clientFlag.txt](#clientflagtxt), saves the current `wpa_supplicant.conf`, and reboots the Pi. We’d love to be able to do this without rebooting, as the Raspberry Pi Zero has a long reboot (30 seconds - 1 minute).

## command_num.txt
This file holds a single number that represents the number of the latest command it executed. Any command with equal or lower number will not be executed.

## command.php
This script gets the contents of the server’s [command.txt](../wiki#wattcher-control), and parses it line by line for viable commands. It executes a command if and only if its number is greater than the contents of `command_num.txt`, and the target is either the Pi’s ID number (defined in [id_number.txt](#id_numbertxt)) or *. It then executes the command immediately, and updates `command_num.txt` to the number of that command. These commands are all executed as root to ensure we have full control.

## connect.php
Sends data to server sockets. Reads file line by line, uploading each individually to the socket at port 8089 of turing.bowdoin.edu. It then wipes the file.

## content.txt
An old file that implements file updating in a different way. It `curl`’s predefined files and overwrites the local copy. Obsolete given the creation of `copy_file.sh` and the command protocol.

## copy_file.sh
A short but important script that overwrites a local copy of a file (the second argument) with a file in `turing.bowdoin.edu/~dparsons/software/` (the filename, minus the path, is the first argument). This is the file used for pushing a change to a file.

## fastCheck.sh
This script implements a faster version of the cron task of executing [command.php](#commandphp). It executes the script every 3 seconds for 1 hour. We do this for reactivity when the Pi is first being setup. Otherwise, we have to wait a minute for a response.

## fastUpload.sh
Similarly to above, this script provides a faster execution of the [senddata.sh](#senddatash) file than cron can provide. Useful for live demonstrations.

## hostmode.sh
The second mode-switching script. Deletes [clientFlag.txt](#clientflagtxt), swaps the [rc.local](#rclocal) versions, swaps [wpa_supplicant.conf](#wpa_supplicantwpa_supplicantconf) versions (only if the current version has an entry, defined as having file length greater than 4), and reboots. Again, it would be nice to be able to handle this without rebooting.

## index.php
Defines the Pi’s Apache setup page. Responsible mainly for retrieving Wi-Fi credentials. This is handled by running [welcome_get.php](#welcome_getphp) on form submission. Also important is adding a sensor, though we’ll be sending out WATTchers with one sensor configured, and hopefully we can figure out how to add more from the website rather than requiring the Pi to go back into Host Mode. For now, though, it handles this asynchronously by executing [addNode.sh](#addnodesh) in the background, then continually checking the contents of [status.txt](#statustxt) for whether the Z-Stick is ready to receive a connection.

## php_root
Part of a scheme to reboot the Pi from the Apache page. See [welcome_get.php](#welcome_getphp).

## readdata.sh
Executes the script that handles actual data reading. It includes a `sleep` call because it’s run directly on boot, before certain Pi functions have started up. It doesn’t work if run right away, so instead it waits a while. Pretty hacky, and hence open to revision.

## senddata.sh
Passes on an argument to [connect.php](#connectphp). Not necessary these days, but it used to perform more functions.

## status.txt
Contains the output of [/home/pi/Desktop/python-openzwave/meter-read/addDevice](#adddevice). “R” specifies “ready to add”, “F” specifies “failed”, and “D” specifies “done adding”. 

## welcome_get.php
Feel free to clean up this file. Sorry about all those dead lines. Really all this file does is reboot the Pi. The trouble is, running [clientmode.sh](#clientmodesh) changes [rc.local](#rclocal) and other protected files, so one must be root, and the user apache is _not_ root. Thus begins the over-complicated workaround involving `wrapper.c`, whose compiled executable is named `php_root`.

## wrapper.c
Uses the Unix method `setuid(0)` to allow `clientmode.sh` to run as root instead of apache (or www-data, whichever it is). The rest of this file is simply getting the command-line arguments and passing them to `clientmode.sh`. See `/var/www/html/README` for more information, and how to recompile wrapper.c.

# /home/pi/Desktop/python-openzwave/meter-read/
This folder contains files that need access to the OpenZWave library and work directly with the Z-Stick.

## addDevice
This is a wrapper script for the Python file `addNode.py`. It reads output from that file, updating [/var/www/html/status.txt](#statustxt) when it reads particular lines like “ADD_NODE_STATUS_PROTOCOL_DONE”, which indicates that a new sensor has been successfully connected, and `status.txt` reads “D”.

## addNode.py
Sets the Z-Stick to pairing mode. There’s a lot in these Python files, but only a few sections of interest. Most of this comes from OpenZWave’s example Python scripts. Lines 52-63 handle the file’s command-line arguments, which are useful. Finally, line 122 actually tells the Z-Stick (accessed as the controller of the current network) to enter pairing mode with the `add_node()` method. It sleeps for 10 seconds before shutting down the network. This is the period of time in which a user can triple-tap the button on a new sensor, so you can change that interval here.

## createNode
Old. Used in `/var/www/html/oldAddNode.sh`. Ignore.

## data.txt
Used to store data read from sensors; written by [zwmeter](#zwmeter) and read by [/var/www/html/connect.php](#connectphp). 

## zwmeter
A wrapper script for `zwread.py`. Run by [/var/www/html/readdata.sh](#readdatash). Reads the output of `zwread.py` for data readings. Parses those readings for meter ID, timestamp, and Watt value. It adds these to a line in `data.txt` (line 90). If you want to reformat data entries, this is where to do it.

## zwread.py
More Python. Again, the important part happens later on, once Python has established the network. Line 124 begins the querying of nodes in the network. It repeatedly queries each node and outputs a line in a format that `zwmeter` will recognize. It uses the `get_sensors()` method to read the values from the Monoprice sensor (it has readings like Wattage, Voltage, Current, etc.). The sensor has lots of useful methods that might be useful. You can either print these directly using the line that’s commented out (`pprint(dir(network.nodes[node]))`), or read through the very extensive Python documentation/source files at `/home/pi/Desktop/python-openzwave/src-api/openzwave/`, particularly `node.py`.

# /etc/
This folder contains a few scattered-but-important files.

## checknetwork.sh
This script is intended to be used for recovery in the case of network loss. It works, in the sense that it correctly diagnoses whether the Pi has a connection. All that needs to be done to enable it is uncomment the line in `$sudo crontab -e` that runs this script. Make sure that it doesn’t execute immediately after rebooting, or it’ll run before the connection is ever found.

## checkserial.sh
An old file that stores the serial number of the Pi (or SD card… either way, it’s unique) for identification purposes. We’ve since begun using predefined numbers for identification, but this could still come in handy.

## hostapd/hostapd.conf
Careful changing anything here. This file configures the hostapd service, which handles user connections in Host Mode. These configurations are very precise, and very easy to mess up. You can arbitrarily change the values of `ssid` and `wpa_passphrase`, which are just the network name and password, respectively. I wouldn’t recommend changing anything else unless you really know what you’re doing.

## id_number.txt
This file contains the aforementioned predefined ID number. This is used when uploading data in order to give the right label to a sensor (if the sensor is #3, and the contents of `id_number.txt` is “1”, the data uploaded will have `meter_id=1.3`). This must be set when initializing a new Pi.

## networks/interfaces
Beware. Be very careful doing anything in this file. The precise configuration of everything here took weeks of frustrating work. I would not recommend changing anything unless absolutely necessary, and certainly keep a backup of anything you change. This file dictates which network services are used. In our case, wlan0 and wlan1 are used, and the file [/etc/wpa_supplicant/wpa_supplicant.conf](#wpa_supplicantwpa_supplicantconf) is specified for this service.

## rc.local
This is just a file that gets run on boot (and other times, but that’s not important). Its purpose here is very important: determining which mode the Pi starts in. For this purpose, two variants are stored: `rc.local.client` and `rc.local.host`. The former does nothing, while the latter starts the hostapd daemon that’s responsible for supporting connections to the Apache webpage (note that it’s unclear whether line 21 does anything, but I had some trouble at some point of conflicting interests with supporting the Wi-Fi access point or trying to connect to another network. I solved that more absolutely by just removing entries from `wpa_supplicant.conf` in Host Mode). Be careful what goes into this file, as it is run as root.

## serial.txt
Contains the result of [checkserial.sh](#checkserialsh).

## wpa_files/
Custom directory that contains a template for `wpa_supplicant.conf` for a Bowdoin connection (replace identity and password with new valid entries). During mode switches, the current version of `wpa_supplicant.conf` is stored in `wpa_supplicant.conf.copy`, and a blank copy is written during Host Mode. This prevents the Pi from finding any connections in Host Mode that could disrupt its access point behaviour.

## wpa_supplicant/wpa_supplicant.conf
The lynchpin of the Pi’s network connection. Entries here dictate which networks the Pi will try to connect to. Figuring out the format of various network types can be tricky. See BowdoinSetup for an example of a 2-phase enterprise network. An ordinary WPA entry looks like this (for example, a phone hotspot can be reached like this):

network={
	ssid=“name”
	psk=“pswd”
	key_mgmt=WPA-PSK
}

## zwave.conf
Old file that implemented mapping Z-Wave nodes to names. Should be kept in case things change, but not currently used.

Note: how to reset the command_num Beware renaming: never know what’s using the file