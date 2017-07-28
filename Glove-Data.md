A page on all data you can retrieve from the SenseGlove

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

#### gloveRelPos - Vector3

#### gloveRelOrient - Quaternion

### Hand

#### handAngles - Vector3[][]

#### handPositions - Vector3[][]

#### handRotations - Quaternion[][]

#### handLengths - Vector3[][]

### Glove

#### gloveAngles - Vector3[][]

#### glovePositions - Vector3[][]

#### gloveRotations - Quaternion[][]

#### gloveLengths - Vector3[][]



## Wrist Data

#### absoluteWrist - Quaternion

#### relativeWrist - Quaternion

#### absoluteCalibratedWrist - Quaternion



## Sensor Data
(Raw) sensor values that are streamed form the SenseGlove to the PC.

#### gloveValues - float[][]
The angles, in radians, between the glove sections as recieved from the Sense Glove. Sorted per finger, from proximal to distal. Basically the gloveAngles but not yet assigned to the correct axes.

#### imuValues - float[] 
The raw xyzw values of the SenseGlove’s Inertial Measurement Unit.

#### packetsPerSecond - int
The number of sensor packets received from the SenseGlove per second. Should be between 99-101.
