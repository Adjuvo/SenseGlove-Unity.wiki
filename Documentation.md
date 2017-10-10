All SenseGlove-related scripts will have the prefix "SenseGlove_", which makes them easy to discern from other third party components. Check the [Changelog](https://github.com/Adjuvo/SenseGlove-Unity/wiki/ChangeLog) for the latest updates.

![Scripts in the Sense Glove SDK](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/SDK%20Classes.png?raw=true)

## Main Scripts

### [SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object)

Contains the functionality to connect to and get data from your SenseGlove.

### [SenseGlove_Data](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Data)

A 'snapshot' that contains all fully implemented data that one can recieve from a SenseGlove.

## Hand Model Scripts

### [SenseGlove_Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Feedback)

Calculates force feedback levels of a hand model based on the chosen ForceFeedbackMethod.

### [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel)

Collects the 'joints' of a virtual hand model and assigns the correct values from forearm to fingertip.

#### [SenseGlove_Hologram](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Hologram)

A default hand model that implements the abstract SenseGlove_HandModel Script. Can be used as an example for hand model implementation.

## Interaction Scripts

### [SenseGlove_GrabScript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabScript)

A superclass for the two types of SenseGlove_GrabScripts.

### [SenseGlove_PhysGrab](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_PhysGrab)

A grab-script based on colliders rather than buttons or gestures.

### [SenseGlove_GestureGrab](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GestureGrab)

A more traditional grab-script based on gestures that act similar to button presses.

### [SenseGlove_Detector](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Detector)

A 'zone' to detect SenseGloves. Can be used to implement simple buttons.

### [SenseGlove_GrabZone](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabZone)

A 'zone' to detect SenseGlove grab events. Can be used to extend interactables with handles.

### [SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable)

An object that can be interacted with using the SenseGlove. Is extended to create Buttons, Pickups and Doors.

### [SenseGlove_Grabable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Grabable)

An object that can be picked up and thrown by a SenseGlove_GrabScript.

### [SenseGlove_Material](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Material)

Contains material properties to calculate force feedback levels.

### [SenseGlove_DropZone](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_DropZone)

An area to drop (and optionally snap) SenseGlove_Grabables.

### [SenseGlove_Drawer](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Drawer)

A grabable object that can move along a specified axis.

### [SenseGlove_StaticObject](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_StaticObject)

A collider that triggers the force feedback, but not the grabscripts.

## Utility Scripts

### [SenseGlove_WireFrame](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_WireFrame)

A script that controls a hand-model prefab, which shows you the results of the kinematic equations.

### [SenseGlove_Util](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Util)

Contains a number of helpful wrapper functions to convert between coordinate systems.

### [SenseGlove_Manager](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Manager)

Helps managing all SenseGloves in the Unity Project.

### [SenseGlove_Debugger](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Debugger)

Allows developers to recieve debug messages from the SenseGlove SDK, or turn them off.

### [SenseGlove_Touch](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Touch)

Attached to the grab-script Colliders, remembers the last SenseGlove_Interactable object it touched.

### [SenseGlove_Keybinds](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_KeyBinds)

Add this to a SenseGlove_Object to access its calibration functions via the keyboard. Useful for debugging.