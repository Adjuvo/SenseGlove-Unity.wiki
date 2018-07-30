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

## Methods
||Name | Description |
|---| --- | --- |
|**Connection Methods**|||
||Disconnect()|Disconnect the glove and stop updating until the RetryConnection is called. This allows a developer to change the communication variables before calling the RetryConnection method again.|
||RetryConnection()|Disconnect and retry the connecting to the SenseGlove, such as when a different glove is connected or when the (manual) connection is lost.|
|bool|GloveReady()|Check if this glove's setup is completed. a.k.a. The glove is loaded.|
|bool|SetupFinished()|**[Deprecated]** Check if this glove's setup is completed. a.k.a. The glove is loaded.|
|bool|IsConnected()|Check if the glove is (still) connected.|
|[GloveSide](https://github.com/Adjuvo/SenseGlove-Unity/wiki/GloveSide)|GetSide()|Returns if this glove is a left- or right hand, or if this data is still missing.|
|**Data Methods**|||
|GloveData|GetGloveData()|**[Deprecated]** Retrieve the unconverted (raw) GloveData of this SenseGlove|
|SenseGlove_Data|GloveData()|Retrieve the GloveData of this SenseGlove, which has been converted to Unity Variables.|
|SenseGlove|GetSenseGlove()|Retrieve the internal SenseGlove Object, for advanced users.|
|**Manual Calibration Methods**|||
|bool|IsCalibrating()|Check whether or not this SenseGlove_Object is currently collecting calibration data.|
||ResetFingers()|Return the finger lengths and joint positions back to their default values.|
|float[][]|GetFingerLengths()|Retrive the finger lengths used by this SenseGlove. Returns a 5x3 array which contains the Proximal-, Medial-, and Distal Phalange lengths for each finger, in mm, from thumb to pinky. Returns an empty array if the Sense Glove has not been connected yet.|
||SetFingerLengths(float[][])|Set the finger lengths used by this sense glove as a 5x3 array, which contains the Proximal-, Medial-, and Distal Phalange lengths for each finger in mm, from thumb to pinky.|
|Vector3[]|GetStartJointPositions()|Retrieve the start positions of the CMC joint of the thumb and the MCP joints of the fingers. In mm, relative to the glove origin.|
||SetStartJointPositions(Vect3[]) SetStartJointPositions(Vector3[])|Set the start positions of the CMC joint of the thumb and the MCP joints of the fingers. In mm, relative to the glove origin.|
||CalibrateWrist() CalibrateWrist(Quaternion)|Calibrate the wrist so that its X-axis is aligned with the X-axis of this object's ForeArm, or the X-axis of the input Quaternion.|
|**Automated Calibration Methods**|||
|bool|IsCalibrating()|Returns true if the glove's calibration has started.|
||CancelCalibration()|Cancel the currently active calibration sequence.|
|bool|StartCalibration(CalibrateVariable, CollectionMethod)|Calibrate a variable related to the glove or a solver, with a specific collection method.|
|bool|NextCalibrationStep(KeyCode)|Activate the next step of the Sense Glove's manual calibration sequence; reporting the next step.|
|bool|SemiAutoCalibrateFingers( CalibrateVariable, (float, float, float))|Start a new Semi-Automatic finger calibration: The DLL will decide when to add new points based on the parameters set.|
|**Feedback Methods**|||
|bool|HasFunction(GloveFunctions)|Check if this Sense Glove has the chosen functionality (Brakes, Buzz Motors)|
|bool|SendBrakeCmd(int[]), SendBrakeCmd(int, int, int, int, int)|Tell the Sense Glove to set its brakes at the desired magnitude [0..100]% for each finger until it recieves a new command. Returns true if the command has been succesfully sent.|
||StopBrakes()|Release all brakes of the SenseGlove. Automatically called on shutdown|
|bool|SendBuzzCmd(int[]), SendBuzzCmd(int, int, int, int, int)|Send a simple constant buzzMotor command that will vibrate for the default amount of time (400ms). Returns true if the command has been succesfully sent.|
|bool|SendBuzzCmd(bool[], (int, int, BuzzMotorPattern))|Send one (advanced) buzzmotor command to specific fingers. Returns true if the command has been succesfully sent.|
|bool|SendBuzzCmd(bool[], (int[], int[], BuzzMotorPattern[])|Send (advanced) buzzmotor commands to specific fingers. Returns true if the command has been succesfully sent.|
||StopBuzzMotors()|Stop all Buzz Motors from vibrating. Automatically called during shutdown.|

Check out [this guide](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Sending-feedback-to-the-Sense-Glove) on how to send feedback commands.

## Events
|| Name | Description |
|---| --- | --- |
|e|OnGloveLoaded|Occurs when the SenseGlove_Object has connected to the Sense Glove, and all glove-related data has been retrieved from the device. Useful when your application relies on glove-related variables.|
|e|OnGloveUnLoaded|Fired when the Disconnect button is pressed; used for cleanup of scripts reliant on the SenseGlove_Object.|
|e|OnCalibrationFinished|Occurs when the finger calibration is finished. Passes two copies of the SenseGlove_Data; one before, and one after calibration; allowing us to resize the handmodel, if desired.|

# Examples
