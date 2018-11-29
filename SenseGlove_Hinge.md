*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Interaction](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Interaction-Scripts)*

*Namespace : UnityEngine / Parent Class : [SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable)*

## Description

Represents an Interactable that can rotate around a specified point and axis. Used to extend doors and levers. 

See also: [SenseGlove_Door](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Door)

## Properties
|Type|Name|Description|
|---|---|---|
|Transfrom|hingePoint|The point / object around which the object pivots.|
|[MovementAxis](https://github.com/Adjuvo/SenseGlove-Unity/wiki/MovementAxis)|hingeAxis|The (local) axis of the hingePoint around which this dial pivots.|
|HingeJoint|hingeJoint|The (optional) physics-based hingejoint that controls the hinge's movement when not interacting.|
|bool|autoSetup|Set to true if you want the Sense Glove to be automatically set up. False to stop the SenseGlove from messign with your script(s).|
|float|minAngle|The minimum hinge angle, in degrees|
|float|maxAngle|The maximum hinge angle, in degrees|
|List<[SenseGlove_GrabZone](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabZone)>|handles|The handles connected to this Interactable.|

## Methods
|Type|Name|Description|
|---|---|---|
|-|SetupHinge()|Setup the hinge with the chosen options and verify them.|
|-|StopPhysicsBody()|Stop the hinge body's movement before setting the angle(s).|
|-|SetAngle(float)|Set the hinge angle to the desired value (in degrees), using its localRotation.|
|float|GetHingeAngle()|Retrieve the local rotation angle of the hingePoint|
|float|GetHingeAngle(Vector3)|Retrieve the angle that the hinge should face to reach the chosen (absolute) position.|
|float|HingeRatio()|Retrieve the ratio (0 .. 1) of this Hinge Joint, from minAngle (0) to maxAngle (1). Used for events / animations.|

# Inherited Methods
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
|(v) bool|EndInteractAllowed()|Check if this interactable allows a grabScript to end an interaction, based on its interaction parameters.|
|-|TouchedBy([SenseGlove_Touch](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Touch))|Called by SenseGlove_Touch when it touches an interactable. Informs this Interactable that it is being touched.|
|-|TouchedBy([SenseGlove_Touch](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Touch))|Called by SenseGlove_Touch when it touches an interactable. Informs this Interactable that it is no longer being touched|

## Events
||Name|Description|
|---|---|---|
|(e)|[InteractionBegun](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SG_InteractionArgs)|Fires after this interactable begins an interaction with a specific Grabscript.|
|(e)|[InteractionEnded](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SG_InteractionArgs)|Fires after this interactable ends an interaction with a specific GrabScript.|
|(e)|ObjectReset|Fires when this Object is reset to its original position.|
|(e)|Touched|Fires when this Interactable is first touched by a Sense Glove_Touch collider.|
|(e)|UnTouched|Fires when all colliders have stopped touching this Interactable.|

# Intended Use
(W.I.P.)

# Examples
(W.I.P.)