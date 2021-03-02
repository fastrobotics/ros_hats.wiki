# PWM & Servo Hats
Supported Hats:


# Troubleshooting

## Error: Unable to open I2C device: Permission denied
- You need fix your permissions on the user account.  You should be able to run `i2cdetect -y 1` without any sudo access.
- Make sure you have the right groups on your account:  `dialout i2c gpio`

# Future Features
- Support non-standard configuration: configurable default values
