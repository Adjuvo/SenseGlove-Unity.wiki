A superclass that contains all shared methods and properties for grabscripts using the SenseGlove. In doing so, gesture-based, physics-based, and even custom grabscripts can all interact with [SenseGlove_Interactable ](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable) scripts.

## Subclasses
-    [SenseGlove_PhysGrab](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_PhysGrab)
-    [SenseGlove_GestGrab](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GestGrab)

## Properties
||Name|Description|
|---|---|---|
||senseGlove|The Sense Glove connected to this physics-based grabscript, used for gesture recognition, etc.|
||handModel|An optional SenseGlove_Handmodel connected to this Grabscript.|
||grabReference|When an object is picked up, this GameObject (Typically the wrist) is used as a reference for its movement.|
||pickupMethod|The way that the object(s) will be picked up by this GrabScript.|

## Methods
||Name|Description|
|---|---|---|
||GetVelocity()|Retrieve the (x,y,z) velocity of this grabscript's grabReference.|
|a|Setup()|Run setup on this grabscript; creating and/or resizing the proper colliders etc.|
|a|ManualRelease([float])|Force this grabscript to release the object(s) is it currently holding, if any. Optionally specify the time before it can pick up objects again.|
|a|CanInteract()|Check if the settings on this GrabScript allow it to actually interact with other objects (check if all grab options are disabled.)|
|a|CanPickUp()|Returns an array of GameObjects that this SenseGlove_grabscripts can pick up. Can be used for internal logic or to highlight interactables.|
|a|GetPalm()|Deprecated: Retrieve the palm collider of a physics based grabscript.|