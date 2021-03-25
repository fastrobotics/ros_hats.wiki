# Configuration

## Sync Config
Add the following to your SyncConfig.xml (created during eROS Setup):
```xml
<Folder>
    <Name>ros_hats</Name>
    <Type>Source</Type>
    <Directory>/home/robot/catkin_ws/src/ros_hats/</Directory>
    <Architecture>x86_64</Architecture>
    <Architecture>armv7l</Architecture>           
</Folder>
<Folder>
    <Name>roshats_launch</Name>
    <Type>Config</Type>
    <Directory>/home/robot/catkin_ws/src/ros_hats/launch/</Directory>
    <Architecture>x86_64</Architecture>
    <Architecture>armv7l</Architecture>
</Folder>
```