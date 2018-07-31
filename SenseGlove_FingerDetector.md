An area that detects specific finger scripts. Can be used for a rudimentary gesture detection.

## Properties
|Type|Name|Description|
|---|---|---|
|SenseGlove_HandModel|modelToCheck|The SenseGlove_HandModel of which to track the fingers. Set to null to have it detect any feedback collider. (Avoids hand models from interfearing with each other.)|
|Renderer|highLight|A highlight that can be turned on / off.|

## Methods
|Type|Name|Description|
|---|---|---|
|bool|TouchedBy(int), TouchedBy(Finger)|Check if the this detector is touched by a specific finger, Where [0..4] = [Thumb ..Pinky]|
||SetHighlight(bool)|Change the highlight state of this detector|

