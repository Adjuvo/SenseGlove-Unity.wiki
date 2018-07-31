*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Controls*

Creates a zone that extends its SenseGlove_Interactable methods to other objects, essentially creating a handle for (multiple) other Interactables.

## Properties
||Name|Description|
|---|---|---|
|bool|isInteractable|Indicates if this object can be interacted with at this moment. If set to false, no methods are passed along.|
|SenseGlove_Interactable[]|connectedTo| The Interactables that this Grabzone is connected to.|

## Methods
||Name|Description|
|---|---|---|
|bool|ConnectTo(SenseGlove_Object)|Connect a new Interactable to this GrabZone. Returns true if succesful.|
||BeginInteraction(SenseGlove_PhysGrab)|Call the BeginInteraction() method of all connected SenseGlove_Interactables.|
||FollowInteraction()|Call the UpdateInteraction() method of all connected SenseGlove_Interactables.|
||EndInteraction(SenseGlove_PhysGrab)|Call the EndInteraction() method of all connected SenseGlove_Interactables.|
||ResetObject()|Call the ResetObject() method of all connected SenseGlove_Interactables.|