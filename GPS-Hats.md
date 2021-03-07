If using the GPSD Daemon, add the following to the device startup script:

`log_message "Setting up GPS Receiver..."`\
`sudo systemctl stop gpsd.socket`\
`sudo systemctl disable gpsd.socket`\
`sudo gpsd /dev/serial0 -F /var/run/gpsd.sock`\
`log_message`  ``gpspipe -r -n 30 | grep GPRMC``