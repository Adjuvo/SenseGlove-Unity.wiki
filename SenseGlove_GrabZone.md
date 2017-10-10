Acts as wrapper for Handles or other simple UI elements. Basically triggers the Begin, Follow and End interaction on external objects.

## Properties
||Name|Description|
|---|---|---|
||isInteractable|Indicates if this object can be interacted with at this moment.|
||connectedTo| The Interactables that this Grabzone is connected to.|

## Methods
||Name|Description|
|---|---|---|
||BeginInteraction(SenseGlove_PhysGrab)|Call the BeginInteraction() method of all connected SenseGlove_Interactables.|
||FollowInteraction()|Call the UpdateInteraction() method of all connected SenseGlove_Interactables.|
||EndInteraction(SenseGlove_PhysGrab)|Call the EndInteraction() method of all connected SenseGlove_Interactables.|
||ResetObject()|Call the ResetObject() method of all connected SenseGlove_Interactables.|