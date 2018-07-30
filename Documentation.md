All SenseGlove-related scripts will have the prefix "SenseGlove_", which makes them easy to discern from other third party components. Check the [Changelog](https://github.com/Adjuvo/SenseGlove-Unity/wiki/ChangeLog) for the latest updates.

This page contains an overview of our scripts, though a [Class Index](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Class Index) is also available.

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



## Hand Model Scripts
*Contains logic and for a Sense Glove hand model and its grabscripts*

### [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel)

Abstract Script that collects the 'joints' of a virtual hand model and assigns the correct values from forearm to fingertip.

### [SenseGlove_GrabScript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabScript)

A superclass for the two types of SenseGlove_GrabScripts.

#### [SenseGlove_PhysGrab](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_PhysGrab)

A grab-script based on colliders rather than buttons or gestures.

#### [SenseGlove_PhysDebug](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_PhysDebug)

A debugger for the SenseGlove_PhysGrab script, used to visually indicate the state of each finger.

### [SenseGlove_Touch](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Touch)

Attached to the grab-script Colliders, remembers the last SenseGlove_Interactable object it touched.

### [SenseGlove_WireFrame](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_WireFrame)

A script that controls a hand-model prefab, which shows you the results of the kinematic equations.

### [SenseGlove_Profile](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Profile)

Manages user hand profiles in between sessions.


## Interaction Scripts
*Used to create different interactions with the Sense Glove*

### [SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable)

An object that can be interacted with using the SenseGlove. Is extended to create Buttons, Pickups and Doors.

### [SenseGlove_Grabable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Grabable)

An object that can be picked up and thrown by a SenseGlove_GrabScript.

### [SenseGlove_Drawer](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Drawer)

A grabable object that can only move along a specified axis.

### [SenseGlove_Hinge](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Hinge)

Abstract class that allows a Sense Glove to rotate an object around a specified axis.

### [SenseGlove_Door](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Door)

An object that hinges around a specified axis, with optional grab handles.

### [SenseGlove_Dial](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Dial)

An objects that turns around a specific axis, used for UI or contol panel elements.

### [SenseGlove_Breakable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Breakable)

Used to disable / swap objects with a breakable SenseGlove_Material, and optionally play sound or particles.

### [SenseGlove_BreakContainer](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_BreakContainer)

Extends the SenseGlove_Breakable with the option to spawn 'shards' and with contents that become interactive when their container breaks.


## Control Scripts
*Used to create tasks or logic within the virtual world using the Sense Glove*

### [SenseGlove_Detector](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Detector)

A 'zone' to detect SenseGloves. Can be used to implement simple buttons.

#### [SenseGlove_Trigger](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Trigger)

An extension of the SenseGlove_Detector, that plays sounds / particles and shows a GameObject when detecting a glove.

### [SenseGlove_FingerDetector](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_FingerDetector)

Detects specific finger colliders of the SenseGlove_HandModel. Can be used for rudimentary Gesture Recognition.

### [SenseGlove_DropZone](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_DropZone)

An area to drop (and optionally snap) SenseGlove_Grabables.

### [SenseGlove_GrabZone](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabZone)

A 'zone' to detect SenseGlove grab events. Can be used to extend interactables with handles.

### [SenseGlove_Lever](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Lever)

Can be used to activate a control more gradually than a button.

### [SenseGlove_Teleport](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Teleport)

Uses rudimentary gesture recognition to allow users to teleport around a (VR) scene.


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