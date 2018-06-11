This section details some of the ideas and changes to think about going forward. They're listed in a general order of priority.

Switch between Host and Client Mode without rebooting.

Allow adding a sensor to a WATTcher without swapping modes. This means it could be done from the server on the click of a button. This can be implemented currently just by appending a line to `command.txt` for a particular WATTcher to run the [addNode.sh](Raspberry-Pi-Files#addnodesh) file. The trouble with this is that the user would get no feedback about when the WATTcher ran the command (unless To-Do #EDIT THIS is implemented)

Connecting to a Pi in Client Mode seems to work if we have its IP address. So, once a Pi has connected, have it tell the server what its IP address is. This can be done via the sockets already in place. Then each message to a socket can have unique identifiers that distinguish what the message will be (e.g., "DATA" or "IP", then the server knows how to interpret the message). With all the IP addresses, the server can directly access a particular Pi whenever it wants. This could be a huge improvement over the Command functionality, but also suffers from a few drawbacks: first, it means that if the Pi isn't available, nothing will happen, whereas the Command file holds commands indefinitely for the Pi to execute whenever it wants. Second, we'll need to keep track of the Pi's IP address, as that could change with network changes. Have the Pi update the server whenever its IP address changes.

Sanitize user inputs across the board. Some inputs are sanitized, others are not. User input is primarily used in device names from My Devices, and network name and password from WATTcher Apache page.

Keep a log of which WATTchers have executed which commands. This could be as simple as a map from command number to a list of WATTcher IDs that have executed that command. This allows more information and transparency as to how the deployed WATTchers are behaving. Following the IP Address to-do, this would be done via a message to turing that indicates that WATTcher X has executed commands Y, Z, etc.

Upon clicking the "Submit" button in the WATTcher's Apache page, redirect users back to the My Devices page on turing.

Broaden the functionality of the checknetwork protocol. This is essentially anything that makes the Pi reboot to Host Mode if it suspects something has gone wrong. One way of going about this is what `checknetwork.sh` already does, which is checking network connection. Another way could be to keep track of failed data transmissions to the server, and reboot after a certain number of consecutive failed transmissions.

Customize a WATTcher's network name to match its ID number (i.e., WATTcher 5 broadcasts network "WATTcher5"). Helps distinguish between multiple networks, even though that wouldn't come up often.

Allow `command.txt` to target a list of Pi's, rather than either 1 or all. This isn't incredibly useful, as you could just implement this as several copies of the same command to different Pi's. Small optimization.

Allow multiple network entries to the Pi in the setup phase before rebooting.

Change My Devices chart y axis to show cost (based on average cost of kWh) rather than Watts; more meaningful.

Tape over light on power adapters to be less intrusive.