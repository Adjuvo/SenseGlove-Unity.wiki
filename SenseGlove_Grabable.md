*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Interactions*

Represents an object that can be picked up and optionally thrown.

Parent Class : [SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable)

## Properties
||Name|Description|
|---|---|---|
|bool|isInteractable|Indicates if this object can be interacted with at this moment.|
|bool|fingerThumb|This object can be picked up between a thumb and finger collider.|
|bool|fingerPalm|This object can be picked up between the palm collider and a finger (including the thumb).|
|PickUpType|pickupType|The way that the object(s) will be picked up by this GrabScript. Choose between "Parent", "FixedJoint" or "Follow".|
|AttachType|attachMethod|The way in which the grabable is placed in the virtual hand. Can be set to snap to a specific location.|
|bool|canTransfer|Determines if this object can be picked up by another SenseGlove_Grabscript while already being held.|
|Transform|pickupReference|(Optional) The actual transform that will be picked up by the SenseGlove_Grabscript assigned to this interactable. If none is assigned, it defaults to the Transform of this object.|
|Rigidbody|physicsBody|The Rigidbody used by this object's pickupReference. If no physicsBody is assigned, the script will automatically try to assign the Rigidbody connected to its GameObject.|

## Methods
||Name|Description|
|---|---|---|
||BeginInteraction(SenseGlove_PhysGrab)|Pick up this GameObject using the specified GrabScript. This object will retain its relative orientation and position to the grabReference of the specified GrabScript.|
||FollowInteraction()|Called by the SenseGlove_PhysGrab just after it has updated. Ensures that this object always uses the latest reference.|
||EndInteraction() EndInteraction(SenseGlove_PhysGrab, [bool])|(Manually) Drop this object and return its isKinematic and useGravity properties to before it was picked up.|
||ResetObject()|Reset this object to its original position and orientation.|
||ZeroVelocity()|Set the velocity and angular velocity of this object's physicsBody to [0, 0, 0].|
||ConnectJoint(Rigidbody)|Create a FixedJoint between this object's rigidBody and the one passed as a parameter.|
||BreakJoint()|Break the FixedJoint that this Grabable might have with a grabscript.|
||IsGrabbed()|Check if this object is being grabbed by a grabscript [obsolete, replaced with SenseGlove_Interactable.IsInteracting().]|
||GetRBProps()|Retrieve the useGravity and isKinematic properties of this object's physicsBody, _before_ it was picked up by a grabscript, in that order.|
||SetRBProps(bool, bool)|Set the useGravity and isKinematic properties of this object's physicsBody, which will be applied after the EndInteraction() is called.|
||GetOriginalParent()|Retrieve this object's original transfrom.Parent, _before_ it was picked up.|
||SetOriginalParent(Transform)|Set the object's original parent, which will be restored after the EndInteraction() method is called.|

## Events
||Name|Description|
|---|---|---|
||ObjectGrabbed|Fires when the object is grabbed, after all grab properties have been applied.|
||ObjectReleased()|Fires when the object is released, after all properties have been restored.|
||ObjectReset()|Fired when the Object is reset, before any properties are restored.|