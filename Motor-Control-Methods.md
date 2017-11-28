# PID Control
### Resources
[Lecture](http://courses.csail.mit.edu/6.141/spring2011/pub/lectures/Lec03-MotorControl.pdf) on PID and Bang-bang.

Example code can be found [here](https://github.com/tekdemo/MiniPID-Java/tree/master/src/com/stormbots).
# Bang-bang Control
### Resources
Go to [this](https://www.vexforum.com/index.php/17027-bang-bang-code/0) link for example code.
### Description:

Bang-Bang control is a binary-central system for regulating motor speed. It uses an if-else loop that checks whether the motor speed is above or below the target speed. If it is higher, it will cut power to the motor and will send power if the current speed is under the target. It is doing this quickly, so it constantly attempts to reach the target speed, and it gets continually more accurate. Shown below is a photograph from a lecture that shows the oscillation of motor in an oven's heater as the program attempts to adjust to the new target heat.

[Image Link](http://i2.wp.com/uwa.engineering/wp-content/uploads/2015/10/Temperature-Testing.png?fit=781%2C509)

![http://i2.wp.com/uwa.engineering/wp-content/uploads/2015/10/Temperature-Testing.png?fit=781%2C509](http://i2.wp.com/uwa.engineering/wp-content/uploads/2015/10/Temperature-Testing.png?fit=781%2C509)

# Take-Back-Half Algorithm

### Resources
* [Paper](https://pqdtopen.proquest.com/doc/885003184.html?FMT=AI) by Christopher Samuel Harper
* [Chief Delphi](https://www.chiefdelphi.com/media/papers/2674)
* A brief [introduction](http://www.electronicdesign.com/analog/take-back-half-novel-integrating-temperature-control-algorithm) to Take-Back-Half algorithm with temperature control system. 
* A java implementation of Take-Back-Half algorithm for FRC by team 751 [here](https://github.com/team751/2013RobotCode/blob/master/src/org/team751/speedcontrol/TakeBackHalfSpeedController.java).