Another utility class, this one keeps track of all your connected SenseGlove(s). In the next iterations, it will also be a wrapper to the DeviceScanner, with events such as NewGloveDetected, which will allow developers to control when thir SenseGlove_Objects are active in their scene.

## Methods

||Name|Description|
|---|---|---|
|(s)|SetUsed(string, bool)|Tell the SenseGlove_Manager whether the SenseGlove with this specified deviceID is in use.|
|(s)|IsUsed(string)|Check if a SenseGlove with this deviceID is already in use.|