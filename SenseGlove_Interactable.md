Represents an object that a SenseGlove Grabscript can interact with.

## Properties
||Name|Description|
|---|---|---|
||isInteractable|Indicates if this object can be interacted with at this moment.|

## Methods
||Name|Description|
|---|---|---|
|(a)|BeginInteraction(SenseGlove_PhysGrab)|Begin the interaction with a specified GrabScript|
|(a)|FollowInteraction()|Called by the SenseGlove_PhysGrab just after it has updated. Ensures that this object always uses the latest reference.|
|(a)|EndInteraction(SenseGlove_PhysGrab)|(Manually) End the interaction with this GrabScript.|
|(a)|ResetObject()|Reset this object to its original state.|