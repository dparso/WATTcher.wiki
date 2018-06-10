Pages will be listed alphabetically, and include a brief description of their purpose and other relevant information.

Directory:

[chart_data.php](#chart_dataphp)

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
## hello

