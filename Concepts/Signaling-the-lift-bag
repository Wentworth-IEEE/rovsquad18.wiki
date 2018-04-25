# Overview
`bag-control` is a module that controls the bags. An Arduino Pro Trinket, contained within the ROV, runs code that is responsible for spitting out specific sequences of notes. These notes are emitted through a speaker and pass underwater until they are received by the lift bag. The lift bag picks up the notes on an underwater microphone, and acts based off of the notes recieved.

# Note Sequences
There are 4 unique sequences of notes- I don't actually know what they are, but it doesn't matter for this bit of code. The important bit is that there's 4 unique tones. 

There are two lift bags, with two actions on each bag- open and close. Each tone corresponds to one of those actions. We decided against a toggle, as having seperate instructions for open and close prevents usability issues that arise from the accidental sending of more than one command. 

# Instructing the Trinket
The Arduino Pro Trinket handles the actual sending of tones. This is done because to use the PWM on the PCA would require changing frequency to achieve each note, and the PCA requires that the frequency of all outputs be the same. This means that to send notes would prevent usage of the ESC's. So, we're not doing that, and we're sending commands to the trinket instead.

There are 4 inputs on the trinket- one for each instruction. (See bag-control in the js-packages documentation for usage information). The trinket recieves that instruction via the Pi's GPIO and acts upon it.
