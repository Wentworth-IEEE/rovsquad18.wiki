# Overview
This module sends commands to the Adafruit Pro Trinket to emit tones for lift bag control. This is done using 4 GPIO pins- one for each command. 

# Dependencies
**pigpio**: Gives GPIO control on the Pi. Requires the `pigpio` C library to have been installed (this was done via git and `make`).

# Functions
---
## `openBagOne()`
#### Paramters: None
#### Returns: None
### Usage
```
openBagOne();
```
This function tells the trinket to send the 'Open Bag One' command. GPIO pin 22 is set high, then returned to low after 100 ms using the `pulsePin(pin)` function.

---
## `closeBagOne()`
#### Parameters: None
#### Returns: None
### Usage
```
closeBagOne();
```
This function tells the trinket to send the 'Close Bag One' command. GPIO pin 23 is set high, then returned to low after 100 ms using the `pulsePin(pin)` function.

---
## `openBagTwo()`
#### Paramters: None
#### Returns: None
### Usage
```
openBagTwo();
```
This function tells the trinket to send the 'Open Bag Two' command. GPIO pin 24 is set high, then returned to low after 100 ms using the `pulsePin(pin)` function. 

---
## `closeBagTwo()`
#### Inputs: None
#### Outputs: None
### Usage
```
closeBagTwo();
```
This function tells the trinket to send the 'Close Bag Two' command. GPIO pin 25 is set high, then returned to low after 100 ms using the `pulsePin(pin)`

---
## `pulsePin(pin)`
#### Parameters: `pin`, a gpio object referencing an output pin
#### Outputs: None
### Usage
```
pulsePin(pin)
```
This function pulses a pin (sets it to high, then returns it to low after 100 ms). `pin` is a `Gpio` object as defined by the `pigpio` module.

---
