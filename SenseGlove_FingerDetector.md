*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Control](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Control-Scripts)*

*Namespace : UnityEngine / Parent Class : MonoBehaviour*

## Description
An area that detects specific fingers by their [Feedback scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation). Can be used for a rudimentary gesture detection.

## Properties
|Type|Name|Description|
|---|---|---|
|[SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel)|modelToCheck|The SenseGlove_HandModel of which to track the fingers. If set to null, the detector reacts to any feedback collider. (Avoids hand models from interfearing with each other.)|
|Renderer|highLight|A highlight that can be turned on / off.|

## Methods
|Type|Name|Description|
|---|---|---|
|bool|TouchedBy(int), TouchedBy([Finger](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Finger))|Check if the this detector is touched by a specific finger, Where [0..4] = [Thumb ..Pinky]|
||SetHighlight(bool)|Change the highlight state of this detector|

# Examples
This script is used exclusively by the The [SenseGlove_Teleport](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Teleport) script, and its functions are planned to be merged with the [SenseGlove_Detector](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Detector) script.
