*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Interactions](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Interaction-Scripts)*

*Namespace : UnityEngine / Parent Class : [SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable)*

## Description

An object that can be picked up and dropped by the [SenseGlove](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabScript).


## Properties
||Name|Description|
|---|---|---|
|[GrabType](https://github.com/Adjuvo/SenseGlove-Unity/wiki/GrabType)|pickupType|The way that the object(s) will be attached to any [GrabScript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabScript). Choose between "Parent", "FixedJoint" or "Follow".|
|[AttachType](https://github.com/Adjuvo/SenseGlove-Unity/wiki/AttachType)|attachMethod|The way in which the grabable is placed in the virtual hand. Can be set to snap to a specific location.|
|Transform|snapRefrence|If this object has an `AttachType` of `SnapToAnchor`, this transform is used as a refrence.|
|bool|canTransfer|Determines if this object can be picked up by another SenseGlove_Grabscript while already being held.|
|Transform|pickupReference|(Optional) The actual transform that will be picked up by the SenseGlove_Grabscript assigned to this interactable. If none is assigned, it defaults to the Transform of this object.|
|Rigidbody|physicsBody|The Rigidbody used by this object's pickupReference. If no physicsBody is assigned, the script will automatically try to assign the Rigidbody connected to its GameObject.|

## Methods
|Type|Name|Description|
|---|---|---|
|bool|IsGrabbed()|Check if this object is being grabbed by a grabscript [obsolete, to be replaced with SenseGlove_Interactable.IsInteracting().]|
|-|CheckPickupRefrence()|Check the PickupReference of this Grabable.|
|-|SaveRBParameters()|Store the RigidBody parameters of this Grabable |
|Transform|GetOriginalParent()|Retrieve this object's original transfrom.Parent, _before_ it was picked up.|
|-|SetOriginalParent(Transform)|Set the object's original parent, which will be restored after the EndInteraction() method is called.|
|bool[]|GetRBProps()|Retrieve the useGravity and isKinematic properties of this object's physicsBody, _before_ it was picked up by a grabscript, in that order.|
|-|SetRBProps(bool, bool)|Set the useGravity and isKinematic properties of this object's physicsBody, which will be applied after the EndInteraction() is called.|
|-|ZeroVelocity()|Set the velocity and angular velocity of this object's physicsBody to [0, 0, 0].|
|-|SetCollision(bool)|Enable/Disable rigidbody collision of this Grabable|
|-|ConnectJoint(Rigidbody)|Create a FixedJoint between this object's rigidBody and the one passed as a parameter.|
|-|BreakJoint()|Break the FixedJoint that this Grabable might have with a grabscript.|


# Inherited Members

## Properties
|Type|Name|Description|
|---|---|---|
|bool|fingerThumb|This object can be picked up between a thumb and finger collider.|
|bool|fingerPalm|This object can be picked up between the palm collider and a finger (including the thumb).|
|[ReleaseMethod](https://github.com/Adjuvo/SenseGlove-Unity/wiki/ReleaseMethod)|releaseMethod|Determines special conditions that must be fulfilled to release this object.|

## Methods
|Type|Name|Description|
|---|---|---|
|(v) -|SetInteractable(bool)|Sets the object to be interactable (or not).|
|(v) bool|CanInteract()|Check if this object can be interacted with at this moment.|
|(v) bool|WithinBounds()|Check if this object is still within acceptable distance of the grabscript.|
|-|BeginInteraction(SenseGlove_GrabScript, bool)|Begin the interaction with a specific GrabScript, with an optional 'fromExternal' flag that tells the script that the function comes from something other than a GrabScript.|
|-|EndInteraction(SenseGlove_GrabScript, bool)|(Manually) End the interaction with a specific GrabScript, with an optional 'fromExternal' flag that tells the script that the function comes from something other than a GrabScript.|
|(v) -|UpdateInteraction()|Called by the SenseGlove_GrabScript just after it has updated its own position. Ensures that this object always uses the latest reference.|
|(v) -|ResetObject()|Reset this object to its original state, position and rotation.|
|(v) -|SaveTransform()|Save the current "state" (position, rotation, rigid body states) of this interactable, to which it will return when `ResetObject` is called.|
|SenseGlove_GrabScript|GrabScript|Access the grabscript that is currently interacting with this object.|
|(v) bool|IsInteracting()|Check if this object is being interacted with.|
|(v) bool|InteractingWith(SenseGlove_GrabScript)|Check if this Interactable is (already) interacting with a specified grabscript.|
|(v) bool|EndInteractAllowed()|Check if this interactable allows a grabScript to end an interaction, based on its interaction parameters.
|-|TouchedBy([SenseGlove_Touch](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Touch))|Called by SenseGlove_Touch when it touches an interactable. Informs this Interactable that it is being touched.|
|-|TouchedBy([SenseGlove_Touch](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Touch))|Called by SenseGlove_Touch when it touches an interactable. Informs this Interactable that it is no longer being touched|

## Events
|Type|Name|Description|
|---|---|---|
|(e)|[InteractionBegun](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SG_InteractionArgs)|Fires after this interactable begins an interaction with a specific Grabscript.|
|(e)|[InteractionEnded](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SG_InteractionArgs)|Fires after this interactable ends an interaction with a specific GrabScript.|
|(e)|ObjectReset|Fires when this Object is reset to its original position.|
|(e)|Touched|Fires when this Interactable is first touched by a Sense Glove_Touch collider.|
|(e)|UnTouched|Fires when all colliders have stopped touching this Interactable.|


# Examples
(W.I.P.)
