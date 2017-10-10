A 'zone' which can detect SenseGlove_Handmodel scripts based on their feedback colliders. Can be used to create simple UI or Interactable elements.

## Properties
||Name|Description|
|---|---|---|
||activationThreshold|How many SenseGlove_Feedback colliders can enter the Detector before the GloveDetected event is raised.|
||activationTime|Optional: The time in seconds that the Sense Glove must be inside the detector for before the GloveDetected event is called. Set to 0 to ignore.|
||singleGlove|If set to true, the detector will not raise events if a second grabscript joins in.|

## Methods
||Name|Description|
|---|---|---|
||ContainsSenseGlove()|Check if this Detector contains one or more SenseGloves|
||GlovesInside()|Returns a list of all SenseGlove_HandModel scripts that are detected by this SenseGlove_Detector.|

## Events
||Name|Description|
|---|---|---|
||GloveDetected|Fires when the activationThreshold and activationTime have been reached.|
||GloveRemoved|Fires when a SenseGlove_HandModel has been completely removed from the area.|