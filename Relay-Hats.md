# Relay Hats
Currently Supported Relay Hats:
- RPi Relay Hat: [Source1](https://www.amazon.com/Electronics-Salon-Power-Expansion-Module-Raspberry/dp/B07CZL2SKN/ref=asc_df_B07CZL2SKN/?tag=hyprod-20&linkCode=df0&hvadid=309821119663&hvpos=&hvnetw=g&hvrand=9285441296798556209&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9022091&hvtargid=pla-571904727278&psc=1&tag=&ref=&adgrpid=62379238755&hvpone=&hvptwo=&hvadid=309821119663&hvpos=&hvnetw=g&hvrand=9285441296798556209&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9022091&hvtargid=pla-571904727278)

# Troubleshooting
## Permissions denied errors: `ls: cannot open directory '/sys/class/gpio/': Permission denied`
- You need fix your permissions on the user account.
- Make sure you have the right groups on your account:  `dialout gpio`

# Future Features
- Support non-standard configuration: configurable default values
