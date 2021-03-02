# PWM & Servo Hats
Currently Supported Relay Hats:
- Adafruit 16 Channel Servo Hat: [Source1](https://www.adafruit.com/product/2327?main_page=product_info&products_id=2327&gclid=Cj0KCQiAvvKBBhCXARIsACTePW-WAa8YhcLTRd2hq90K1da22NUEi4YVaANog6HF2TF_strgHYQ6JlAaAnKuEALw_wcB)



# Troubleshooting

## Error: Unable to open I2C device: Permission denied
- You need fix your permissions on the user account.  You should be able to run `i2cdetect -y 1` without any sudo access.
- Make sure you have the right groups on your account:  `dialout i2c gpio`

# Future Features
- Support non-standard configuration: configurable default values
- Support multiple connected hats
