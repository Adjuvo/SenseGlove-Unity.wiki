The Sense Glove SDK gives one access to a number of wrapper functions to send commands to the Sense Glove. These functions return a boolean to indicate if the command was successfully sent. Not all Sense Gloves have access to the functionality. It is possible to check if the Sense Glove has the desired function using the `SenseGlove_Object.HasFunction(GloveFunction)` Method.

The currently available GloveFunctions are:
- BuzzMotors
- Brakes

## Force Feedback
The force feedack of the Sense Glove is achieved through its braking system. Through the wrapper functions, one is able to send the desired break level to each individual finger.

## Haptic Feedback
Haptic Feedback is achieved through Buzz motors near the thibles of the Sense Glove.
