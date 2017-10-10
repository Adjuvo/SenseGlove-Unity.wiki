Extends the [SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable). Represents an object that can be picked up and thrown.

## Properties
||Name|Description|
|---|---|---|
||isInteractable|Indicates if this object can be interacted with at this moment.|
||canTransfer|Determines if this object can be picked up by another SenseGlove_Grabscript while already being held.|
||physicsBody|The Rigidbody used by this object. If no physicsBody is assigned, the script will automatically try to assign the Rigidbody connected to its GameObject.|

## Methods
||Name|Description|
|---|---|---|
||BeginInteraction(SenseGlove_PhysGrab)|Pick up this GameObject using the specified GrabScript. This object will retain its relative orientation and position to the grabReference of the specified GrabScript.|
||FollowInteraction()|Called by the SenseGlove_PhysGrab just after it has updated. Ensures that this object always uses the latest reference.|
||EndInteraction(SenseGlove_PhysGrab)|(Manually) Drop this object and return its isKinematic and useGravity properties to before it was picked up.|
||ResetObject()|Reset this object to its original position and orientation.|