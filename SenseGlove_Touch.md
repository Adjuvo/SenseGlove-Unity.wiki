Uses colliders to detect which object(s) can be touched (and ultimately picked up) by a Sense Glove.
Changing the OnTriggerstay() method in this script will allow a developer to determe exactly which types of GameObject the SenseGlove_Physgrab can pick up.

## Properties
||Name|Description|
|---|---|---|
||touch|The collider used to check which GameObject is currently being touched.|
||touchedObject|The GameObject that this touch script is currently touching.|


## Methods
||Name|Description|
|---|---|---|
||IsTouching() IsTouching(GameObject)|Check if this SenseGlove_Touch is touching any GameObject or a specific GameObject.|
||TouchObject()|Retrieve the object that is being touched by this script.|
||TouchedScript()|Return the SenseGlov_Interactable script of the object this script is touching, if any.|
||SetSourceScript(SenseGlove_PhysGrab)|Set the parent grabscript of this pickup collider.|
||GrabScript()|Retrieve the parent grabscript of this pickup collider.|
||CreateDebugObject(Color)|Create a new model based on this touchscript's collider, to show when it touches something.|
||SetDebug(bool)|Turn this touchscript's debug model on or off.|
||SetDebugLevel(pickupDebug)|Determine when this touchscript's debug model is turned on.|
 