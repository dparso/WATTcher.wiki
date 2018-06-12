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
This is the clunkiest way to edit a single Pi, but by far the easiest way to push changes to all the Pi's out there. I recommend using one of the above methods to make and test changes to a file, then push the entire file using the command functionality. Here's a full example of doing this. Let's say I've made changes to the file [checknetwork.sh](Raspberry-Pi-Files#checknetworksh), and I want to push those changes to all deployed WATTchers. Presumably, I've been editing this somewhere other than the turing server. If it's already on the turing server, great! Otherwise, I can use `scp` to get my version of the file to the server: `$scp -i /local/path/to/keypair /local/path/to/file username@turing.bowdoin.edu:/home/username/public_html/software/filename`

Make sure that the first path, `/local/path/to/keypair`, is the path on your local machine to the actual keypair file (for example, mine is at `/Users/dparsons/Desktop/Keypair/dparsons-keypair`). Then comes the file you want to upload, then the path to the destination on turing. You want to put it in the `software/` directory, so just replace `filename` with whatever you want it to be. In this example, I'd write the target destination as `/home/username/public_html/software/checknetwork.txt`. Even though the file is `.sh`, I use `.txt` on all files just to keep things uniform (and to avoid accidentally executing something troublesome).

At this point, I'll head to `software/command.txt` on turing. I find the most recently given command, and write a new command with a higher number. Remember that command number is the first value in the line. Suppose the last command was number 5; my command will be number 6. Since my target is all Pi's, I write this command on a separate line:
`6 * /bin/bash /var/www/html/copy_file.sh checknetwork.txt /etc/checknetwork.sh`. This tells every Pi to copy the checknetwork.txt file I just uploaded and overwrite their copy of `/etc/checknetwork.sh`. Note that the name of the file on turing doesn't affect the name on the Pi. Only the name given as the target path will be what the Pi uses. 


# SD Card Management
Managing the current version of the SD card is important. For the most part, what you'll be doing is editing a single SD card using one of the above methods to get what you want, then saving the image of that SD card for use in future WATTchers. Making sure that all the changes you make to an SD card get pushed to deployed WATTchers is important for consistency. If you write commands to `command.txt`, remember that most deployed Pi's will take a full minute to execute the commands. You can check the My Devices page to see if all the WATTchers are active. Inactive WATTchers (technically it's the sensors that are inactive, but that usually points to a connection or power problem with the parent WATTcher) won't execute commands, so make sure you don't delete the command before all WATTchers have executed it. One task in Future Plans is to have WATTchers send a message to turing for each command they've executed. You could then make sure that all deployed WATTchers are up-to-date. See #7 in [Future Plans & To Do](Future-Plans-&-To-Do) for more on this.

## Copying an SD Card Image
You'll want to do this when you make significant changes to the current SD card version. Technically, you could make all of your changes via `command.txt`, but you'd build up quite a list of commands for newly-made Pi's, and increase the risk of something going wrong. It's easier to just modify the SD card image and make all the changes when you write to a new SD card, which you'll have to do anyway. These are the steps you'll need to take to copy, or clone, a Raspberry Pi SD Card.

1. Insert the SD card into your computer (you'll need the converter for this). Make sure you see it on your Desktop or elsewhere before proceeding.
2. Use the command `diskutil list` to see where the SD card is located in your filesystem. It'll be somewhere in `/dev/diskX`, where X typically varies from 2-6, depending. The easiest way to locate the SD card is by its size, which will be 31.9 GB. It'll have a 'type' of `FDisk_partition_scheme`. Find its `IDENTIFIER` on the right. This is what you'll type after `/dev/`.
3. Figure out your target directory. 32GB is pretty big, so make sure you have space. I've kept all the versions I copied on a 1TB portable hard drive. Then, run this command:
`$sudo dd if=/dev/rdiskX of=/path/to/destination/raspberrypi.dmg bs=5m`
Don't forget to write "rdisk" instead of just "disk". This speeds up the process considerably. Replace X with the number you found in step 2, and the path with wherever you want to store the file. Change the name as desired. Note that because this command requires `sudo`, you won't be able to do this on any Bowdoin computers. I know, tragic.
4. Wait! This process typically takes no more than 5 minutes. You won't get any output from the terminal during this time, so sit back and relax. Don't forget to eject it before disconnecting...

## Writing an SD Card Image
This process is more or less the same as above, with a few differences. Steps 1 and 2 are the same, so we'll start with 3. Note that here, the SD card you're finding is NOT the source, but rather the new card you'll be writing to. Whatever is on this card will be gone afterwards, so make sure you're confident. You should be writing from one of the `.dmg` files you saved during the _Copying an SD Card_ step.

3. Unmount the SD card. This is done with the command `$diskutil unmountDisk /dev/rdisk2`.
4. Write to your new SD card. We'll use the same `dd` command as above, but here the arguments will be swapped. The `/dev/rdiskX` will be the target, not the input. Run this: `$sudo dd if=/path/to/raspberrypi.dmg of=/dev/rdiskX bs=5m`. Unfortunately, this process takes significantly longer, typically around the range of 25-40 minutes. Go outside.

If you're interested, these steps are adapted from [this original article](https://computers.tutsplus.com/articles/how-to-clone-raspberry-pi-sd-cards-using-the-command-line-in-os-x--mac-59911).