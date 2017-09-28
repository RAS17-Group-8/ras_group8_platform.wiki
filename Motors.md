![Motors](Assets/pololu-motor.jpg)

The motors are, according to the [lab page](https://anywiki.csc.kth.se/DD2425/doku.php?id=ras2017:motors), [Pololu Metal Gearmotors](https://www.pololu.com/product/2275/resources). Some relevant details from the specification are

- 74.83:1 metal spur gearbox
- Encoder with 3591.84 counts per revolution
- 130 RPM and 550 mA free-run
- 11 kg-cm and 6.5 A stall

There exist a [MATLAB script](https://www.mathworks.com/matlabcentral/fileexchange/54695-motor-plots-for-pololu-dc-motors--or-any-general-motor) which plots speed, power, current draw and efficiency as a function of torque. This could be used to create a model of the motor to test the motor controller on.


## Motor Drivers

The serial numbers of our motor drivers are:

- 475406
- 473021

## ROS

```
rosrun phidgets motor _serial:=<SERIAL_NUMBER> __name:=<NODE_NAME>
```

It is possible to change the frequency with witch the encoders publish their readings:

```
rosrun phidgets motor _serial:=<SERIAL_NUMBER> _name:=<NAME> _frequency:=<FREQUENCY>  
```

### Rotate the motors

```
rostopic pub /<NAME>/cmd_vel std_msgs/Float32 "data: 20.0"
```

### Read from the encoders

```
rostopic echo /<NAME>/encoder 
```