# TimedRobot
Added new base class, TimedRobot. TimedRobot is similar to IterativeRobot but loops on a timer instead of syncing to the arrival of DS packets. This provides for more consistent timing of robot actions and controls, at the expense of potentially processing some inputs for multiple loops, or skipping some inputs (depending on loop time and jitter). [Source](http://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/801080-new-for-2018)

[Wikipedia Description](https://en.wikipedia.org/wiki/Time-driven_programming)