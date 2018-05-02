# Overview
`test-sequence` is a collection of files that runs through a basic test sequence. It checks initialization of i2c devices, and then ensures that they can do their job properly. There's a bunch of files there.

## testall.js
This script runs all of the below scrips, starting with sensors, then subsystems, then thrusters.

## Acceleromter-test.js
This script tests the accelerometer. It assumes that the ROV is on a level surface and isn't getting moved around. If it gets values that make sense, the acceleromter must be properly initialized and functioning.

## allmoves-test.js
This script runs all of the movement tests. 

## allsensors-test.js
This script tests all the sensors by running all of the sensor tests.

## audio-test.js
This script plays all tones using the teensy. 

## claw-test.js
This script tests movement of the claw. 

## elevation-test.js
This script tests the 

## gyro-test.js

## leveler-test.js

## linear-movement-test.js

## magnetometer-test.js

## magnet-test.js

## pitch-test.js

## rotational-movement-test.js

## subsystems-test.js

