*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Controls](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Control-Scripts)*

*Namespace : UnityEngine / Parent Class : [SenseGlove_Detector](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Detector)*

## Description

A Detector besed on [SenseGlove_Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Feedback) colliders that, when activated, can trigger a series of in-game effects as well as Sense Glove haptic feedback.
When left unassigned, the effects will not play. This script, combined with a [SenseGlove_Grabable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Grabable) Script, can be used to create simple tools.

## Properties
|Type|Name|Description|
|---|---|---|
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
|bool|inUse|Check if the trigger is in use by one or more sense gloves.|
|-|SetParticles(bool)|Start / Stop the particleffect.|
|-|SetEffectObject(bool)|Enable/disable the "effectToShow" Gameobject.|

# Inherited Members


## Properties
|Type|Name|Decription|
|---|---|---|
|SphereCollider|touch|The SphereCollider that this feedback script uses to determine collision. Is set to isTrigger every Update.|
|GameObject|touchedObject|The object that this feedback script is currently touching. Useful for objects with multiple (overlapping) colliders.|
|[SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel)|handModel|The SenseGlove_HandModel script to which this feedback collider is attached, used for Glove Detection.|
|float|dist|How far this feedback collider has entered into a touched object's collider.|

## Methods

|Type|Name|Decription|
|---|---|---|
||SetUp(SenseGlove_HandModel)|Setup the Feedback Collider to use the chosen handmodel as a parent. It will use this parent's force feedback type.|
||SetIndex(int)|Setup this feedback collider to have a specific finger index.|
|int|GetIndex()|Retrieve the finger index of this script, used to determine which finger it belongs to (0 for thumb, 4 for pinky)|
|int|BrakeLevel()|Returns the brake level as indicated by the material that we are currently touching.|
|int|BuzzLevel()|Returns the buzz motor level as indicated by the material that we are currently touching.|
|int|BuzzTime()|Returns the time (in ms) that the buzzMotor will virbate for.|
|bool|BrakeLevel()|Check whether or not this collider should send buzz motor commands.|
||ResetHaptics()|Reset the haptic feedback of this collider, preventing us from sending buzz commands twice.|
|bool|IsTouching()|Check if this SenseGlove_Touch is touching a valid GameObject.|
|bool|IsTouching(GameObject)|Check if this SenseGlove_Touch is touching a specific object.|
|GameObject|TouchObject()|Returns the object that this collider is touching. Usually to check if it is also touched by other colliders.|

## Events
||Name|Description|
|---|---|---|
|(e)|GloveDetected|Fires when the activationThreshold and activationTime have been reached.|
|(e)|GloveRemoved|Fires when the Sense Glove colliders have left the zone.|

# Examples

## Playing an audio cue upon detection
W.I.P.

## Creating a tool
W.I.P.