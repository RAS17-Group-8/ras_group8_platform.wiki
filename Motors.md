The motors are, according to the [lab page](https://anywiki.csc.kth.se/DD2425/doku.php?id=ras2017:motors), [Pololu Metal Gearmotors](https://www.pololu.com/product/2275/resources). Some relevant details from the specification are

- 74.83:1 metal spur gearbox
- Encoder with 3591.84 counts per revolution
- 130 RPM and 550 mA free-run
- 11 kg-cm and 6.5 A stall

There exist a [MATLAB script](https://www.mathworks.com/matlabcentral/fileexchange/54695-motor-plots-for-pololu-dc-motors--or-any-general-motor) which plots speed, power, current draw and efficiency as a function of torque. This could be used to create a model of the motor to test the motor controller on.