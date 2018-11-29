*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Interaction](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Interaction-Scripts)*

*Namespace : UnityEngine / Parent Class : [SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable)*

## Description

A knob that can be twisted along its axis. Used in intricate button panels. As opposed to the [SenseGlove_Hinge](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Hinge), it relies on the user rotating their wrist, rather than moving their hand up- and down.

## Properties
|Type|Name|Description|
|---|---|---|
|Transfrom|hingePoint|The point / object around which the object pivots.|
|[MovementAxis](https://github.com/Adjuvo/SenseGlove-Unity/wiki/MovementAxis)|hingeAxis|The (local) axis of the hingePoint around which this dial pivots.|
|bool|useLimits| Whether the dial is limited in a ny direction or not.|
|float|minAngle|The minimum angle of the dial, when using limits.|
|float|maxAngle| The maximum angle of the dial, when using limits.|

## Methods
|Type|Name|Description|
|---|---|---|
|float|GetAngle()|Retrieve the latest angle of the dial|
|float|SetAngle(float)|Set the angle of the dial manually. Returns the angle that was set. (It may differ due to the Limits)|
|float|ValidateAngle(float)|Validate the dial angle before applying it.|
|(s) Vector3|GetAxis([MovementAxis](https://github.com/Adjuvo/SenseGlove-Unity/wiki/MovementAxis))|Retrieve a Vector3 representation of this dial's local rotation axis.|
|(s) int|AngleIndex([MovementAxis](https://github.com/Adjuvo/SenseGlove-Unity/wiki/MovementAxis))|Retrieve the index (x, y or z) of the movementAxis.|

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
The SenseGlove_Dial is used when an interaction calls for a rotation where the hand is placed very close to the pivot point, where a position-based approach would be unreliable.
