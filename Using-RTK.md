Setting up an RTK system is sometimes kinda complicated, so this is every step that I would take to set up an RTK ROS system.

I'm going to assume the following hardware architecture.

```
 ______________      _________________      _______________
|              |    |                 |    |               |
|  Wifi Dongle |<-->|  Rover Computer |<-->|  uINS (rover) |
 ______________      _________________      _______________ 
        |
  ______|_______     _______________     ______________
|              |   |                |   |              |
|  Wifi Router |<->|  Base Computer |<--|  uINS (base) |
 ______________     ________________     ______________ 
```

And that you have ROS installed, a version of the `inertial_sense_ros` node built, and that the uINS is connected to `/dev/ttyUSB0` on both computers.  I also assume that in the network shown above, the base computer has an IP address of `192.168.0.2`

## Base Setup
RTK is very dependent on getting a good base position.  The easiest way to get a good base position is to find the exact location of your antenna on google maps and set the lat/lon/altitude on the base.  So, let's say that I set my GPS up at `40.174455, -111.655582` (a favorite place to fly airplanes near Springville, UT).  I would launch my base uINS with the following launch file from the base computer.

```xml
<launch>
    <rosparam subst_value="True">
    base_ins: { port: "/dev/ttyUSB0",
                baud: 921600,
                GPS_ref_lla: [40.174455, -111.655582, 1556.59],
                RTK_base: true,
                RTK_rover: false,
                RTK_server_IP: 192.168.0.2,
                RTK_server_port: 7777
                }
    </rosparam>

    <node name=base_ins pkg=inertial_sense type=inertial_sense_node/>
</launch>
```

## Rover Setup

The rover is actually easier than the base.  So long as the rover can access `192.168.0.2:7777` you should be good to go.  If you so desire you can set the refLLa on the rover to something other than the base position, but it often makes sense to set it the same.  This launch file should be launched by the rover.

```xml
<launch>
    <rosparam subst_value="True">
    rover_ins: { port: "/dev/ttyUSB0",
                baud: 921600,
                GPS_ref_lla: [40.174455, -111.655582, 1556.59],
                RTK_base: false,
                RTK_rover: true,
                RTK_server_IP: 192.168.0.2,
                RTK_server_port: 7777
                }
    </rosparam>

    <node name=rover_ins pkg=inertial_sense type=inertial_sense_node/>
</launch>
```
