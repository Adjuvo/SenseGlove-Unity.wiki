An Interactable object that only moves along a specified axis

## Properties
||Name|Description|
|---|---|---|
||isInteractable|Indicates if this object can be interacted with at this moment.|
||moveDirection|The axis along which this drawer moves. It is determined by the absolute rotation of the GameObject that has this script attached to is.|
||handles|The (optional) connected SenseGlove_Grabzones that make the handles of this drawer.|
||minDrawerDist|The minimum distance, in m, that the drawer cam move from its original position in the positive direction of its chosen axis.|
||maxDrawerDist|The maximum distance, in m, that the drawer cam move from its original position in the positive direction of its chosen axis.|

## Methods
||Name|Description|
|---|---|---|
||BeginInteraction(SenseGlove_PhysGrab)|Start the interaction with a specified grabscript.|
||FollowInteraction()|Move along the moveDirection to the SenseGlove_Grabscript that holds the drawer.|
||EndInteraction(SenseGlove_PhysGrab)|Release the drawer.|
||ResetObject()|Reset this drawer to its original position|
||SetMoveAxis(DrawerAxis)||
||IsClosed()|Check if the drawer is opened.|
||IsOpen()|Check if the drawer is closed.|
||ForceClosed()|Force the drawer to its closed position.|
||ForceOpen()|Force the drawer to its open position.|

## Events
||Name|Description|
|---|---|---|
||DrawerOpened|Fires when the drawer reaches its maximum move distance.|
||DrawerClosed|Fires when the drawer reaches its minimum move distance.|