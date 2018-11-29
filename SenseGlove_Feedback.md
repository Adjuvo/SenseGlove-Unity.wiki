*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Feedback-Scripts)*

*Namespace : UnityEngine / Parent Class : MonoBehaviour / Requires : SphereCollider*

## Description
Attached to a sphereCollider to calculate the force feedback level based on the chosen method and the material properties of the touched object.

The SenseGlove_Feedback collider is automatically assigned a kinematic Rigidbody, which means it can also trigger force feedback on objects that do not have a Rigidbody. However, it only triggers force feedback if a touched object has a [SenseGlove_Material](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Material) script attached.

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
(W.I.P.)