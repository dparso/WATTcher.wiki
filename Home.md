Welcome to the WATTcher wiki!
# General Information
This repository contains important files related to the WATTcher project. Currently, these are all server-side files, not Pi files. Still, this Wiki details these files [here](https://github.com/dparso/WATTcher/wiki/Raspberry-Pi-Files). The main WATTcher website can be found [here](https://turing.bowdoin.edu/~dparsons/).

There are several pages detailing the purposes of various important files. Files will be listed alphabetically, and include a brief description of their purpose and other relevant information. Files not included either aren't relevant to the function of the server (and can be ignored) or don't require interaction (and should be ignored). You may come across files with very important-sounding names like "stuff.txt" or "test.php". You may almost certainly delete these. If you come across a file that seems to perform a function but is not listed here, it's probably because it's useless or redundant (for example, `/var/www/html/runAddDevice.php`, which was intended to replace something in `welcome_get.php`, but failed and was never deleted), but on the off chance that I forgot to list it, contact me (dylan.parsons1@gmail.com) before removing it. Also keep in mind that removing a file on one Pi won't affect any of the others, unless you include that change in the working SD card version for future Pi's or run a file on the server telling Pi's to delete it across the board. If you want to check quickly if `foo.txt` is used, you can run `$grep -rnw foo.txt /target/directory` to see if it shows up somewhere. That'll tell you definitely if it is, but not if it isn't, as it might be used somewhere else.

# Broad Advice
1. Be careful of renaming files. You never know what file in some distant directory relies on the file being a particular name; you may inadvertently break something by renaming a file and not find out until days later.
1. Keep track of your changes, especially the files you edit. Just keep a document or note of things you change. This can be extremely useful later on, whether for undoing changes, making the same changes to all the SD cards, or even in my case of remembering which files to include in the file description pages. You might forget a file is important and fail to include it in something important (like copying important files to a smaller SD card).
1. Avoid having too many versions of an SD card floating around. It's tough to keep track of them all, and you don't want to lose changes or have any inconsistencies among the deployed SD cards.
1. If you find anything wrong with this or it needs to be changed/updated with the times, let me know! You can email me at `dylan.parsons1@gmail.com` and can request permission to edit the Wiki as well.


# WATTcher Control
The server acts as a control center for WATTchers. The files in `software/` are the ones used by Pi's. Each Pi has a script in its cron file that downloads the file `software/command.txt`. The other files, like checknetwork.txt, are the working versions of Pi files. If you want to update a file on the deployed Pi's, add a line to `software/command.txt` following this format:
`1 * /bin/bash /var/www/html/copy_file.sh file_name.txt /dest/to/file.php`
This means your command is number 1, the target is all Pi's (*), and the file executed is `/var/www/html/copy_file.sh`. This script takes two arguments: the file to copy from the server directory, and the file to overwrite in the Pi's own filesystem.

Remember to always use absolute paths when specifying files for the Pi. The cron script runs as root, so giving arguments like `~/...` will _not_ result in the correct path (unless you intend for root's directory) of `/home/pi`. Other information is given in `software/command.txt` itself.
