# Configuration
# Setup Instructions
Install the following dependencies: ```sudo apt install gpsd,libgps-dev,gpsd-clients,python-gps```

If using the GPSD Daemon, add the following to the device startup script:

`log_message "Setting up GPS Receiver..."`\
`sudo systemctl stop gpsd.socket`\
`sudo systemctl disable gpsd.socket`\
`sudo gpsd /dev/serial0 -F /var/run/gpsd.sock`\
`log_message` ``gpspipe -r -n 30 | grep GPRMC``

# Sample Configuration
```json
"GPSHat1": {
			"Parent": "ControlModule1",
			"Type": "GPSHat",
			"Model": "Standard",
			"Capability": "GPS",
			"UseDefaultConfig": true,
			"Ports": [
				{
					"Name": "GPS0",
					"Type": "GPS",
					"Direction": "INPUT",
					"Channels": [
						{
							"ChannelName": "GPSData",
							"Type": "GPS",
							"Direction": "INPUT"
						}
					]
				}
			]
		},
```