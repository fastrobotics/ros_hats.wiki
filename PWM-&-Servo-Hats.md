# PWM & Servo Hats
Currently Supported Relay Hats:
- Adafruit 16 Channel Servo Hat: [Source1](https://www.adafruit.com/product/2327?main_page=product_info&products_id=2327&gclid=Cj0KCQiAvvKBBhCXARIsACTePW-WAa8YhcLTRd2hq90K1da22NUEi4YVaANog6HF2TF_strgHYQ6JlAaAnKuEALw_wcB)


# Configuration
## Sample Configuration
```json
"ServoHat1": {
		"Parent": "ControlModule2",
		"Type": "ServoHat",
		"Model": "Adafruit 16Ch Servo Hat",
		"Capability": "GPIO",
		"UseDefaultConfig": false,
		"Ports": [{
			"Name": "Port0",
			"Type": "SERVO",
			"Direction": "OUTPUT",
			"Channels": [{
				"ChannelName": "Steer",
				"Type": "SERVO",
				"Direction": "OUTPUT",
				"PinNumber": 0,
				"DefaultValue": 1500,
				"MinValue": 1000,
				"MaxValue": 2000
			},{
				"ChannelName": "Drive",
				"Type": "SERVO",
				"Direction": "OUTPUT",
				"PinNumber": 1,
				"DefaultValue": 1500,
				"MinValue": 1000,
				"MaxValue": 1200
}]
		},{
			"Name": "Port1",
			"Type": "SERVO",
			"Direction": "OUTPUT",
			"Channels": [{
				"ChannelName": "LightBrightness",
				"Type": "SERVO",
				"Direction": "OUTPUT",
				"PinNumber": 2,
				"DefaultValue": 1000,
				"MinValue": 1000,
				"MaxValue": 2000
				}]}
			]
},
```
# Troubleshooting

## Error: Unable to open I2C device: Permission denied
- You need fix your permissions on the user account.  You should be able to run `i2cdetect -y 1` without any sudo access.
- Make sure you have the right groups on your account:  `dialout i2c gpio`

## Error: hat_node not able to initialize ServoHat:
ERROR: Device: <DeviceName> System: ROVER Subsystem: ROBOT_CONTROLLER Component: GPIO Type: COMMUNICATIONS Message: INITIALIZING_ERROR Description: Unable to Start Servo Hat at Address: <Some Address>
- Check that nothing else is conflicting with I2C pins.  This includes the Terminal Hat configuration.
- Perform a reboot of the device.  After rebooting, do: `i2cdetect -y 1`.  At least 2 addresses should show up.  If there are 0, there is still likely a pin conflict somewhere.
# Future Features
- Support non-standard configuration: configurable default values
- Support multiple connected hats
