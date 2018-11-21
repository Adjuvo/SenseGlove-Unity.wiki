All SenseGlove-related scripts will have the prefix "SenseGlove_", which makes them easy to discern from other third party components. Check the [Changelog](https://github.com/Adjuvo/SenseGlove-Unity/wiki/ChangeLog) for the latest updates.

This page contains an overview of our scripts, though a [Class Index](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Class-Index) is also available.

![Scripts in the Sense Glove SDK](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/SDK%20Classes.png?raw=true)

## Main Scripts
*All you need to get started with the Sense Glove*

### [SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object)

Contains the functionality to connect to and get data from your SenseGlove.

### [SenseGlove_Data](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Data)

A 'snapshot' that contains all fully implemented data that one can recieve from a SenseGlove.

### [SenseGlove_VirtualHand](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_VirtualHand)

A SenseGlove_HandModel that allows one to assign its 'joints' via the inspector.


## Feedback Scripts
*Contains scripts that send haptic, force or visual feedback to the Sense Glove based on its HandModel*

### [SenseGlove_Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Feedback)

Calculates force feedback levels of a hand model based on the chosen ForceFeedbackMethod.

### [SenseGlove_Material](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Material)

Contains material properties to calculate force feedback levels.

###  [SenseGlove_MeshDeform](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_MeshDeform)

Allows for Mesh Deformation of a GameObject based on a SenseGlove_Handmodel's feedback colliders.



## [Hand Model Scripts]((https://github.com/Adjuvo/SenseGlove-Unity/wiki/Hand-Model-Scripts)
*Contains logic and for a Sense Glove hand model and its grabscripts*



## [Interaction Scripts]()
*Used to create different interactions with the Sense Glove*


## [Control Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Control-Scripts)
*Used to create tasks and logic using the Sense Glove*


## Utility Scripts
*Contains scripts to help debug the Sense Glove and to convert between coordinate systems*

### [SenseGlove_Util](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Util)

Contains a number of helpful wrapper functions to convert between coordinate systems.

### [SenseGlove_Manager](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Manager)

Helps managing all SenseGloves in the Unity Project.

### [SenseGlove_Debugger](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Debugger)

Allows developers to recieve debug messages from the SenseGlove SDK, or turn them off.

### [SenseGlove_Keybinds](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_KeyBinds)

Add this to a SenseGlove_Object to access its calibration functions via the keyboard. Useful for debugging.

### [SenseGlove_DemoKeybinds](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_DemoKeyBinds)

Add this to a SenseGlove_Object to switch between different calibration presets. Useful for quick demo's. [to be moved to the Examples > Resources folder]