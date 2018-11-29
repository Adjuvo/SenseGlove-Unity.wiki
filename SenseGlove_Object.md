*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation)*

*Namespace : UnityEngine / Parent Class : MonoBehaviour*

## Description
After being linked to a proper Sense Glove via the [SenseGlove_DeviceManager](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_DeviceManager), this script is responsible for updating [SenseGlove_Data](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Data) every frame, and for exposing feedback - and calibration methods

![SenseGlove_Object as shown in the inspector](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/SenseGlove_Object.png?raw=true)

You can find its source code [here](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/SenseGlove/Scripts/SenseGlove_Object.cs).

## Properties
|Type|Name| Description|
|---| --- | --- |
|[ConnectionMethod](https://github.com/Adjuvo/SenseGlove-Unity/wiki/ConnectionMethod)|connectionMethod|The logic used to connect to this SenseGlove. Its default value is `FindNextGlove`, which will have the SenseGlove_Object connect to the first unconnected glove. It can be set to connect to only left- or right hands.|
|bool|autoConnect|Allows this Sense Glove_Object to manage its own connection status. If set to false, it will not connect untill an external script calls the `LinkToGlove()` function.|
|int|TrackedGloveIndex|The index of the internal Sense Glove that this _Object is connected to. |
|[SolveType](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SolveType)|solver|The way in which the joint angles of the hand are calculated.|

## Accessors
|Type|Name|Description|
|---|---|---|
|bool|IsRight|If true, this Sense Glove is connected to a right hand. Otherwise, it is connected to a left hand. |
|int|GloveIndex|Returns the index that this Glove uses to access data via the SenseGlove_DeviceManager.|
|bool|isLinked|Check if this SenseGlove_Object has been linked to a Sense Glove via the SenseGlove_DeviceManager.|
|bool|GloveReady|Determines if this glove is ready and linked to the hardware.|
|bool|IsConnected|Check if the Sense Glove is (still) connected.|
|GloveData|SenseGlove_Data|Retrieve Unity-Friendly Glove Data from the Sense Glove.|
|bool|IsCalibrating|Check if this glove is collection calibration points|
|float[][]|FingerLengths|The finger lengths used by this sense glove as a 5x3 array, which contains the Proximal-, Medial-, and Distal Phalange lengths for each finger, in that order, in mm.|
|Vector3[]|StartJointPositions|The positions of the starting finger joints, the CMC or MCP joints, relative to the glove origin.|

## Methods
|Type|Name|Description|
|---|---|---|
||**Connection Methods**||
|bool|LinkToGlove(int)|Link this Sense Glove to one of the SenseGlove_Manager's detected gloves. Returns true is succesful|
|-|UnlinkGlove()|Unlink this glove from the manager.|
|(s) bool|MatchesConnection(bool, [ConnectionMethod](https://github.com/Adjuvo/SenseGlove-Unity/wiki/ConnectionMethod))|Check whether or not a glove with a particular handed-ness mathces a connection method.|
||**FeedbackMethods**||
|bool|HasFunction([GloveFunctions](https://github.com/Adjuvo/SenseGlove-Unity/wiki/GloveFunctions))|Verify if this SenseGlove has a particular functionality (buzz motors, haptic feedback, etc)|
|bool|StopFeedback()| Stop all forms of feedback on this Sense Glove. Returns true if all commands have been sent.|
|bool|SendBrakeCmd(int[]), SendBrakeCmd(int, int, int, int, int)|Tell the Sense Glove to set its brakes at the desired magnitude [0..100%] for each finger until it recieves a new command.|
|bool|StopBrakes()|Release all brakes of the SenseGlove.|
|bool|SendBuzzCmd(bool[], int[], int[], [BuzzMotorPattern[]](https://github.com/Adjuvo/SenseGlove-Unity/wiki/BuzzMotorPattern))|Send a buzz-motor command to the Sense Glove, with optional parameters for each finger.|
|bool|SendBuzzCmd(bool[], int, int, [BuzzMotorPattern](https://github.com/Adjuvo/SenseGlove-Unity/wiki/BuzzMotorPattern))| Send one buzzmotor command to specific fingers, as indicated by the bool array.|
|bool|SendBuzzCmd(int[], int[])|Tell the Buzz motors to each vibrate on a different magnitude (0..100%) for a specific duration (ms)|
|bool|StopBuzzMotors()|Stop all vibration feedback on the Sense Glove.|
||**Calibration Methods**||
|-|ResetKinematics()|Reset the internal handmodel back to the default finger lengths and -positions.|
|-|CancelCalibration()|Reset the Calibration of the glove if, for instance, something went wrong, or if we are shutting down.|
|bool|StartCalibration([CalibrateVariable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/CalibrateVariable), [CollectionMethod](https://github.com/Adjuvo/SenseGlove-Unity/wiki/CollectionMethod))|Calibrate a variable related to the glove or a solver, with a specific collection method.|
|bool|NextCalibrationStep()|Continue the next calibration steps (no reporting of progress).|

## Events
|| Name | Description |
|---| --- | --- |
|(e)|GloveLoaded|Called when this script is assigned a Sense Glove via the SenseGlove_DeviceManager.|
|(e)|GloveUnLoaded|Called when the SenseGlove_DeviceManager unlinks the Sense Glove from this object.|
|(e)|[OnCalibrationFinished](https://github.com/Adjuvo/SenseGlove-Unity/wiki/GloveCalibrationArgs)|Occurs when the finger calibration is finished. Passes the old and new GloveData as arguments.|

# Examples
Drag this script into your scene, and you can access a single Sense Glove’s data. When the GloveReady flag is set to true, a GloveLoaded event fires, notifying subscribers that a connection has been made. After that, this class retrieves the latest variables every `Update()`, which can be retrieved using the `GloveData` accessor.

## Haptics
Check out [this guide](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Sending-feedback-to-the-Sense-Glove) on how to send feedback commands.

## Calibration