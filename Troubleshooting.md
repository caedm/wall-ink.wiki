# Firmware issues
#### Flashing the device doesn't change the password
Admin mode settings are stored in the EEPROM.  Flashing the firmware will not clear these settings.  To clear the EEPROM, follow the [EEPROM clearing instructions](https://github.com/caedm/wall-ink/wiki/Wall-ink-Memory#flashing-the-device-doesnt-clear-the-eeprom).

# Device connection errors
These errors occur when the wall-ink device is unable to establish a WiFi connection and establish communication with the server.
#### "Error connecting to server"
This error occurs when the wall-ink device has established a WiFi connection, but the server is unreachable.  Verify the server URL in Admin mode, and the operation of the get_image.php script.

#### "WiFi connection failed"

#### "SSID not available"

#### "WiFi connection lost"

#### "Error connecting to WiFi"

#### "Connection Weak"
If the WiFi signal is below a threshold set in the firmware code, the firmware will throw this error and exit.


# Data transmission and security errors

#### "Time data or password failed verification test"

#### "Image failed verification test"

#### "File too small or not found"

#### "Error:404"
An "error 404" means that the URL requested by the wall-ink device was not found by the web server.  

# Manually check the operation of the get_image.php script
Check the "Base URL" in the [Admin mode](https://github.com/caedm/wall-ink/wiki/Admin-mode) on the wall-ink device to verify the device is accessing the correct server and URL.  Try accessing the "full URL" from a standard web browser and see if it is able to download the "wink" file.  

# Base URL and Full server URL
The base URL is the location on the wall-ink server where the get_image.php script is located.  It is stored in the EEPROM of the wall-ink device.  It is set in the Admin mode console of the device, and will also be set by flashing the device IF the EEPROM has been cleared prior to flashing.  The base URL should be in the following format:

http://my.server.com/get_image.php

#### http://
The esp8266 does not handle secure https, so there is no need to include https in the URL.  Http:// is all that is necessary.

#### my.server.com
This is the name of the web server that is running the wall-ink-server software.

#### get_image.php
Get_image.php is the script that runs the plugins and returns a "wink" file for the wall-ink device to display.  By default, it is located in the root of the web space on the wall-ink-server.

## Full server URL with parameters

The full server URL should be the "Base URL" as specified in the Admin mode console, followed by the necessary parameters in the following format:

http://my.server.com/get_image.php?mac_address=68C63A87446E&layout=30&scheduling_system=4&resource_id=error&firmware=9.9&error=0&voltage=3.12&width=640&height=384

#### mac_address
The mac_address is passed to the get_image.php script so the wall-ink-server knows which device is checking in and requesting an image to display.

#### layout
Plugins may have several layouts.  Layouts contain different formatting options and different sleep durations. The names of the layouts are particular to each plugin.

#### scheduling_system
The scheduling_system parameter is the name of the plugin used to create an image for this device.

#### resource_id
The resource_id is the id used with the selected plugin to specify which data is used to create the image for the specific device checking in.  For instance, for the google calendar plugin, the resource_id specifies which google calendar to get the schedule for.  In the booked plugin, the resource_id specifies which booked resource schedule to query.  With the static_images plugin, the resource_id specifies which folder of images to display.  The resource_id might be numbers or letters depending on the plugin selected.

#### firmware
The firmware parameter is passed from the wall-ink device to the server.  This is used in the device manager to keep track of which devices are running various version of the firmware.  Each time a wall-ink device checks in, if the firmware version has changed, it will be updated in the device manager.  It may be useful when manually checking the full server URL of a real device from a web browser for testing purposes to use a "fake" firmware number to help identify that it is your browser contacting the server and not a device.  The Nagios script that verifies operation of the get_image.php script uses the firmware version "nagios".


# Nagios monitoring
