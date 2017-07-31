All of the data you can retrieve from the SenseGlove. 
Most developers will make use of a combination of the isRight, handAngles, and relativeWrist variables. Check the [Creating your own hand model](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Creating-your-own-hand-model) section for more information on how to use GloveData in your own hand model.

## General Data
Any data that tells you something about the SenseGlove before making any of the calculations. This data lends itself well for initialization, debugging or UI purposes.

|Type|Name|Decription|
|---|---|---|
|bool|dataLoaded|Indicates if all glove-related data has been loaded from the device, and that the kinematic model is ready.|
|bool|isRight|Indicates if this is a right- or left handed Sense Glove.|
|string|deviceId|Unique identifier for this SenseGlove.|
|string|gloveVersion|The hardware (sub)version of the glove. Most prototype versions are Mk12.03.|
|string|firmwareVersion|The firmware version running on the glove Microcontroller. Version 2.19, for example.|

## SenseGlove Data
All there is to know about the kinematic model of the fingers and thumb.

|Type|Name|Description|
|---|---|---|
|Vector3|gloveRelPos|The absolute Quaternion rotation of the wrist, compensated with the IMU’s orientation on the hand and glove.|
|Quaternion|gloveRelOrient|The wrist orientation relative to the GameObject designated as the foreArm.|
|Vector3[][]|handAngles|The Euler angles relative to the previous link / phalange. [pronation, flexion, abduction]|
|Vector3[][]|handPositions|The x,y,z position, in mm, of the finger joints relative to the common origin. Includes the fingertip.|
|Quaternion[][]|handRotations|The quaternion rotations of the finger, relative to the common origin. Includes that of the fingertip.|
|Vector3[][]|handLengths|The lengths of the finger phalanges. Of these, the x-coordinate is most relevant.|
|Vector3[][]|gloveAngles|The Euler angles relative to the previous link / phalange. [pronation, flexion, abduction]|
|Vector3[][]|glovePositions|The x,y,z position in mm of each glove joint, relative to the common origin.|
|Quaternion[][]|gloveRotations|The quaternion rotations of the glove joints, relative to the common origin.|
|Vector3[][]|gloveLengths|The lengths [xyz] of each segment of the glove, in mm. Some of these lengths can be negative.|

## Wrist Data
Wrist angles are stored as quaternions, though one can also access their Euler notation through the eulerAngles property. 

|Type|Name|Description|
|---|---|---|
|Quaternion|absoluteWrist|The absolute Quaternion rotation of the wrist, compensated with the IMU’s orientation on the hand and glove.|
|Quaternion|absoluteCalibratedWrist|The absolute Quaternion rotation of the wrist, calibrated to move relative to the forearm.|
|Quaternion|relativeWrist|The wrist orientation relative to the GameObject designated as the foreArm.|


## Sensor Data
(Raw) sensor values that are streamed form the SenseGlove to the PC.

|Type|Name|Description|
|---|---|---|
|float[][]|gloveValues|The angles, in radians, between the glove sections as recieved from the Sense Glove. Sorted per finger, from proximal to distal. Basically the gloveAngles but not yet assigned to the correct axes.|
|float[]|imuValues|The raw xyzw values of the SenseGlove’s Inertial Measurement Unit.|
|int|packetsPerSecond|The number of sensor packets received from the SenseGlove per second. Should be between 99-101.|