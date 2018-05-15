An Interactable object that only moves along a specified axis

## Properties
||Name|Description|
|---|---|---|
||isInteractable|Indicates if this object can be interacted with at this moment.|


## Methods
||Name|Description|
|---|---|---|
||BeginInteraction(SenseGlove_PhysGrab)|Start the interaction with a specified grabscript.|
||FollowInteraction()|Move along the moveDirection to the SenseGlove_Grabscript that holds the drawer.|
||EndInteraction(SenseGlove_PhysGrab)|Release the drawer.|


## Events
||Name|Description|
|---|---|---|
||DrawerOpened|Fires when the drawer reaches its maximum move distance.|
