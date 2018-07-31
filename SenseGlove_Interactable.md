*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Interactions*

Represents an object that a [SenseGlove_Grabscript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Grabscript) can interact with.

Parent Class : [Monobehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)

## Properties
|Type|Name|Description|
|---|---|---|
|bool|isInteractable|Indicates if this object can be interacted with at this moment.|
|bool|fingerThumb|This object can be picked up between a thumb and finger collider.|
|bool|fingerPalm|This object can be picked up between the palm collider and a finger (including the thumb).|

## Methods
|Type|Name|Description|
|---|---|---|
|(a)|BeginInteraction(SenseGlove_PhysGrab)|Begin the interaction with a specified GrabScript|
|(a)|FollowInteraction()|Called by the SenseGlove_PhysGrab just after it has updated. Ensures that this object always uses the latest reference.|
|(a)|EndInteraction(SenseGlove_PhysGrab)|(Manually) End the interaction with this GrabScript.|
|(v)|ResetObject()|Reset this object to its original state, position and rotation.|
|(v)|SaveTransform()|Save the current "state" (position, rotation, rigid body states) of the Interactable, to which it will return when ResetObject is called.|
|SenseGlove_GrabScript|GrabScript()|Access the grabscript that is currently interacting with this object.|
|bool|InteractingWith(SenseGlove_GrabScript)|Check if this Interactable is (already) interacting with a specified grabscript.|
|(v) bool|IsInteracting()|Check if this object is being interacted with.|
|(v) bool|CanEndInteraction()|Whether or not this object wants interaction to end.|