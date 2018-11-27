# Firmware issues
### Flashing the device doesn't change the password
Admin mode settings are stored in the EEPROM.  Flashing the firmware will not clear these settings.  To clear the EEPROM, follow the [EEPROM clearing instructions](https://github.com/caedm/wall-ink/wiki/Wall-ink-Memory#flashing-the-device-doesnt-clear-the-eeprom).

# Data transmission and security errors

### "Time data or password failed verification test"

### "Image failed verification test"

### "File too small or not found"

### "Error:404"
An "error 404" means that the URL requested by the wall-ink device was not found by the web server.  Check the server URL in the Admin mode on the wall-ink device to verify the device is accessing the correct server and URL.  Try accessing the URL from a standard web browser and see if it is able to download the "wink" file.  

# Device connection errors

### "Error connecting to server"

### "WiFi connection failed"

### "SSID not available"

### "WiFi connection lost"

### "Error connecting to WiFi"

### "Connection Weak"
If the WiFi signal is below a threshold set in the firmware code, the firmware will throw this error and exit.

