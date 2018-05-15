An Interactable object that rotates around a specified axis. It does so using LocalEulerAngles.

## Properties
||Name|Description|
|---|---|---|
|bool|isInteractable|Indicates if this object can be interacted with at this moment.|
|Transform|hingePoint|The point / object around which the object pivots.|
|MovementAxis|hingeAxis|The (local) axis of the hingePoint around which this dial pivots.|
|bool|useLimits|Whether the dial is limited in a ny direction or not.|
|float|minAngle|The minimum angle of the dial (in degrees), when using limits |
|float|maxAngle|The maximum angle of the dial (in degrees), when using limits |

## Methods
||Name|Description|
|---|---|---|
||BeginInteraction(SenseGlove_PhysGrab)|Start the interaction with a specified grabscript.|
||FollowInteraction()|Move rotate along the hingeAxis.|
||EndInteraction(SenseGlove_PhysGrab)|Release the dial.|
|float|GetAngle()|Retrieve the angle (in degrees) of the dial, relative to its starting position|
||SetAngle(float)|Set the angle of the dial, in degrees. Also calls ValidateAngle(float)|
|float|ValidateAngle(float)|Returns an angle that is normalized in the -180 .. 180 range, and clamped between this Dial's minAngle and maxAngle if useLimits is set to true.|
|s Vector3|GetAxis(MovementAxis)|Retrieve a Vector3 representation of this dial's local rotation axis.|
|s int|GetAngleIndex(MovementAxis)|Retrieve the index (x, y or z) of the movementAxis. Used to access the correct Vector3 indices.|

## Events
||Name|Description|
|---|---|---|
||DialGrabbed|Fires when the dial is grabbed.|
||DialReleased|Fires when the dial is released.|
