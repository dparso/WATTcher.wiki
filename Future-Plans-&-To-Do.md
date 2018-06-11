This section details some of the ideas and changes to think about going forward. They're listed roughly by order of priority.

Very Important

Switch between Host and Client Mode without rebooting.

Allow adding a sensor to a WATTcher without swapping modes. This means it could be done from the server on the click of a button. This can be implemented currently just by appending a line to `command.txt` for a particular WATTcher to run the [addNode.sh](Raspberry-Pi-Files#addnodesh) file. The trouble with this is that the user would get no feedback about when the WATTcher ran the command (unless To-Do #**EDIT THIS** is implemented), so one could easily miss the window of time to triple-tap the sensor. To-Do #**EDIT THIS** could make this viable.

Connecting to a Pi in Client Mode seems to work if we have its IP address. So, once a Pi has connected, have it tell the server what its IP address is. This can be done via the sockets already in place. Then each message to a socket can have unique identifiers that distinguish what the message will be (e.g., "DATA" or "IP", then the server knows how to interpret the message). With all the IP addresses, the server can directly access a particular Pi whenever it wants. This could be a huge improvement over the Command functionality, but also suffers from a few drawbacks: first, it means that if the Pi isn't available, nothing will happen, whereas the Command file holds commands indefinitely for the Pi to execute whenever it wants. Second, we'll need to keep track of the Pi's IP address, as that could change with network changes. Have the Pi update the server whenever its IP address changes.

Useful

One of the purposes of this data is classifying appliances. Ideally, we'd like to be able to keep track of which data is coming from which types of appliance without guessing at the user's label (if they've given one). So, during the setup phase, have some sort of "appliance class" that a user can choose from that tells us what they're connecting to the sensor. For example, the user might be able to choose from a list "Kitchen Appliance, Television, Lighting, ...", and then they can choose subcategories of Kitchen Appliance like "Toaster, Refrigerator, ...". This is a more concrete way of classifying data than relying on users to provide descriptive labels.

Sanitize user inputs across the board. Some inputs are sanitized, others are not. User input is primarily used in device names from My Devices, and network name and password from WATTcher Apache page.

Keep a log of which WATTchers have executed which commands. This could be as simple as a map from command number to a list of WATTcher IDs that have executed that command. This allows more information and transparency as to how the deployed WATTchers are behaving. Following the IP Address to-do, this would be done via a message to turing that indicates that WATTcher X has executed commands Y, Z, etc.

Optimize SQL table organization. I believe it'd be much more efficient to have a table for each sensor, or even just each WATTcher. Queries are getting slow with 10+ million entries, and would be seriously faster if the only thing the query had to do was go to a particular sensor's table and do an ID cutoff.

Backlog data upon unsuccessful data transmissions. In other words, don't wipe `data.txt` unless the transmission is successful. This is perhaps partially implemented, as turing has received huge batches of data after network startups, but I don't think it's robust.

Would Be Nice

Get a Bowdoin Wi-Fi account for the WATTchers. Avoids having to put personal information on devices distributed across campus & elsewhere.

It seems that the Z-Stick will report zero values when a sensor is turned off, unplugged, or when the Z-Stick is trying to find a dead node (one that it was connected to at some point, but can no longer find; this is one reason to reset a Z-Stick). Verify this and, if so, find a way to avoid dead readings like this.

Upon clicking the "Submit" button in the WATTcher's Apache page, redirect users back to the My Devices page on turing.

Decide whether a password for the WATTcher network is really necessary.

Support different types of Wi-Fi network. For example, if someone wanted to include their own Bowdoin account, they wouldn't be able to, as the Pi currently takes network name and password and inputs them directly into the same WPA2 format. This could be done by predefining some formats and providing a dropdown menu for the user to choose which network type they'll be implementing.

Broaden the functionality of the checknetwork protocol. This is essentially anything that makes the Pi reboot to Host Mode if it suspects something has gone wrong. One way of going about this is what `checknetwork.sh` already does, which is checking network connection. Another way could be to keep track of failed data transmissions to the server, and reboot after a certain number of consecutive failed transmissions.

Support Z-Stick resets. This can be done directly through Python code or indirectly through the ControlPanel folder located at the Pi's `/home/pi/Desktop/ControlPanel/open-zwave-control-panel`. Here, run `$./ozwcp`. Check the output to see which port it's using (usually 8090), then go to raspberrypi.local:8090 to find the control panel. You can reset the controller (Z-Stick) from there.

Customize a WATTcher's network name to match its ID number (i.e., WATTcher 5 broadcasts network "WATTcher5"). Helps distinguish between multiple networks, even though that wouldn't come up often.

Allow `command.txt` to target a list of Pi's, rather than either 1 or all. This isn't incredibly useful, as you could just implement this as several copies of the same command to different Pi's. Small optimization.


If You've Got Time

During the cascade of code in boot, you may notice a line that says something like "dnsmasq FAILED". dnsmasq is an important service that helps configure the network on the Pi, and something I spent a very long time working with. It's somewhat troubling that this line indicates its failure. However, it's clearly working fine. If it ain't broke... still, it may indicate a vulnerability/potential for failure in some special case. If you're experienced in working with Linux network configuration, take a look at the files I warn against [here](Raspberry-Pi-Files).

Allow multiple network entries to the Pi in the setup phase before rebooting.

There are two files `OZW_Log.txt` and `OZW_Log.log` in `~/Desktop/python-openzwave/meter-read/`. They contain the output of the Python scripts, I believe `zwread.py`. They get quite large if untracked. Either clear these occasionally or find the line that writes to these files and remove it. It isn't used.

Change My Devices chart y axis to show cost (based on average cost of kWh) rather than Watts; more meaningful.

Tape over light on power adapters to be less intrusive.

I installed something called homeassistant. I believe it's a large file. Could uninstall it for space if necessary. I tried using it to leverage its control over Z-Wave devices, to no avail.