A 'zone' which can detect a SenseGlove_PhysGrab scripts via its SenseGlove_Touch components. It does so by counting the number of colliders that are within its collider.
Can be used to create simple UI or Interactable elements.

## Properties
||Name|Description|
|---|---|---|
||activationThreshold|How many SenseGlove_Touch colliders can enter the Detector before the GloveDetected event is raised.|
||singleGlove|If set to true, the detector will not raise events if a second grabscript joins in.|
||ignorePalm|Ignores the palm collider of each grabscript, so that interaction only takes place via the fingers.|

## Methods
||Name|Description|
|---|---|---|
||ContainsSenseGlove|Check if this Detector contains one or more SenseGlove's|
||GlovesInside|Returns a list of all SenseGlove_PhysGrab scripts that are detected by this SenseGlove.|

## Events
||Name|Description|
|---|---|---|
||GloveDetected|Fires the first time that the activationThreshold has been reached.|
||GloveRemoved|Fires when a SenseGlove_PhysGrab has been completely removed from the area.|