# How it works

Every "Hat" in the "ros_hats" repo works by the following:
- A Channel is defined for every pin on the Hat.
- A Port is defined that contains multiple Channels of the same type/direction.  A Port can be discontiguous.
- A Hat is defined that contains multiple Ports.  A Hat subscribes and publishes topics.
- The "HatNode" is a ROS Node that acts as a container for all the Hats.

## Channel
A Channel can be thought of as a physical pin on the Hat.  Current supported types of Channels:
- Digital
- PWM: A special type of Digital Channel with a limited range of values.
- Analog

A Channel also has a Direction assigned.  Supported directions:
- Input
- Output
- Input/Output (Future)

## Port
- A Port is merely a collection of similarly defined Channels.

## Hat
Current Hats Defined:
- PWMHat
- RelayHat

### How the Hat works
- A Hat is instantiated for each unique Hat configured/installed on the Raspberry Pi.
- When the Hat is initialized, it will create all Ports and Channels.
- It will also perform any other hardware setup it needs to do to connect to the physical Hat (I2C initialization, gpio pin setup, etc).
- When the Hat ROS Init function is called, it will create all the ROS publishers/subscribers (with associated callbacks).  Topics are of the form: `/<Raspberry Pi Host Name>/<Hat Name>/<Port Name>/<Channel Name>`
- When the subscriber callback is triggered for an individual channel, the Channel will be updated with the value (i.e the software Channel will check the new value with the upper/lower bounds, update as appropriate, and then the Hat Driver will connect to the physical Hat to update the physical channel with this new value).