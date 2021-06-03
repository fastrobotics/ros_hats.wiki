# Relay Hats
Currently Supported Relay Hats:
- RPi Relay Hat: [Source1](https://www.amazon.com/Electronics-Salon-Power-Expansion-Module-Raspberry/dp/B07CZL2SKN/ref=asc_df_B07CZL2SKN/?tag=hyprod-20&linkCode=df0&hvadid=309821119663&hvpos=&hvnetw=g&hvrand=9285441296798556209&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9022091&hvtargid=pla-571904727278&psc=1&tag=&ref=&adgrpid=62379238755&hvpone=&hvptwo=&hvadid=309821119663&hvpos=&hvnetw=g&hvrand=9285441296798556209&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9022091&hvtargid=pla-571904727278)

# Configuration
## Sample Configuration
```json
"RelayHat1": {
			"Parent": "BuildServer1",
			"Type": "RelayHat",
			"Model": "RPi Relay Hat",
			"Capability": "GPIO",
			"UseDefaultConfig": true,
			"Ports": [
				{
					"Name": "Port0",
					"Type": "DIGITAL",
					"Direction": "OUTPUT",
					"Channels": [
						{
							"ChannelName": "26",
							"Type": "DIGITAL",
							"Direction": "OUTPUT",
							"PinNumber": 0,
							"DefaultValue": 0,
							"MinValue": 0,
							"MaxValue": 1
						},
						{
							"ChannelName": "20",
							"Type": "DIGITAL",
							"Direction": "OUTPUT",
							"PinNumber": 1,
							"DefaultValue": 0,
							"MinValue": 0,
							"MaxValue": 1
						},
						{
							"ChannelName": "21",
							"Type": "DIGITAL",
							"Direction": "OUTPUT",
							"PinNumber": 2,
							"DefaultValue": 0,
							"MinValue": 0,
							"MaxValue": 1
						}
					]
				}
			]
```
# Troubleshooting
## Error: Unable to export GPIO:/sys/class/gpio/export
- You need fix your permissions on the user account.
- Make sure you have the right groups on your account:  `dialout gpio`
- Do: ` sudo useradd -g robot gpio` and log out/log in

# Future Features
- Support non-standard configuration: configurable default values
