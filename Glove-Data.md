All of the data you can retrieve from the SenseGlove. 
Most developers will make use of a combination of the [isRight](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Glove-Data#isright---bool), [handAngles](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Glove-Data#handangles---vector3), and [relativeWrist](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Glove-Data#relativewrist---quaternion) variables.

## General Data
Any data that tells you something about the SenseGlove before making any of the calculations. This data lends itself well for initialization, debugging or UI purposes.

#### dataLoaded - bool
Indicates if all glove-related data has been loaded from the device, and that the kinematic model is ready.

#### isRight - bool
Indicates if this is a right- or left handed Sense Glove.

#### deviceId - string
Unique identifier for this SenseGlove.

#### gloveVersion - string
The hardware (sub)version of the glove. Most prototype versions are Mk12.03.

#### firmwareVersion - string
The firmware version running on the glove Microcontroller. Version 2.19, for example.



## SenseGlove Data
All there is to know about the kinematic model of the fingers and thumb.

#### gloveRelPos - Vector3
The absolute Quaternion rotation of the wrist, compensated with the IMU’s orientation on the hand and glove.

#### gloveRelOrient - Quaternion
The wrist orientation relative to the GameObject designated as the foreArm.

#### absoluteCalibratedWrist - Quaternion
The absolute Quaternion rotation of the wrist, calibrated to move relative to the forearm.

### Hand

#### handAngles - Vector3[][]
The Euler angles relative to the previous link / phalange. [pronation, flexion, abduction]

#### handPositions - Vector3[][]
The x,y,z position, in mm, of the finger joints relative to the common origin. Includes the fingertip.

#### handRotations - Quaternion[][]
The quaternion rotations of the finger, relative to the common origin. Includes that of the fingertip.

#### handLengths - Vector3[][]
The lengths of the finger phalanges. Of these, the x-coordinate is most relevant.

### Glove

#### gloveAngles - Vector3[][]
The Euler angles relative to the previous link / phalange. [pronation, flexion, abduction]

#### glovePositions - Vector3[][]
The x,y,z position in mm of each glove joint, relative to the common origin.

#### gloveRotations - Quaternion[][]
The quaternion rotations of the glove joints, relative to the common origin.

#### gloveLengths - Vector3[][]
The lengths [xyz] of each segment of the glove, in mm. Some of these lengths can be negative.


## Wrist Data
Wrist angles are stored as quaternions, though one can also access their Euler notation through the eulerAngles property. 

#### absoluteWrist - Quaternion
The absolute Quaternion rotation of the wrist, compensated with the IMU’s orientation on the hand and glove.

#### relativeWrist - Quaternion
The wrist orientation relative to the GameObject designated as the foreArm.

#### absoluteCalibratedWrist - Quaternion
The absolute Quaternion rotation of the wrist, calibrated to move relative to the forearm.


## Sensor Data
(Raw) sensor values that are streamed form the SenseGlove to the PC.

#### gloveValues - float[][]
The angles, in radians, between the glove sections as recieved from the Sense Glove. Sorted per finger, from proximal to distal. Basically the gloveAngles but not yet assigned to the correct axes.

#### imuValues - float[] 
The raw xyzw values of the SenseGlove’s Inertial Measurement Unit.

#### packetsPerSecond - int
The number of sensor packets received from the SenseGlove per second. Should be between 99-101.
