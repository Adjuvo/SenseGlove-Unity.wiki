A utility class you can attach to a SenseGlove_Object to call its functions using the keyboard. It can only be attached to a GameObject that has a SenseGlove_Object component.

## Properties
||Name|Description|
|---|---|---|
||calibrateWristKey|The key used to align the wrist with the SenseGlove's foreArm.|
||calibrateFingersKey|The key to enter the next step of the finger calibration.|
||cancelCalibrationKey|The keys to cancel and reset the calibration of the fingers.|
||releaseObjectKey|The key which forces the grabScript to drop any object it is currently holding.|
||releaseTimeOut|The time in seconds before the SenseGlove_Grabscript can pick up another object again.|