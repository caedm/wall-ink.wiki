# Firmware issues
### Flashing the device doesn't change the password
Admin mode settings are stored in the EEPROM.  Flashing the firmware will not clear these settings.  To clear the EEPROM, follow the [EEPROM clearing instructions](https://github.com/caedm/wall-ink/wiki/Wall-ink-Memory#flashing-the-device-doesnt-clear-the-eeprom).

# Device connection errors
These errors occur when the wall-ink device is unable to establish a WiFi connection and establish communication with the server.
### "Error connecting to server"
This error occurs when the wall-ink device has established a WiFi connection, but the server is unreachable.  Verify the server URL in Admin mode, and the operation of the get_image.php script.

### "WiFi connection failed"

### "SSID not available"

### "WiFi connection lost"

### "Error connecting to WiFi"

### "Connection Weak"
If the WiFi signal is below a threshold set in the firmware code, the firmware will throw this error and exit.


# Data transmission and security errors

### "Time data or password failed verification test"

### "Image failed verification test"

### "File too small or not found"

### "Error:404"
An "error 404" means that the URL requested by the wall-ink device was not found by the web server.  

# Manually check the operation of the get_image.php script
Check the "Base URL" in the [Admin mode](https://github.com/caedm/wall-ink/wiki/Admin-mode) on the wall-ink device to verify the device is accessing the correct server and URL.  Try accessing the Base URL from a standard web browser and see if it is able to download the "wink" file.  

# Base URL

The Base URL should be in the following format:
http://my.server.com/get_image.php?mac_address=68C63A87446E&layout=30&scheduling_system=4&resource_id=error&firmware=9.9&error=0&voltage=3.12&width=640&height=384

## http://
The esp8266 does not handle secure https, so there is no need to include https in the URL.  Http:// is all that is necessary.

## my.server.com
This is the name of the web server that is running the wall-ink-server software.

## get_image.php
Get_image.php is the script that runs the plugins and returns a "wink" file for the wall-ink device to display.  It is located in the root of the web space on the wall-ink-server.

## mac_address
The mac_address is passed to the get_image.php script so the wall-ink-server knows which device is checking in and requesting an image to display.

# Nagios monitoring
