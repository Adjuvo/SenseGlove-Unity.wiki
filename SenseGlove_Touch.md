Uses colliders to detect which object(s) can be touched (and ultimately picked up) by a SenseGlove_PhysGrab Script.

## Properties
||Name|Description|
|---|---|---|
|Collider|touch|The collider used to check which GameObject is currently being touched.|

## Methods
||Name|Description|
|---|---|---|
|bool|IsTouching() IsTouching(GameObject) IsTouching(SenseGlove_Touch)|Check if this SenseGlove_Touch is touching any GameObject, a specific GameObject, or a GameObject of another SenseGlove_Touch.|
|GameObject|TouchObject()|Retrieve the object that is being touched by this script.|
|SenseGlove_Interactable|TouchedScript()|Retrieve the Interactable script if an object is currently being touched.|
||ClearTouchedObjects()|Clear the object currently touched by this script|
||SetSourceScript(SenseGlove_PhysGrab)|Set the parent grabscript of this pickup collider.|
|[SenseGlove_GrabScript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabScript)|GrabScript()|Retrieve the parent grabscript of this pickup collider.|
 