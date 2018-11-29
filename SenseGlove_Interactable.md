*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Interactions](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Interaction-Scripts)*

*Namespace : UnityEngine / Parent Class : [Monobehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

## Description
Represents an object that a [SenseGlove_Grabscript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Grabscript) can interact with. Extended by most of the Interaction scripts.

See also: [SenseGlove_Grabable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Grabable), [SenseGlove_Dial](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Dial), [SenseGlove_Drawer](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Drawer), [SenseGlove_Hinge](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Hinge), [SenseGlove_GrabZone](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabZone)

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

# Implementation

In order to implement an interactable, it is necessary to implement two abstract methods: 

`protected abstract bool InteractionBegin(SenseGlove_GrabScript grabScript, bool fromExternal);`

`protected abstract bool InteractionEnd(SenseGlove_GrabScript grabScript, bool fromExternal);`

These methods are called when the `BeginInteraction`and `EndInteraction` Methods are called. If these methods return true, the `InteractionBegun` and `InteractionEnded` events are fired.
