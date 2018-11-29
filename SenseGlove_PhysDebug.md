*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Hand Model](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Hand-Model-Scripts)*

*Namespace : UnityEngine / Parent Class : [Monobehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) / Requires : [SenseGlove_PhysGrab](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_PhysGrab)*

## Description
A script used to Debug the [SenseGlove_PhysGrab](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_PhysGrab) script; combining different aspects (collision detection, gesture recognition) to and visualizing their output. As expected, this script must be attached to an object with a SenseGlove_PhysGrab script attached in order to work.


## Properties
|Type| Name | Description |
|---|---|---|
|[PickupDebug](https://github.com/Adjuvo/SenseGlove-Unity/wiki/PickupDebug)|debugMode|Method to debug the SenseGlove_Touch scripts that are connected to this GrabScript.|
|Color|canGrabColor|The color of the debug colliders in their default state, when the gesture recognition determines a grasping intention.|
|Color|cannotGrabColor|The color of the debug colliders whenever the gesture recognition detects no intention to grab.|

## Methods
|Type| Name | Description |
|---|---|---|
|-|UpdateDebugger()|Update both the Intention and Touch debugging. |
|-|UpdateIntention()|Update the debug visualization of the intention of the attached Grabscript.|
|-|UpdateTouch()|Update the debug visualization depending on the Touch scripts and debugMode.|
|-|SetDebugMode([PickupDebug](https://github.com/Adjuvo/SenseGlove-Unity/wiki/PickupDebug))|Change the debugMode to the desired PickupDebug via Code.|