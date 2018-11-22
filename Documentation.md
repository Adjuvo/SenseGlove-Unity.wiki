This section covers how the main script architecture of the Sense Glove works to create interactions and feedback. Looking for a specific script? Try the [Class Index](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Class-Index) instead.

![Main Scripts of the Sense Glove SDK](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/SDK%20Main%20Classes.png?raw=true)

All SenseGlove-related scripts will have the prefix "SenseGlove_", which makes them easy to discern from other third party components.


## Main Scripts
*All you need to get started with the Sense Glove*

### [SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object)

Contains the functionality to connect to and get data from your SenseGlove.

### [SenseGlove_Data](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Data)

A 'snapshot' that contains all fully implemented data that one can recieve from a SenseGlove.

### [SenseGlove_DeviceManager](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_DeviceManager)

Responsible for connecting to and cleaning up after Sense Glove resources.

### [SenseGlove_VirtualHand](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_VirtualHand)

A SenseGlove_HandModel that allows one to assign its 'joints' via the inspector.


## Other Scripts
All scripts within the Sense Glove SDK are divided into the catergories found below:

|Group|Description|
|---|---|
|[Control Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Control-Scripts)|Used to create tasks and logic using the Sense Glove|
|[Feedback Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Feedback-Scripts)|Contains scripts that send haptic, force or visual feedback to the Sense Glove based on its HandModel.|
|[Hand Model Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Hand-Model-Scripts)|Contains logic and for a Sense Glove hand model and its grabscripts.|
|[Interaction Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Interaction-Scripts)|Used to create different interactions with the Sense Glove.|
|[Utility Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Utility-Scripts)|Contains scripts to help debug the Sense Glove and to convert between coordinate systems|