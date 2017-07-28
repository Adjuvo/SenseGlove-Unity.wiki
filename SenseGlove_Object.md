The SenseGlove_Object script uses several classes within the DLL access the data from a SenseGlove. No matter your application, you will most likely use this script.
Drag this script into your scene, and you can access a single SenseGlove’s data: Every Update(), this class retrieves the latest data, such as joint angles and battery level. It also ensures that all resources and connections are properly disposed of when the program shuts down again.

## Properties
|| Name | Description |
|---| --- | --- |
|+bool|connectOnStartUp|Determines if this SenseGlove_Object will attempt to connect on startup, or wait until the RetryConnection method is called.|
|+ConnectionMethod|connectionMethod|The logic used to connect to this SenseGlove. Its default value is FindNextGlove, which will have the SenseGlove_Object connect to the first unconnected glove, if any are available.|
|+string|address|The address of this glove (as found in the Device Manager) to which this SenseGlove is connected. It is always set to the correct value during each Update().|
|+bool| isRight | Determines if the glove connected to this SenseGlove_Object is a left or right hand. It is always set to the correct value during each Update().|
|+UpdateLevel|updateTo|Determines up to which level the Kinematic Model is updated. Setting it to a lower level increases performance.|
|+bool|updateWrist|Determines whether or not the wrist should be updated.|
|+GameObject|foreArm|(Optional) The GameObject representing a foreArm. The wrist can be calibrated to align with its X-axis.|
|+bool|limitFingers|Determines whether the fingers are contrained within natural limits.|
|+bool|limitWrist|Determine wheter or not the relative wrist orientation is constained to natural limits.|

## Methods
|| Name | Description |
|---| --- | --- |
|+|Disconnect()|Disconnect the glove and stop updating until the RetryConnection is called. This allows a developer to change the communication variables before calling the RetryConnection method.|
|+|RetryConnection()|d|
|+|GloveReady()|d|
|+|GloveData()|d|
|+|GetSenseGlove()|d|
|+|SetupWrist()|d|
|+|StartCalibration()|d|
|+|NextCalibrationStep()|d|
|+|CancelCalibration()|d|
|+|NextCalibrationStep|d|
|+|GetFingerLengths()|d|
|+|SetFingerLengths()|d|
|+|GetStartJointPositions()|d|
|+|SetStartJointPositions()|d|
|+|CalibrateWrist|d|
|+|HasFunction()|d|
|+|n()|d|


## Events
|| Name | Description |
|---| --- | --- |
|+|OnGloveLoaded|Occurs when the SenseGlove_Object has connected to the Sense Glove, and all glove-related data has been retrieved from the device.|
|+|OnCalibrationFinished|Occurs when the finger calibration is finished. Passes the new finger length and joint positions as arguments.|