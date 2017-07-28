The SenseGlove_Object script uses several classes within the DLL access the data from a SenseGlove. No matter your application, you will most likely use this script.
Drag this script into your scene, and you can access a single SenseGlove’s data: Every Update(), this class retrieves the latest data, such as joint angles and battery level. It also ensures that all resources and connections are properly disposed of when the program shuts down again.

## Properties
|| Name | Description |
|---| --- | --- |
|+|connectOnStartUp|Determines if this SenseGlove_Object will attempt to connect on startup, or wait until the RetryConnection method is called.|
|+|connectionMethod|The logic used to connect to this SenseGlove. Its default value is FindNextGlove, which will have the SenseGlove_Object connect to the first unconnected glove, if any are available.|
|+|address|The address of this glove (as found in the Device Manager) to which this SenseGlove is connected. It is always set to the correct value during each Update().|
|+| isRight | Determines if the glove connected to this SenseGlove_Object is a left or right hand. It is always set to the correct value during each Update().|
|+|updateTo|Determines up to which level the Kinematic Model is updated. Setting it to a lower level increases performance.|
|+|updateWrist|Determines whether or not the wrist should be updated.|
|+|foreArm|(Optional) The GameObject representing a foreArm. The wrist can be calibrated to align with its X-axis.|
|+|limitFingers|Determines whether the fingers are contrained within natural limits.|
|+|limitWrist|Determine wheter or not the relative wrist orientation is constained to natural limits.|
|+|n|d|
|+|n|d|
|+|n|d|
|+|n|d|
|+|n|d|
|+|n|d|
|+|n|d|


## Methods

## Events

|+|n|d|