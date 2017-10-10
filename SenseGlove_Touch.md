Uses colliders to detect which object(s) can be touched (and ultimately picked up) by a Sense Glove.
Changing the OnTriggerstay() method in this script will allow a developer to determe exactly which types of GameObject the SenseGlove_Physgrab can pick up.

## Properties
||Name|Description|
|---|---|---|
||touch|The collider used to check which GameObject is currently being touched.|


## Methods
||Name|Description|
|---|---|---|
||IsTouching(GameObject)|Check if this SenseGlove_Touch is touching this GameObject.|
||TouchObject()|Retrieve the object that is being touched by this script.|
||SetSourceScript(SenseGlove_PhysGrab)|Set the parent grabscript of this pickup collider.|
||GrabScript()|Retrieve the parent grabscript of this pickup collider.|
 