An Interactable object that rotates along a specified local axis.

## Properties
||Name|Description|
|---|---|---|
||isInteractable|Indicates if this object can be interacted with at this moment.|
|Transform|hingePoint|The point around which the hinge moves.|
|MovementAxis|hingeAxis|The axis of the hingepoint around which the hinge moves.|
|HingeJoint|hingeJoint|The (optional) physics-based hingejoint that controls the hinge's movement when not interacting.|
|bool|autoSetup|Set to true if you want the Sense Glove to be automatically set up. False to stop the SenseGlove from messign with your script(s).|
|float|minAngle|The minimum hinge angle, in degrees|
|float|maxAngle|The maximum hinge angle, in degrees|
|List<SenseGlove_GrabZone>|handles|The handles connected to this Interactable.|

## Methods
||Name|Description|
|---|---|---|
||BeginInteraction(SenseGlove_PhysGrab)|Start the interaction with a specified grabscript.|
||FollowInteraction()|Rotate along the hinge.|
||EndInteraction(SenseGlove_PhysGrab)|Release the drawer.|
||SetInteractable(bool)|Set this drawer and its handles to active / inactive.|
||SetupHinge()|Setup the hinge with the chosen options and verify them.|
||StopPhysicsBody|Stop the hinge body's movement before setting the angle(s).|
||SetAngle(float)|Set the hinge angle to the desired value (in degrees), using its localRotation.|
|float|GetHingeAngle()|Retrieve the local rotation angle of the hingePoint|
|float|GetHingeAngle(Vector3)|Retrieve the angle that the hinge should face to reach the chosen (absolute) position.|

## Events
||Name|Description|
|---|---|---|
||DoorClosed|Not yet implemented.|
||DoorOpened|Not yet implemented.|