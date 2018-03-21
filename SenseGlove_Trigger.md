A Detector that, when activated, triggers a series of in-game effects, as well as haptic feedback.

## Properties
||Name|Description|
|---|---|---|
|DetectionType|detectionMethod|The method for detection: General Colliders or Specific fingers.|
|int|activationThreshold|How many SenseGlove_Feedback colliders can enter the Detector before the GloveDetected event is raised.|
|float|activationTime|Optional: The time in seconds that the Sense Glove must be inside the detector for before the GloveDetected event is called. Set to 0 to ignore.|
|bool|singleGlove|If set to true, the detector will not raise events if a second grabscript joins in.|
|bool|detectThumb|Whether or not this detector is activated by a thumb when detecting specific fingers only.|
|bool|detectIndex|Whether or not this detector is activated by an index finger when detecting specific fingers only.|
|bool|detectMiddle|Whether or not this detector is activated by a middle finger when detecting specific fingers only.|
|bool|detectRing|Whether or not this detector is activated by a ring finger when detecting specific fingers only.|
|bool|detectPinky|Whether or not this detector is activated by a pinky when detecting specific fingers only.|
|GameObject|highlight|A GameObject representing a highlight for this Detector. Can be enabled/disabled via this script.|
|ParticleSystem|||
|AudioSource|audioToPlay||
||||
||||
||||
||||


## Methods
||Name|Description|
|---|---|---|
||SetHighLight(bool)|Activate/Deactivate the highlight of this Detector.|
|bool|ContainsSenseGlove()|Check if this Detector contains one or more SenseGloves|
|SenseGlove_HandModel[]|GlovesInside()|Returns a list of all SenseGlove_HandModel scripts that are detected by this SenseGlove_Detector.|

## Events
||Name|Description|
|---|---|---|
||GloveDetected|Fires when the activationThreshold and activationTime have been reached.|
||GloveRemoved|Fires when a SenseGlove_HandModel has been completely removed from the area.|