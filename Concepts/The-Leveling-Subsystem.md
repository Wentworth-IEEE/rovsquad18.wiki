# Overview
The leveling subsystem is a stepper motor mounted to the bottom of the ROV. Mounted onto this stepper is a C-shaped bracket that fits over the PVC t-bracket that we have to manipulate for the leveling task. By positioning the leveler subsystem, and then stepping the leveler stepper, the leveling task gets completed. 

# Pins in use
Controlling the stepper requires two outputs- one to specify direction, and the other to send steps. Because of the way our boards were designed, PWM is used to send the steps. This is atypical, but can be done with knowledge of how PWM works (more on that later).

The direction pin is GPIO 33. It can be set to high or low to specify rotating right or left. The PWM output being used is PWM 7 on the PCA board.

# Using PWM to send steps
PWM is generally used to send analog information using a digital signal. In the case of the ESC's, for example, the digital signal being high all of the time (a 100% duty cycle) tells it to go full speed ahead.  If you were to view a 50% duty cycle on an oscilloscope, it would look something like this:
```
1 #     ____      ____
0 #____|    |____|    |
```
That's convenient because the stepper is looking for a rising edge- that's its signal to take a step. 

The only issue is that PWM as it's been implemented for the ESC's doesn't count the rising edges- it turns on and spits out a given duty cycle. What we want is to rest at this:
```
1 #
0 #____________________
```
And then to take some number of steps (say, 3)-
```
1 #    _      _      _
0 #___| |____| |____| |
```
The first part is easy- just set a duty cycle of 0%. The second bit is a little bit more complex. Sending rising edges is easy (just send any duty cycle that isn't 0 or 100%). Sending the right number of rising edges is trickier- the amount being sent every ms needs to be calculated, multiplied by the amount needed, and then PWM needs to be run at non-0 and non-100 percent values for that time period.

## Math breakdown
Frequency equals 1 divided by T, where T is the period of oscillation. As a result, in our case T is the amount of time it takes to send one rising edge in milliseconds. The frequency is set by the PCA, and changing it isn't an option- the ESC's rely on it already. 

The steps desired translates to how many rising edges are needed. Let this be S, and let the number of milliseconds needed for the given number of steps be m- this produces m=T\*S. 

The frequency is set to 50hz- that's 50 rising edges in 1 second, which is 0.005 rising edges in a millisecond. So, to find the milliseconds to wait to produce the desired number of steps using a PWM signal at 50hz, multiply by 0.005. 

# Implementation (and why it's approximate stepping)
When the servo should not be stepping, the PWM channel is set to a duty cycle of 0. This prevents any rising edges from occuring. When the servo should be stepping, the PWM channel is set to a duty cycle of 50%, the math above is performed, and a timeout is set to that length. When the timout ends, the PWM is returned to a duty cycle of 0%. 

There are two factor at play here that lead to it being an approximate stepping. The first is that we're abusing the PWM functionality a bit- the PCA isn't thinking about how many steps to send, so it's possible that one more or less than desired will end up happening.

The second factor lies in the `setTimeout()` function. This function is non-blocking by scheduling the event as close to the desired time as possible. However, there will be some error as a result of this technique.

As a result of these two factors, it is only possible to take approximate steps. However, with backlash occuring in mechanical parts of the system, along with the added resistance of water and the minimal size of each step, this shouldn't be a major issue.

# Setting direction
When the direction pin is set high, the leveler spins counter-clockwise- when set low, clockwise. The direction needed is either built into the function (`degreeSpinCW()` spins clockwise, for example), or is implied by the polarity of the integer given. Direction is extracted using 
```javascript
direction.digitalWrite( (degrees / Math.abs(degrees)+1)/2 );
```
This takes `degrees` and divides it by its absolute value, which turns negative numbers to -1 and positive numbers to 1. By adding 1, this shifts to 0 and 2, and by dividing 2 this translates to 0 and 1. This provides the `0` or `1` that `digitalWrite()` is looking for.

