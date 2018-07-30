A utility class you can attach to a SenseGlove_Object to call its functions using the keyboard. It can only be attached to a GameObject that has a SenseGlove_Object component.

## Properties
|Type|Name|Description|
|---|---|---|
|KeyCode|calibrateWristKey|The key used to align the wrist with the SenseGlove's foreArm.|
|KeyCode|calibrateFingersKey|The key to enter the next step of the finger calibration.|
|KeyCode|cancelCalibrationKey|The keys to cancel and reset the calibration of the fingers.|
|KeyCode|releaseObjectKey|The key which forces the grabScript to drop any object it is currently holding.|
|float|releaseTimeOut|The time in seconds before the SenseGlove_Grabscript can pick up another object again.|
|CalibrateVariable|variableToCalibrate|Which variable to calibrate when the CalibrateFingersKey is pressed.|
|CollectionMethod|collectionMethod|How to collect the snapshots required to calibrate the chosen variable.|
