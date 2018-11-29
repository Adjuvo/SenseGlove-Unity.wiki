*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Util](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Utility-Scripts)*

*Namespace : UnityEngine / Parent Class : MonoBehaviour / Requires : [SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object)*

## Description
A utility class, mostly used for Demo purposes, that can be attached to a [SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object) to call its functions using the keyboard. If a [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel) and [SenseGlove_GrabScript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabScript) are connected to the same GameObject, their functions can also be called.

The calling of certain functions can be disabled by setting the KeyCode value to `KeyCode.None`.

## Properties
|Type|Name|Description|
|---|---|---|
|KeyCode|calibrateWristKey|The key used to align the wrist with the foreArm of the [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel) attached to this GameObject.|
|KeyCode|calibrateHandKey|The key to start calibrating the chosen variable (`variableToCalibrate`) using the desired `collectionMethod`. If this method is set to manual, the key can be pressed again to manually add calibration steaps.|
|KeyCode|cancelCalibrationKey|The keys to cancel and reset the calibration of the fingers.|
|KeyCode|resetModelKey|The Key to reset the finger lengths back to their original sizes.|
|KeyCode|releaseObjectKey|The key which forces the [SenseGlove_GrabScript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabScript) attached to this SenseGlove_Object to drop any object it is currently holding.|
|float|releaseTimeOut|The time in seconds before an attached SenseGlove_Grabscript can pick up another object again.|
|[CalibrateVariable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/CalibrateVariable)|variableToCalibrate|Which variable to calibrate when the CalibrateFingersKey is pressed.|
|[CollectionMethod](https://github.com/Adjuvo/SenseGlove-Unity/wiki/CollectionMethod)|collectionMethod|How to collect the snapshots required to calibrate the chosen variable.|
