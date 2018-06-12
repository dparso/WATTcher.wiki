This page details some of the ideas and changes to think about going forward. They're listed roughly by order of priority.

# Very Important

1. Switch between Host and Client Mode without rebooting. This means the user only has to wait for the Pi to boot once, which is when they first plug it in. Given that booting takes almost a minute, this would be great. The reason this isn't currently in place is that the network configuration just doesn't work if you try not rebooting. I don't know what commands need to be run to "refresh" the network configuration, and rebooting does the job. It shouldn't be impossible.

2. Allow adding a sensor to a WATTcher without swapping modes. This means it could be done from the server on the click of a button. This can be implemented currently just by appending a line to `command.txt` for a particular WATTcher to run the [addNode.sh](Raspberry-Pi-Files#addnodesh) file. The trouble with this is that the user would get no feedback about when the WATTcher ran the command (unless To-Do 6. is implemented), so one could easily miss the window of time to triple-tap the sensor. To-Do 3. could make this viable.

3. Connecting to a Pi in Client Mode seems to work if we have its IP address. So, once a Pi has connected, have it tell the server what its IP address is. This can be done via the sockets already in place. Then each message to a socket can have unique identifiers that distinguish what the message will be (e.g., "DATA" or "IP", then the server knows how to interpret the message). With all the IP addresses, the server can directly access a particular Pi whenever it wants. This could be a huge improvement over the Command functionality, but also suffers from a few drawbacks: first, it means that if the Pi isn't available, nothing will happen, whereas the Command file holds commands indefinitely for the Pi to execute whenever it wants. Second, we'll need to keep track of the Pi's IP address, as that could change with network changes. Have the Pi update the server whenever its IP address changes.

# Useful

4. One of the purposes of this data is classifying appliances. Ideally, we'd like to be able to keep track of which data is coming from which types of appliance without guessing at the user's label (if they've given one). So, during the setup phase, have some sort of "appliance class" that a user can choose from that tells us what they're connecting to the sensor. For example, the user might be able to choose from a list "Kitchen Appliance, Television, Lighting, ...", and then they can choose subcategories of Kitchen Appliance like "Toaster, Refrigerator, ...". This is a more concrete way of classifying data than relying on users to provide descriptive labels.

5. Git-ify the Pi code. How did we not think of this? Just get all the important files on Git, and have Pi's regularly pull (overwriting -- don't want to have to deal with merges!) this repo to update files. This might mean having to deal with having all the files in one place, but you could even just have copies of the important files in one place, and then overwrite the real versions in their actual paths once the repo is up-to-date. Note that this does not make the Command functionality obsolete, as this only takes care of updating files. We still want to be able to give arbitrary terminal commands.

6. Sanitize user inputs across the board. Some inputs are sanitized, others are not. User input is primarily used in device names from My Devices, and network name and password from WATTcher Apache page.

7. Keep a log of which WATTchers have executed which commands. This could be as simple as a map from command number to a list of WATTcher IDs that have executed that command. This allows more information and transparency as to how the deployed WATTchers are behaving. Following the IP Address to-do, this would be done via a message to turing that indicates that WATTcher X has executed commands Y, Z, etc.

8. Optimize SQL table organization. I believe it'd be much more efficient to have a table for each sensor, or even just each WATTcher. Queries are getting slow with 10+ million entries, and would be seriously faster if the only thing the query had to do was go to a particular sensor's table and do an ID cutoff.

9. Backlog data upon unsuccessful data transmissions. In other words, don't wipe `data.txt` unless the transmission is successful. This is perhaps partially implemented, as turing has received huge batches of data after network startups, but I don't think it's robust.

# Would Be Nice

10. Get a Bowdoin Wi-Fi account for the WATTchers. Avoids having to put personal information on devices distributed across campus & elsewhere.

11. It seems that the Z-Stick will report zero values when a sensor is turned off, unplugged, or when the Z-Stick is trying to find a dead node (one that it was connected to at some point, but can no longer find; this is one reason to reset a Z-Stick). Verify this and, if so, find a way to avoid dead readings like this.

12. Upon clicking the "Submit" button in the WATTcher's Apache page, redirect users back to the My Devices page on turing.

13. Decide whether a password for the WATTcher network is really necessary.

14. Support different types of Wi-Fi network. For example, if someone wanted to include their own Bowdoin account, they wouldn't be able to, as the Pi currently takes network name and password and inputs them directly into the same WPA2 format. This could be done by predefining some formats and providing a dropdown menu for the user to choose which network type they'll be implementing.

15. Broaden the functionality of the checknetwork protocol. This is essentially anything that makes the Pi reboot to Host Mode if it suspects something has gone wrong. One way of going about this is what `checknetwork.sh` already does, which is checking network connection. Another way could be to keep track of failed data transmissions to the server, and reboot after a certain number of consecutive failed transmissions.

16. Support Z-Stick resets. This can be done directly through Python code or indirectly through the ControlPanel folder located at the Pi's `/home/pi/Desktop/ControlPanel/open-zwave-control-panel`. Here, run `$./ozwcp`. Check the output to see which port it's using (usually 8090), then go to raspberrypi.local:8090 to find the control panel. You can reset the controller (Z-Stick) from there (note that you can reset a Z-Stick manually by pressing a pen into the back button for 20 seconds, but we're talking remotely).

17. Customize a WATTcher's network name to match its ID number (i.e., WATTcher 5 broadcasts network "WATTcher5"). Helps distinguish between multiple networks, even though that wouldn't come up often.

18. Allow `command.txt` to target a list of Pi's, rather than either 1 or all. This isn't incredibly useful, as you could just implement this as several copies of the same command to different Pi's. Small optimization.

19. Move filesystem to 16gb (or smaller) SD card. This would save money (much cheaper to buy 16gb), time (much faster to write & copy SD card images), and be better all around. I had trouble doing this in the past, but it _could_ work to use [this method](Managing-Pi-&-SD-Card#sd-card-edit) to simply move the files to a smaller SD card. I believe some of the files are hardware specific, so things ended up breaking when I tried this. There's some potential in attempting to shrink the partition size, but I had little success when I tried this as well. Obviously, it's possible.

# If You're Bored

20. During the cascade of code in boot, you may notice a line that says something like "dnsmasq FAILED". dnsmasq is an important service that helps configure the network on the Pi, and something I spent a very long time working with. It's somewhat troubling that this line indicates its failure. However, it's clearly working fine. If it ain't broke... still, it may indicate a vulnerability/potential for failure in some special case. If you're experienced in working with Linux network configuration, take a look at the files I warn against [here](Raspberry-Pi-Files).

21. Clean up directories. `public_html/`, among others, is a mess. There's lots of useless files, and things could likely be organized better. The Pi's filesystem is also rife with dead code, old test files, etc. Sorry about that.

22. Allow multiple network entries to the Pi in the setup phase before rebooting.

23. Deal with duplicate network names. For example, this might occur if a user already entered a network, but its password was wrong or has changed. I don't know how the Pi deals with this; it might go down the list attempting connections, in which case this wouldn't matter. But if it gets stuck on the first entry with a name of a real network, we might run into trouble. Could handle this by overwriting the existing entry.

24. There are two files `OZW_Log.txt` and `OZW_Log.log` in `~/Desktop/python-openzwave/meter-read/`. They contain the output of the Python scripts, I believe `zwread.py`. They get quite large if untracked. Either clear these occasionally or find the line that writes to these files and remove it. It isn't used.

25. Change My Devices chart y axis to show cost (based on average cost of kWh) rather than Watts; more meaningful.

26. Tape over light on power adapters to be less intrusive.

27. I installed something called homeassistant. I believe it's a large file. Could uninstall it for space if necessary. I tried using it to leverage its control over Z-Wave devices, to no avail.

28. The website has some code to support display on phones, but it's not tailored well. I don't think the menu works properly. Easy enough to fix. Go to the top of any of the pages like `my_devices.php` and find the section "<-- Navbar on small screens -->" Just fix the links if they aren't working.

29. Allow user customization of the charts. For example, toggling label display, zooming in, etc.

30. Find a better way to write these To-Do's so that you don't have to go down the list updating numbers every time you insert a new one. _Never mind. The Wiki does this for you._