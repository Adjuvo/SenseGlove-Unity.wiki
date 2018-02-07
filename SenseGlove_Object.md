The SenseGlove_Object script uses several classes within [the DLL](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGloveCs-Library) access the data from a Sense Glove. It also ensures that all resources and connections are properly disposed of when the program shuts down again. No matter your application, you will most likely use this script.

![SenseGlove_Object as shown in the inspector](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/SenseGlove_Object.png?raw=true)

Drag this script into your scene, and you can access a single Sense Glove’s data: Every `Update()`, this class retrieves the latest variables, such as joint angles and battery level. 

You can find its source code [here](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/SenseGlove/Scripts/SenseGlove_Object.cs).

## Properties
||Name | Description |
|---| --- | --- |
|bool|connectOnStartUp|Determines if this SenseGlove_Object will attempt to connect on startup, or wait until the RetryConnection method is called.|
|ConnectionMethod|connectionMethod|The logic used to connect to this SenseGlove. Its default value is FindNextGlove, which will have the SenseGlove_Object connect to the first unconnected glove, if any are available.|
|string|address|The address of this glove (as found in the Device Manager) to which this SenseGlove is connected. It is always set to the correct value during each Update().|
|bool|isRight| Determines if the glove connected to this SenseGlove_Object is a left or right hand. It is always set to the correct value during each Update().|
|UpdateLevel|updateTo|Determines up to which level the Kinematic Model is updated. Setting it to a lower level increases performance.|
|bool|updateWrist|Determines whether or not the wrist should be updated.|
|GameObject|foreArm|(Optional) The GameObject representing a foreArm. The wrist can be calibrated to align with its X-axis.|
|SolveType|solver|The way in which the joint angles of the hand are calculated.|
|bool|limitFingers|Determines whether the fingers are contrained within natural limits.|
|bool|limitWrist|Determine whether or not the relative wrist orientation is constained to natural limits.|
|CalibrationType|calibrationMethod|Choose between automatic, semi-automatic or manual calibration methods.|
|bool|async|Offload the (intenive) calibration calculations to a worker thread.|

## Methods
||Name | Description |
|---| --- | --- |
||Disconnect()|Disconnect the glove and stop updating until the RetryConnection is called. This allows a developer to change the communication variables before calling the RetryConnection method again.|
||RetryConnection()|Disconnect and retry the connecting to the SenseGlove, such as when a different glove is connected or when the (manual) connection is lost. |
|bool|GloveReady()|Check if this glove's setup is completed. A.k.a. The glove is loaded.|
|GloveData|GetGloveData()|Retrieve the unconverted (raw) GloveData of this SenseGlove|
|SenseGlove_Data|GloveData()|Retrieve the GloveData of this SenseGlove, which has been converted to Unity Variables.|
|SenseGlove|GetSenseGlove()|Retrieve the SenseGlove Object, which can be used for calibration or connection purposes.|
||SetupWrist()|Manually assign IMU Correction for old firmware versions.|
||StartCalibration(bool[], bool, bool, bool)|Initialize Calibration of the chosen fingers and the chosen complexity|
||NextCalibrationStep(KeyCode)|Perform the next calibration step of the fingers. If we are not already calibrating, start the calibration!|
||CancelCalibration()|Reset the Calibration of the glove if, for instance, something went wrong.|
|float[][]|GetFingerLengths()| Retrieve the finger lengths used by this SenseGlove. Returns a 5x3 array which contains the Proximal-, Medial-, and Distal Phalange lengths for each finger, in that order. Returns an empty array if unsuccesful.|
||SetFingerLengths(float[][])| Set the finger lengths used by this sense glove as a 5x3 array, which contains the Proximal-, Medial-, and Distal Phalange lengths for each finger, in that order.|
|Vector3[]|GetStartJointPositions()|Get the positions of the starting finger joints, the CMC or MCP joints.|
||SetStartJointPositions(Vector3[])|Set the positions of the starting finger joints, the CMC or MCP joints.|
||CalibrateWrist()| Calibrate the Wrist, based on the orientation of the foreArm property.|
|bool|HasFunction(GloveFunction)|Verify if this SenseGlove has a particular functionality (buzz motors, haptic feedback, etc)|

## Events
|| Name | Description |
|---| --- | --- |
||OnGloveLoaded|Occurs when the SenseGlove_Object has connected to the Sense Glove, and all glove-related data has been retrieved from the device.|
||OnCalibrationFinished|Occurs when the finger calibration is finished. Passes the new finger length and joint positions as arguments.|