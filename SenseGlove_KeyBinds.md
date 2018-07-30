A utility class you can attach to a SenseGlove_Object to call its functions using the keyboard. It can only be attached to a GameObject that has a SenseGlove_Object component. It is used in examples for debugging purposes, and can also be used as an example on how to call the SenseGlove_Object's function(s).

## Properties
|Type|Name|Description|
|---|---|---|
|KeyCode|calibrateWristKey|The key used to align the wrist with the SenseGlove's foreArm.|
|KeyCode|calibrateHandKey|The key to start calibrating the chosen variable using the desired collection method. If this method is set to manual, the key can be pressed again to manually add points.|
|KeyCode|cancelCalibrationKey|The keys to cancel and reset the calibration of the fingers.|
|KeyCode|releaseObjectKey|The key which forces the grabScript to drop any object it is currently holding.|
|float|releaseTimeOut|The time in seconds before the SenseGlove_Grabscript can pick up another object again.|
|CalibrateVariable|variableToCalibrate|Which variable to calibrate when the CalibrateFingersKey is pressed.|
|CollectionMethod|collectionMethod|How to collect the snapshots required to calibrate the chosen variable.|
