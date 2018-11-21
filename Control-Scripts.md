*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Control Scripts*

These scripts are used to create tasks and logic within the virtual world using the Sense Glove.

|Script|Function|
|---|---|
|[SenseGlove_Detector](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Detector)|A 'zone' to detect [SenseGlove_Handmodel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel)s, based on their [feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Feedback) colliders. Can be used to implement simple buttons.|
|[SenseGlove_DropZone](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_DropZone)|An area to drop (and optionally snap) [SenseGlove_Grabables](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Grabable).|
|[SenseGlove_FingerDetector](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_FingerDetector)|Detects specific finger colliders of the SenseGlove_HandModel. Can be used for rudimentary Gesture Recognition.|
|[SenseGlove_GrabZone](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabZone)|A 'zone' to detect [GrabScript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabScript) events. Can be used to create (door)handles.|
|[SenseGlove_Teleport](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Teleport)|Uses rudimentary gesture recognition to allow users to teleport around a (VR) scene.|
|[SenseGlove_Trigger](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Trigger)|An extension of the `SenseGlove_Detector`, that plays sounds / particles and shows a GameObject when detecting a glove.|