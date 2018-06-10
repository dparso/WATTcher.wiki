Pages will be listed alphabetically, and include a brief description of their purpose and other relevant information. Files not included aren't relevant to the function of the server, and can be ignored.

Directory:

[chart_data.php](#chart_dataphp)

[charts](#charts)

[connected.php](#connectedphp)

[data.txt](#datatxt)

[device_setup.php](#device_setupphp)

[edit_device.php](#edit_devicephp)

[index.html](#indexhtml)

[listen.php](#listenphp)

[monitor_status.txt](#monitor_statustxt)

[monitor_output.php](#monitor_outputphp)

[my_devices.php](#my_devicesphp)

[old_files](#old_files)

[output.txt](#outputtxt)

[software](#software)

[sqlconnect.php](#sqlconnectphp)

[support.html](#supporthtml)

[tables.php](#tablesphp)

# chart_data.php
This page is responsible for fetching the data used by FusionCharts, the software we use to render data on `my_devices.php`. After inputting SQL queries to get data for each device using the specified time interval, it formats data for JSON. This data is used by `charts/js/app.js` (this is the only FusionCharts file we interact with directly) for rendering. 

This page also serves another very imporant function. Attempting to render millions of points can take a long time, and isn't necessary to get the point of the graph across, which is essentially just the shape. Lines 86-90 address this. Essentially, the following observations are implemented:
* If the value hasn't changed since the last one, it's not essential to show it.
* Even if the value has changed, it's not essential to show every data point.
* To maintain the shape of the graph, only large jumps need to be included.
Following these, the file will skip a data point if it is not significantly different from the last (this is interpreted as 5 Watts here, but can be modified), and is not a multiple of 20 (not its value, but its index in the overall collection of data). What this means is that if all data points were equal, only 1/20th would be shown. In addition to that, any data points that have significant change are shown. You can tweak these values to get different results. The fewer data points shown severely improves render time, but skews the shape of the graph (particularly, skipping more data points disproportionately reduces the appearance of plateaus, like when the device is off). The current configuration of 5 Watt threshold and every 20th seems to work fine.


# charts
This is the directory provided by the FusionCharts starter kit. As stated, the only file we interact with here is `charts/js/app.js`. This is the file directly responsible for getting the data we want displayed. This is where we can customize the chart. A few ways in particular:
* **Refreshing.** You'll see that the Ajax call is wrapped in a `function loadChart()`. This is so that we can add things to the end of the function, such as a `setTimeout` call to the function itself. Uncomment this line in the file if you want the chart to automatically refresh every x milliseconds. Beware of setting this too low; if the refresh rate is faster than the render time (which can be quite high for large amounts of data), the chart will never render. Chrome seems to do a good job of refreshing the chart without a flicker.
* **Changing chart attributes.** You may want to customize the appearance of the chart itself. You can do this by adding/modifying fields in the `chartProperties` array. For example, `"animation: "0"` tells the chart not to draw out the chart each time. Setting this to "1" creates the animation. There are hundreds of fields that can be changed. See [here](https://www.fusioncharts.com/dev/api/fusioncharts/fusioncharts-properties) and [here](https://www.fusioncharts.com/dev/maps/attribute-reference) for lots of examples.
***

# connected.php
This file is under construction. The hope is that we can merge the setup page of the Pi into a file here on the server.

# data.txt
The intermediate file for data entering the server. Lines of data are appended here by [listen.php](#listenphp), and read/removed by [sqlconnect.php](#sqlconnectphp).

# device_setup.php
One of the main website pages; users are directed here from the [home page](#indexhtml). The main purpose is providing the 3 primary setup steps. Directs users to the Pi's webpage.

# edit_device.php
Under construction. Ideally, users should have transparent control over the sensors connected to particular WATTchers. We'd like them to be able to add a new device (described more in [Future Plans & To Do](Future-Plans-&-To-Do)) and remove existing ones, and generally give a more personal interface for device control (including name changing, which is presently open to the public).

# index.html
This is the home page of the website. All the html pages use a template from `https://www.w3schools.com/w3css/w3css_templates.asp`. This page doesn't perform any significant functions other than directing users to the setup and device pages.

# listen.php
One of the most important server files. Provides socket control in order to receive data transmissions from WATTchers. Reads data entries into `data.txt`, then runs [sqlconnect.php](#sqlconnectphp) to upload the data. Currently, the socket code is pretty rudimentary, and can certainly be optimized. One is the backlog of the PHP function `socket_listen`. If many more WATTchers are deployed, we may end up having issues with dropping connections if too many WATTchers try to upload at once. Another thing is a workaround currently employed here, which is buffer size. The uploads from WATTchers are too large to be handled all at once, so instead the script takes entries line by line, appending lines to `data.txt` as they come in. This is due to the length parameter of `socket_read`, which doesn't seem to allow greater than 2048. This is potentially slowing things down. We've yet to encounter any data loss, other than the strange phenomenon where data stops transmitting randomly every other week or so, and requires a restart of the script. The reason for this is unknown.

# monitor_status.txt
See [monitor_output.php](#monitor_outputphp).

# monitor_output.php
This script runs in the background, periodically (once per 5 minutes) submitting SQL queries to check for active devices. An _active_ sensor is one that has reported data in the last 5 minutes. The file maintains a map of devices and their status, and sends an email to the target recipient when a status changes. This is a way of keeping track of potential problems (unexpected changes in status) and general awareness over deployed WATTchers.

# my_devices.php
The bustling center of website activity. This is where things happen. This page is responsible for two main tasks: show all sensors that have readings, and show the chart for the selected device. This is done by use of external files [tables.php](#tablesphp) and the FusionCharts folder [charts](#charts) It also supports name changing of sensors. This is accomplished by the first PHP block of the file, which just updates/inserts an entry in the SQL table Labels. P.S. Don't worry about all those JavaScript functions at the bottom. A result of experimentation. None of them are used.

One of the important tasks here is keeping track of the user's choice of sensor name and time interval. When a user makes a choice (these dropdown tables are defined in [tables.php](#tablesphp)), it's submitted with the GET method. These choices are then stored within the current PHP session. [chart_data.php](#chart_dataphp) then retrieves these session values and chooses which device/time interval to use when rendering data.

# old_files
This folder contains some old versions of HTML pages and scripts. Nothing particularly relevant, but kept just in case.

# output.txt
This text file is where you can find the output of the [listen.php](#listenphp) script. For easy monitoring, you can use the command `$tail -f output.txt`. This will show you the last 10 entries in the file at any time, and update whenever a new entry is received from a WATTcher. Each output will show how many entries were stored (more information can be added by printing different information from `listen.php`). You'll see `data frequency / upload rate` entries stored. For example, the frequency is, by default, 1 Hz (1 reading per second, or 60 per minute), and the upload rate 1 minute. So you see 59 or 60 entries usually. If you see a big number like 5400, don't worry. This means the WATTcher wasn't able to establish a connection recently, so it backlogged its batches until it could. It then uploads all of its data at once (see [these files](#Raspberry-Pi-Files) for how/why this happens.

As a result of the rudimentary socket code, we also get a PHP warning in the output, saying that the connection was reset by peer. This isn't an error. What's happening is that the script `listen.php` is opening its socket and connecting to a peer (a WATTcher), and then the WATTcher closes the connection when it's done. This prompts the script to see that it no longer has a connection, and reset for a new one. This can probably be avoided by cleaning up the code in `listen.php`.

Note that it's also worth clearing this file every once in a while, as it's a log, so it stores all previous entries and can get quite large.

# software
This folder has its own section [here](/dparso/WATTcher/wiki#wattcher-control).

# sqlconnect.php
This is the script that takes data from [data.txt](#datatxt), parses it to get the fields for the SQL database, and inserts them into the SQL table Data. Essentially, it reads the file line by line, uses the handy PHP function `parse_str`. Lines in `data.txt` are formatted as follows: `meter_id=x&value=y&timestamp=z`. In this way, we can use `parse_str` to easily access fields in lines simply by calling `$output['fieldName']` for fieldName like value or timestamp. These are used for columns in the SQL insertions.

# support.html
An underdeveloped page that should contain troubleshooting/simple solutions for users. Low priority.

# tables.php
This important script is responsible for generating the device table in [my_devices.php](#mydevicesphp). It generates rows by first getting the `meter_id`'s for each sensor in the Data SQL table. For each of these id's, it gets the corresponding label from the Label table, and also queries the most recent data entry from that sensor to determine its active/inactive status. These are all stored and used to create the rows in the table found in `my_devices.php`. 
