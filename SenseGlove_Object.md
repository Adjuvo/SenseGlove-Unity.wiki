The *SenseGlove_Object* script uses several classes within [the DLL](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGloveCs-Library) access the data from a Sense Glove. It also ensures that all resources and connections are properly disposed of when the program shuts down again. No matter your application, you will most likely use this script.

![SenseGlove_Object as shown in the inspector](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/SenseGlove_Object.png?raw=true)

Drag this script into your scene, and you can access a single Sense Glove’s data: Every `Update()`, this class retrieves the latest variables, such as joint angles and battery level, which can be retrieved using the `GloveData()` command.

You can find its source code [here](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/SenseGlove/Scripts/SenseGlove_Object.cs).

## Properties
||Name | Description |
|---| --- | --- |
|**Communication Settings**|||
|bool|connectOnStartUp|Determines if this SenseGlove_Object will attempt to connect during Unity's `Start()` function, or wait until the `RetryConnection()` method is called.|
|ConnectionMethod|connectionMethod|The logic used to connect to this SenseGlove. Its default value is FindNextGlove, which will have the SenseGlove_Object connect to the first unconnected glove, if any are available. It can be set to connect to only left- or right hands.|
|string|address|The address of this glove (as found in the Device Manager) to which this SenseGlove is connected. If the connectionMethod is set to Hard-Coded, the object attempts to connect to this address.|
|bool|rightHand| Determines if the glove connected to this SenseGlove_Object is a left or right hand. It is always set to the correct value during each Update().|
|**Hand Model Settings**|||
|UpdateLevel|updateTo|Determines up to which level the Kinematic Model is updated, ranging from glove angles to hand positions.|
|bool|updateWrist|Determines whether or not the wrist is updated.|
|GameObject|foreArm|(Optional) The GameObject representing a foreArm. The wrist can be calibrated to align with its X-axis.|
|SolveType|solver|The way in which the joint angles of the hand are calculated.|
|bool|limitFingers|Determines whether the fingers are constrained within natural limits.|
|bool|limitWrist|Determine whether or not the relative wrist orientation is constained to natural limits.|
|**Calibration Settings**|||
|CalibrationType|calibrationMethod|Choose between automatic, semi-automatic or manual calibration methods.|
|bool|async|Whether or not to offload the (intenive) calibration calculations to a worker thread.|

## Methods
||Name | Description |
|---| --- | --- |
|**Connection Methods**|||
||Disconnect()|Disconnect the glove and stop updating until the RetryConnection is called. This allows a developer to change the communication variables before calling the RetryConnection method again.|
||RetryConnection()|Disconnect and retry the connecting to the SenseGlove, such as when a different glove is connected or when the (manual) connection is lost.|
|bool|GloveReady()|Check if this glove's setup is completed. a.k.a. The glove is loaded.|
|bool|SetupFinished()|**[Deprecated]** Check if this glove's setup is completed. a.k.a. The glove is loaded.|
|**Data Methods**|||
|GloveData|GetGloveData()|**[Deprecated]** Retrieve the unconverted (raw) GloveData of this SenseGlove|
|SenseGlove_Data|GloveData()|Retrieve the GloveData of this SenseGlove, which has been converted to Unity Variables.|
|SenseGlove|GetSenseGlove()|Retrieve the internal SenseGlove Object, for advanced users.|
|**Manual Calibration Methods**|||
||ResetFingers()|Return the finger lengths and joint positions back to their default values.|
|float[][]|GetFingerLengths()|Retrive the finger lengths used by this SenseGlove. Returns a 5x3 array which contains the Proximal-, Medial-, and Distal Phalange lengths for each finger, in mm, from thumb to pinky. Returns an empty array if the Sense Glove has not been connected yet.|
||SetFingerLengths(float[][])|Set the finger lengths used by this sense glove as a 5x3 array, which contains the Proximal-, Medial-, and Distal Phalange lengths for each finger in mm, from thumb to pinky.|
|Vector3[]|GetStartJointPositions()|Retrieve the start positions of the CMC joint of the thumb and the MCP joints of the fingers. In mm, relative to the glove origin.|
||SetStartJointPositions(float[][]) SetStartJointPositions(Vector3[])|Set the start positions of the CMC joint of the thumb and the MCP joints of the fingers. In mm, relative to the glove origin.|
|Vector3[]|GetThimbleComp()|Retrieve the compensation between the tip of the glove and the fingertip, in mm.|
||SetThimbleComp(Vector3[])|Set the compensation between the tip of the glove and the fingertip, in mm.|
||CalculateJointPositions([float[][] newLengths])|**[Experimental]** Calculate the Joint positions based on a known set of finger lengths, assuming the fingers are stretched. One can optionally include a new set of finger lengths, in mm.|
||CalibrateWrist() CalibrateWrist(Quaternion)|Calibrate the wrist so that its X-axis is aligned with the X-axis of this object's ForeArm, or the X-axis of the input Quaternion.|
|**Automated Calibration Methods**|||
|bool|IsCalibrating()|Returns true if the glove's calibration has started.|
||CancelCalibration()|Cancel the currently active calibration sequence.|
||StartCalibration([bool[]]) StartCalibration(bool[], bool, bool)|Start a calibration sequence as determined by thos object's properties. Control which fingers are calibrated, and which parameters are calculated (fingerLengths, jointPositions).|
||NextCalibrationStep(KeyCode)|**[Deprecated]** Manual Calibration method: Gather the next calibration point.|
||CalibrateThumb()|Start a new semi-automatic calibration of the thumb, which collects three points on the thumb abduction movement.|
||SemiAutoCalibrateFingers([bool, float, float, float])|Start a new Semi-Automatic finger calibration. Points must be a set distance [mm] apart, and stay within a specified distance for a certain amount of seconds.|
||AutoCalibrateFingers([bool, int float, int])|Collects a number of snapshots, then select the most likely ones and perform a calibration step. Specificy the minimum and maximum snapshots and the maximum time they are collected for, after which the Calibration starts.|
|**Feedback Methods**|||
|bool|HasFunction(GloveFunctions)|Check if this Sense Glove has the chosen functionality (Brakes, Buzz Motors)|
|bool|SendBrakeCmd(int[]), SendBrakeCmd(int, int, int, int, int)|Tell the Sense Glove to set its brakes at the desired magnitude [0..100]% for each finger until it recieves a new command. Returns true if the command has been succesfully sent.|
||StopBrakes()|Release all brakes of the SenseGlove.|
|bool|SendBuzzCmd(int[]), SendBuzzCmd(int, int, int, int, int)|Send a simple constant buzzMotor command that will vibrate for the default amount of time (400ms). Returns true if the command has been succesfully sent.|
|bool|SendBuzzCmd(bool[], (int, int, BuzzMotorPattern))|Send one (advanced) buzzmotor command to specific fingers. Returns true if the command has been succesfully sent.|
|bool|SendBuzzCmd(bool[], (int[], int[], BuzzMotorPattern[])|Send (advanced) buzzmotor commands to specific fingers. Returns true if the command has been succesfully sent.|
||StopBuzzMotors()|Stop all Buzz Motors from vibrating.|

Check out [this guide](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Sending-feedback-to-the-Sense-Glove) on how to send feedback commands.

## Events
|| Name | Description |
|---| --- | --- |
||OnGloveLoaded|Occurs when the SenseGlove_Object has connected to the Sense Glove, and all glove-related data has been retrieved from the device. Useful when your application relies on glove-related variables.|
||OnCalibrationFinished|Occurs when the finger calibration is finished. Passes the old and new finger length and joint positions as arguments.|