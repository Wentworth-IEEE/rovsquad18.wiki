# Overview
This module handles the leveler subsystem. It sends steps to the stepperusing PWM, and a GPIO pin sends direction information- see details in "The Leveling Subsystem" in 'concepts'. 

# Dependencies
**pigpio**: Gives GPIO control on the Pi (used forsending direction information to the stepper). Requires the `pigpio` C library to have been installed (this was done via git and `make`). 
**PCA9685**: Used to control the PCA9685 board, which sends PWM signals. These PWM signals are abused to send steps to the stepper.

# Functions
## startRotateCW()
### Parameters: None
### Returns: None
### Usage
```
startRotateCW();
```
Start rotating clockwise. Will continue until stopped using `stopRotate`. Note that a `stopRotate` is called first thing in this function.

## startRotateCCW()
### Parameters: None
### Returns: None
### Usage
```
startRotateCCW();
```
Start rotating counter-clockwise. Will continue until stopped using `stopRotate()`. Note that a `stopRotate` is called first thing in this function.

## stopRotate()
### Parameters: None
### Returns: None
### Usage
```
stopRotate();
```
Stops rotating. 

## degreeSpinCW(degrees)
### Parameters: 'degrees', an integer referring to the degrees to spin.
### Returns: None
### Usage
```
degreeSpinCW([integer]);
```
Spin a number of degrees clockwise. This is done by setting the direction, and then converting the degrees to steps, which is then run using `takeApproxSteps`.

## degreeSpinCCW(degrees)
### Parameters: `degrees`, an integer referring to the degrees to spin.
### Returns: None
### Usage
```
degreeSpinCCW([integer]);
```
Spin a number of degrees counter-clockwise. This is done by setting the direction, and then converting the degrees to steps, which is then run ising `takeApproxSteps`. 

## degreeSpin(degrees)
### Parameters: `degrees`, an integer referring to the degrees to spin: positive for clockwise, negative for counter-clockwise.
### Returns: None
### Usage
```
degreeSpin([integer]);
```
Spin a number of degrees, specifying direction by making the integer positive or negative. Positive is clockwise, while negative is counter-clockwise.

After setting the direction based off of the sign of `degrees`, `takeApproxSteps` is called to take the steps needed (after a conversion from degrees to steps).

## videoSpin()
### Parameters: None
### Returns: None
### Usage
```
videoSpin();
```
Spins the amount the video needs us to. Hopefully this function won't be necessary, but if all else fails it can be easily triggered and spin the leveler 1080. Also useful as a test unit.

## takeApproxSteps(steps)
### Parameters: `steps`, an integer referring to the approximate amount of steps to be taken.
### Returns: None
### Usage
```
takeApproxSteps([steps]);
```
Takes the approximate amount of steps specified. This isn't an exact science- `setTimeout()` is used, which is non-blocking as a result of scheduling. It will get scheduled as close to the time needed for the steps as possible, but won't be perfect. As a result, it's an approximate number of steps.

