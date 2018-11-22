*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Hand-Model-Scripts)*

*Namespace : UnityEngine / Parent Class : [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel)*

## Description

A type of HandModel for Augmented Reality (AR) that draws only the thimbles of the Sense Glove (since in AR, there is no need to render a hand model). It overrides the `UpdateHand` method of its parent class.

## Properties
|Type|Name|Description|
|---|---|---|
|Transform[5]|thimbles|The five end-effectors of the Sense Glove, who can be parented to pickup- and/or feedback colliders.|

# Inherited Members

## Properties
|Type|Name|Description|
|---|---|---|
|[SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object)|senseGlove|The Sense Glove that controls this hand model. If no glove is assigned, the script will attempt to GetComponent from this object.|
|bool|updateFingers|Whether or not to update the fingers of this Hand Model.|
|bool||updateWrist|Whether or not to update the wrist of this Hand Model. Set to false when applying the controller directly to the Sense Glove.|
|[ForceFeedbackType](https://github.com/Adjuvo/SenseGlove-Unity/wiki/ForceFeedbackType)|forceFeedbackType|Determines how the force feedback of this handmodel is calculated. Passed on to the touchColliders|
|bool|resizeFingers|Set to true to resize the fingers of this handModel to reflect the one of the users.|
|Transform|foreArmTransform|The Transform representing the Forearm.|
|Transform|wristTransfrom|The Transfrom representing the Wrist, which rotates relative to the foreArm.|
|SphereCollider[]|touchColliders|A list of sphereColliders, sorted from thumb to index finger, that are used to determine force feedback levels.|
|int[5]|motorLevels|The latest motor levels of the Sense Glove's brakes.|
|bool|debugMotorLevels|Text appears on top of the touchColliders, showing the motorLevels to the user.|


## Methods

|Type|Name|Description|
|---|---|---|
|-|UpdateHand([SenseGlove_Data](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Data))|Update the (absolute) finger orientations, which move realtive to the (absolute) wrist transform. Note: This method is called after `UpdateWrist()` is called.|
|-|UpdateWrist([SenseGlove_Data](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Data))|Update the (absolute) wrist orientation, which moves realtive to the (absolute) lower arm transform. Note: This method is called before `UpdateFingers()` is called.|

# Examples
(W.I.P.)
