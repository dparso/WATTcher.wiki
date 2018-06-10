Welcome to the WATTcher wiki!
# General Information
This repository contains important files related to the WATTcher project. Currently, these are all server-side files, not Pi files. Still, this Wiki details these files [here](https://github.com/dparso/WATTcher/wiki/Raspberry-Pi-Files).

There are several pages detailing the purposes of various important files. Files will be listed alphabetically, and include a brief description of their purpose and other relevant information. Files not included either aren't relevant to the function of the server (and can be ignored) or don't require interaction (and should be ignored).

# WATTcher Control
The server acts as a control center for WATTchers. The files in `software/` are the ones used by Pi's. Each Pi has a script in its cron file that `curl`'s the file `software/command.txt`. the other files, like checknetwork.txt, are the working versions of Pi files. If you want to update a file on the deployed Pi's, add a line to `software/command.txt` following this format:
`1 * /bin/bash /var/www/html/copy_file.sh file_name.txt /dest/to/file.php`
This means your command is number 1, the target is all Pi's (*), and the file executed is `/var/www/html/copy_file.sh`. This script takes two arguments: the file to copy from the server directory, and the file to overwrite in the Pi's own filesystem.

Remember to always use absolute paths when specifying files for the Pi. The cron script runs as root, so giving arguments like `~/...` will _not_ result in the correct path (unless you intend for root's directory) of `/home/pi`. Other information is given in `software/command.txt` itself.
