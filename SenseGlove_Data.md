*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation)*

*Namespace : UnityEngine / Parent Class : Object*

## Description
All of the data you can retrieve from the SenseGlove. 
Most developers will make use of a combination of the `isRight`, `handAngles`, and `relativeWrist` variables. Check the [Creating your own hand model](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Creating-your-own-hand-model) section for more information on how to use GloveData in your own hand model.

## Properties

### General Data
Any data that tells you something about the SenseGlove before making any of the calculations. This data lends itself well for initialization, debugging or UI purposes.

|Type|Name|Decription|
|---|---|---|
|bool|dataLoaded|Indicates if all glove-related data has been loaded from the device, and that the kinematic model is ready.|
|[GloveSide](https://github.com/Adjuvo/SenseGlove-Unity/wiki/GloveSide)|isRight|Indicates if this is a right- or left handed Sense Glove, or if it's side has not yet been determined.|
|string|deviceId|Unique identifier for this SenseGlove.|
|string|gloveVersion|The hardware (sub)version of the glove. "DK1", for example.|
|float|firmwareVersion|The firmware version running on the glove Microcontroller. Version 2.19, for example.|

### Sense Glove Data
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
|int|calibrationStep|The currect step of the calibration algorithm.|
|int|totalCalibrationSteps|The number of calibration steps that are required to finish the current calibration algorithm.|

### Wrist Data
Wrist angles are stored as quaternions, though one can also access their Euler notation through the eulerAngles property. 

|Type|Name|Description|
|---|---|---|
|Quaternion|absoluteWrist|The absolute Quaternion rotation of the wrist, compensated with the IMU’s orientation on the hand and glove.|
|Quaternion|absoluteCalibratedWrist|The absolute Quaternion rotation of the wrist, calibrated to move relative to the forearm.|
|Quaternion|relativeWrist|The wrist orientation relative to the GameObject designated as the foreArm.|


### Sensor Data
(Raw) sensor values that are streamed form the SenseGlove to the PC.

|Type|Name|Description|
|---|---|---|
|float[][]|gloveValues|The angles, in radians, between the glove sections as recieved from the Sense Glove. Sorted per finger, from proximal to distal. Basically the gloveAngles but not yet assigned to the correct axes.|
|float[]|imuValues|The raw xyzw values of the SenseGlove’s Inertial Measurement Unit.|
|int[]|imuCalibration|The IMU Calibration values for System, Gyro-, Accelero- and Magnetometer. These vary from -1 (N/A) and from 0 (not calibrated) to 3 (fully calibrated).|
|int|packetsPerSecond|The number of sensor packets received from the SenseGlove per second. Should be between 99-101.|
|int|numberOfSensors|The amount of finger sensors in this Sense Glove.|

# Methods
|Type|Name|Description|
|---|---|---|
|-|UpdateVariables(SenseGloveCs.GloveData data)|Updates the variables of the SenseGlove_Data, based on raw values recieved from the SenseGloveCs DLL.|
|Vector3[]|TotalGloveAngles()|Retrieve the total glove angles recieved from the Sense Glove, in the x, y and z axis. Can be used for rudimentary gesture recognition.|
|float[][]|GetFingerLengths()|Retrieve a 5x3 array containing the lengths of the finger bones, in mm.|
|Vector3[]|GetJointPositions()|Retrieve the joint positions relative to the glove common origin.|


# Working with SenseGlove_Data

Note that both GloveData and SenseGlove_Data are copies from the GloveData contained within the DLL, and that any changes made to these objects will not be passed back to the SenseGlove object. If you wish to change any of the values within the SenseGlove (which you shouldn’t unless you know what you are doing), use the wrapper functions provided through the SenseGlove_Object script.

## Initialization
Upon connecting, the DLL will begin to load glove-specific data from the SenseGlove, referred to as ‘constants’, which takes a few milliseconds. These constants include the lengths and number of segments in the glove, as well as other data that is required before it can begin calculations. It is therefore advised to subscribe scripts that are dependent on glove-specific data for their initialization to the OnGloveLoaded event of the SenseGlove_Object. This event fires just after the constants have been received and parsed.

## Format & Notation
The SenseGlove_Data follows anatomical terms; always working from thumb to pinky, from proximal (closest to the body) to distal (furthest from the body).
All Euler angles in the DLL are given in degrees, while all positions are given in millimeters, relative to a common origin. Both the hand and the glove positions are relative to this common origin. Quaternion rotations are also given relative to the common origin. 

## Multidimensional Arrays
Within the SenseGlove_Data, you will find a number of multidimensional arrays. These are used to separate the different types of data for each joint in the hand and the glove. Because one can iterate over these arrays, it keeps the models flexible.
When dealing with 2-dimensional (N x M) arrays, the first index (N) is used to indicate the fingers, from the thumb (0) to the pinky (4). The second index (M) is used to access a specific point / joint in that array, from proximal to distal.
 
## Coordinate System
The SenseGlove_Data uses Unity’s left-handed coordinate system. This coordinate system is the same for both the left- and right hand. Currently, the common origin is placed in the index finger link of the glove, where it meets the main body of the glove.

![SenseGlove's Unity Coordinate System](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/Unity%20Coordinate%20System.png?raw=true)

-    The x-axis is aligned along the metacarpal bone of the middle finger.
-    The y-axis runs perpendicular to the hand palm, going up from the dorsal side of the hand.
-    The z-axis points towards the thumb of the right hand, and towards the pinky of the left hand.

When working with joint angles, note that pronation/supination and abduction/adduction have opposite signs (+/-) for a left- and right hand due to them being opposite sides of the body. 

-    Pronation / Supination, a.k.a. the twist of the finger, is the angle around the x-axis (roll).
-    Abduction / Adduction, a.k.a. the spreading of the fingers, is the angle around the y-axis (yaw).
-    Flexion / Extension of the finger is the angle around the z-axis (pitch)


# Examples
This example shows how the [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel) updates its transforms with the latest rotations from the Sense Glove. However, it assumes that no joint corrections are required.

    using UnityEngine;
    public class Example : MonoBehaviour
    {
        public SenseGlove_Object senseGlove; //my Sense Glove

        public Transform[][] fingerJoints; //the finger joints, from thumb to pinky, from porximal to distal (accessed by [finger][joint]

        public Transform[][] fingerCorrections; //corrections for my corresponding finger joints, from thumb to pinky, from porximal to distal (accessed by [finger][joint]

        public Transform wristTransfrom; //Transform of the wrist

        // Update is called once per frame
        void Update ()
        {
            SenseGlove_Data data = senseGlove.GloveData();
            if (data.dataLoaded)
            {
                Quaternion[][] angles = data.handRotations;
                for (int f = 0; f < this.fingerJoints.Length; f++)
                {
                    for (int j = 0; j < this.fingerJoints[f].Length; j++)
                    {
                        this.fingerJoints[f][j].rotation = this.wristTransfrom.rotation * (angles[f][j] * this.fingerCorrections[f][j]);
                    }
                }
            }
        }
    }
