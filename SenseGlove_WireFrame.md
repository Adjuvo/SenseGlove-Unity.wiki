
## Properties
||Name|Description|
|---|---|---|
||trackedGlove|The SenseGlove_Object that this Wireframe takes its data from.|
||trackedObject|The Object that the WireFrame will connect to on Awake().|
||anchorPoint|Which of the models the trackedObject connects to.|
||wrist|The GameObject containing the Hand- and Glove models.|
||foreArm|The GameObject containing the foreArm model(s).|
||gloveGroup|The parent of the glovePositions, used to turn the hand model on- or off.|
||handGroup|The parent of the handPositions, used to turn the hand model on-or off.|
||gloveBase|The base model which is duplicated and adapted to represent a section of the Glove.|
||handBase|The base model which is duplicated and adpted to represent a phalange of the hand.|
||preview|The preview model(s), which will be destroyed on startup.|
||palmCollider|Collider for the hand palm.|

## Methods
||Name|Description|
|---|---|---|
||StartTracking(GameObject)|Attach the Wireframe model, in its current position, to another GameObject.|
||SetupComplete()|Check whether or not this glove has completed its setup.|
||RescaleHand(float[][][])|d|
||RescaleHand(float[][])|d|
||UpdateGlove(SenseGlove_Data)|d|
||UpdateHand(SenseGlove_Data)|d|
||UpdateWrist(SenseGlove_Data)|d|
||CalibrateWrist()|d|
||GetTrackingOffset()|d|
||GetTrackingRotation()|d|
||SetAnchor(Vector3, Quaternion)|d|
||SetGlove(bool)|d|
||SetHand(bool)|d|