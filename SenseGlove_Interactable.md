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

## Monobehaviour Extensions
These (protected) methods can be extended by a sub-class of the SenseGlove_Interactable to create its desired behaviour.
They are called from the SenseGlove_Interactable script after minor checks, and are optional extensions because they are virtual.

||Name|Description|
|---|---|---|
|(v)|HandleAwake()|Awake runs before all objects have been setup.|
|(v)|HandleStart()|Use this for initialization.|
|(v)|HandleUpdate()|Update is called once per frame.|
|(v)|HandleFixedUpdate()|FixedUpdate is called every time the physics are calculated, which can be adjusted in the Project Settings > Time.|
|(v)|HandleLateUpdate()|LateUpdate is also called once per frame, but only after all Update() functions have been processed.|
|(v)|HandleQuit()|Called when the application shuts down.|
