Physics-Based Grabbing using Colliders.

## Properties
||Name|Description|
|---|---|---|
||trackedGlove|An optional reference to a SenseGlove_Object, which increases the precision of the grab detection by checking the joint angles|
||grabReference|When an object is picked up, this GameObject (Typically the wrist) is used as a reference for its movement / parent / fixedJoint.|
||thumbFingerCollision|Determines if the grabscript interacts with objects between the thumb and at least one finger.|
||fingerPalmCollision|Determines if the grabscript interacts with objects between the hand palm and at least one finger.|

## Methods
||Name|Description|
|---|---|---|
||SetupColliders(Collider[], Collider)|Setup the PhysGrab script with one collider per finger.|
||SetupColliders(Collider[][], Collider)|Setup the PhysGrab script with multiple colliders for each finger.|
||SetupColliders(SenseGlove_Touch[], Collider)|Setup with one collider per finger, with predefined SenseGlove Scripts (mostly for internal use).|
||SetupColliders(SenseGlove_Touch[][], Collider)|Setup with multiple colliders for each finger, with predefined SenseGlove Scripts (mostly for internal use).|
||CleanUpColliders(bool)|Remove the SenseGlove scripts from this grabscripts colliders. Optionally also removes the colliders themselves.|
||GrabObject(SenseGlove_Interactable)|Have the SenseGlove_PhysGrab pick up the specified SenseGlove_Object.|
||CanPickup()|Check if this grabscript can actually pick up objects.|
||ManualRelease(float)|Force this grabscript to release the object it is holding, if any. Have it wait a specified amount of time before it can pick up objects again.|
||GetVelocity()|Retrieve the vecocity of the grabReference in Vector3 notation.|


