The Sense Glove SDK gives one access to a number of wrapper functions to send commands to the Sense Glove. These functions return a boolean to indicate if the command was successfully sent. Not all Sense Gloves have access to the functionality. It is possible to check if the Sense Glove has the desired function using the `SenseGlove_Object.HasFunction(GloveFunction)` Method.

The currently available GloveFunctions are:
- BuzzMotors, used to create Haptic Feedback
- Brakes, used to create Force Feedback

## Force Feedback
The force feedack of the Sense Glove is achieved through its braking system. Through the wrapper functions, one is able to send the desired brake level to each individual finger. 

Brake Level : [0...255], where 0 represents no brake force, and 255 represents the maximum brake force.

## Haptic Feedback
Haptic Feedback is achieved through Buzz motors near the thimbles of the Sense Glove, and can be used for contextual cues.

Magnitude: [0...1] The maximum intensity of the buzz motor.
Pattern: 
Duration: