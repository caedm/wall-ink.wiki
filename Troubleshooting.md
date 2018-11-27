# Firmware issues
#### Flashing the device doesn't change the password
Admin mode settings are stored in the EEPROM.  Flashing the firmware will not clear these settings.  To clear the EEPROM, follow the [EEPROM clearing instructions](https://github.com/caedm/wall-ink/wiki/Wall-ink-Memory#flashing-the-device-doesnt-clear-the-eeprom).

# Device connection errors
Device connection errors occur when the wall-ink device is unable to establish a WiFi connection and establish communication with the server.
#### "Error connecting to server"
This error occurs when the wall-ink device has established a WiFi connection, but the server specified is not communicating for some reason.  You may have a bad base URL specified. The web server may be down.  There may also be a problem with a plugin or other php code that causing the wall-ink-server to crash.  Verify the [Base URL](https://github.com/caedm/wall-ink-server/wiki/get_image.php#base-url) in [Admin mode](https://github.com/caedm/wall-ink/wiki/Admin-mode), and [verify the operation of the get_image.php script manually from a web browser](https://github.com/caedm/wall-ink-server/wiki/get_image.php#manually-check-the-operation-of-the-get_imagephp-script).  Turning on [debug mode](https://github.com/caedm/wall-ink-server/wiki/Troubleshooting#wall-ink-server-debug-mode) on the wall-ink-server may help identify the problem if it is in the wall-ink-server code.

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

