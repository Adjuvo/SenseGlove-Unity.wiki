*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Controls*

A Detector that, when activated, can trigger a series of in-game effects as well as Sense Glove haptic feedback.
When left unassigned, the effects will not play. This script, combined with a SenseGlove_Grabable Script, can be used 

## Properties
|Type|Name|Description|
|---|---|---|
|DetectionType|detectionMethod|The logic used for finger detection|
|int|activationThreshold|How many SenseGlove_Feedback colliders can enter the Detector before the GloveDetected event is raised.|
|float|activationTime|Optional: The time in seconds that the Sense Glove must be inside the detector for before the GloveDetected event is called. Set to 0 to ignore.|
|bool|singleGlove|If set to true, the detector will not raise events if a second grabscript joins in.|
|bool|detectThumb|Whether or not this detector is activated by a thumb when detecting specific fingers only.|
|bool|detectIndex|Whether or not this detector is activated by an index finger when detecting specific fingers only.|
|bool|detectMiddle|Whether or not this detector is activated by a middle finger when detecting specific fingers only.|
|bool|detectRing|Whether or not this detector is activated by a ring finger when detecting specific fingers only.|
|bool|detectPinky|Whether or not this detector is activated by a pinky when detecting specific fingers only.|
|GameObject|highlight|A GameObject representing a highlight for this Detector. Can be enabled/disabled via this script.|
||||
|ParticleSystem|particlesToPlay|Particle effects that are shown when the glove is detected|
|AudioSource|audioToPlay|Audio to play if the glove is detected|
|GameObject|EffectToShow|(group of) game objects to show when the glove is detected. Otherwise, they remain inactive.|
|bool|hapticFeedback|(Optional) tells the glove to give haptic feedback|
|int|hapticForce|The magnitude of the haptic Feedback|
|int|hapticDuration|The duration of a haptic feedback pulse.|
|bool[]|whichFingers|Which fingers to apply the Haptic feedback to|
|bool|loop|If set to true, the haptic feedback is continuous while the glove is inside the trigger.|

## Methods
|Type|Name|Description|
|---|---|---|
||SetHighLight(bool)|Activate/Deactivate the highlight of this Detector.|
|bool|ContainsSenseGlove()|Check if this Detector contains one or more SenseGloves|
|SenseGlove_HandModel[]|GlovesInside()|Returns a list of all SenseGlove_HandModel scripts that are detected by this SenseGlove_Detector.|
|bool|inUse|Check if the trigger is in use by one or more sense gloves.|
||SetParticles(bool)|Start / Stop the particleffect.|
||SetEffectObject(bool)|Enable/disable the "effectToShow" Gameobject.|

## Events
|Type|Name|Description|
|---|---|---|
||GloveDetected|Fires when the activationThreshold and activationTime have been reached.|
||GloveRemoved|Fires when the Sense Glove colliders have left the zone.|

# Examples

## Playing an audio cue upon detection
W.I.P.

## Creating a tool
W.I.P.