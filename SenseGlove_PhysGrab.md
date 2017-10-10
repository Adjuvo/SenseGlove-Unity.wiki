A Physics-Based Grab script that uses Colliders te determine when to pick something up. It can only be attached to a GameObject that also has a SenseGlove_Object attached.

## Properties
||Name|Description|
|---|---|---|
||senseGlove|The Sense Glove connected to this physics-based grabscript, used for gesture recognition, etc.|
||handModel|An optional SenseGlove_Handmodel connected to this Grabscript.|
||grabReference|When an object is picked up, this GameObject (Typically the wrist) is used as a reference for its movement.|
||pickupMethod|The way that the object(s) will be picked up by this GrabScript.|
||||
||thumbFingerCollision|Determine if the grabscript interacts with objects between the thumb and at least one finger.|
||fingerPalmCollision|Determines if the grabscript interacts with objects between the hand palm and at least one finger.|
||fingerMCPCollision|Determines if the grabscript interacts with objects between its fingertip and its mcp joint.|
||||
||thumbColliders||
||thumbColliders||
||thumbColliders||
||palmCollider|The collider that is used to detect hand palm colisions.|

## Methods
||Name|Description|
|---|---|---|
||GetVelocity()|Retrieve the (x,y,z) velocity of this grabscript's grabReference.|
|a|Setup()|Run setup on this grabscript; creating and/or resizing the proper colliders etc.|
|a|ManualRelease([float])|Force this grabscript to release the object(s) is it currently holding, if any. Optionally specify the time before it can pick up objects again.|
|a|CanInteract()|Check if the settings on this GrabScript allow it to actually interact with other objects (check if all grab options are disabled.)|
|a|CanPickUp()|Returns an array of GameObjects that this SenseGlove_grabscripts can pick up. Can be used for internal logic or to highlight interactables.|
|a|GetPalm()|Deprecated: Retrieve the palm collider of a physics based grabscript.|

