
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
||RescaleHand(float[][][])|Rescale the hand lengths after the last Calibration step, using the raw GloveData from the DLL.|
||RescaleHand(float[][])|Resize the hand using new fingerLengths, as retrieved from a FingerCalibrationFinished event.|
||UpdateGlove(SenseGlove_Data)|Update all glove positions based on the latest data taken from the trackedGlove, but only if the gloveGroup is active in the heirarchy.|
||UpdateHand(SenseGlove_Data)|Update all hand positions based on the latest data taken from the trackedGlove, but only if the handGroup is active in the heirarchy.|
||UpdateWrist(SenseGlove_Data)|pdate the Wrist with the latest data from the trackedGlove. Includes conversion from Right- handed coordinate system to the Unity left handed coordinate system.|
||CalibrateWrist()|Align the wrist with the orientation of the foreArm.|
||GetTrackingOffset()|Access the offset between the trackedObject and this wireframe.|
||GetTrackingRotation()|Access the difference in rotation between the trackedobject and this wireframe.|
||SetAnchor(Vector3, Quaternion)|Set the anchor position and -rotation of the Wireframe relative to the trackedObject.|
||SetGlove(bool)|Enable / Disable the rendering of the Glove. |
||SetHand(bool)|Enable / Disable the rendering of the Hand Model.|