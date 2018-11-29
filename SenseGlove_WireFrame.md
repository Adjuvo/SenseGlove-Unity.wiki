*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Hand-Model-Scripts)*

*Namespace : UnityEngine / Parent Class : [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel)*

## Description

A subclass of the [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel), used to debug the Sense Glove's sensor output and the internal Kinematic model(s). It automatically creates a wireframe of the Sense Glove, based on its internal variables. 

## Properties
|Type|Name|Description|
|---|---|---|
|GameObject|gloveBase|The GameObject that will contain the glove sections.|
|GameObject|gloveSectionModel|A GameObject with four children: Three cylinders representing dX dY dZ, and a sphere representing the point itself.|
|GameObject|handBase|The GameObject that will contain the finger sections (phalange models). |
|GameObject|phalangeModel|A GameObject with two children, One Cylinder representing the Phalange Lengths, and a sphere representing the joint.|
|GameObject|handPalmModel|A simple model representing the hand palm, to help make the model less abstract.|
|GameObject|previewGroup|A group of models that represent a preview of the hand, which will be deleted upon the glove connecting.|
|KeyCode|toggleGloveKey|Key Code to manually toggle glove rendering.|
|KeyCode|toggleHandKey|Key Code to manually toggle hand model rendering|

## Methods
|Type|Name|Description|
|---|---|---|
|-|SetGlove(bool)|Enable / Disable the drawing of the Glove.|
|-|SetHand(bool)| Enable / Disable the drawing of the Hand Model.|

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
|bool|debugMotorLevels|Text appears on top of the touchColliders, showing the motorLevels to the user.|

## Accessors
|Type|Name|Description|
|---|---|---|
|Quaternion|RelativeWrist|Retrieve the Quaterion rotation between this model's foreArm and Wrist.|
|Vector3|WristAngles|Retrive the euler angles (in degrees) between this model's foreArm and Wrist.|

## Public Methods
Can be called from external Scripts

|Type|Name|Description|
|---|---|---|
|(v) -|UpdateHand([SenseGlove_Data](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Data))|Update the (absolute) finger orientations, which move realtive to the (absolute) wrist transform. Note: This method is called after UpdateWrist() is called.|
|(v) -|UpdateWrist([SenseGlove_Data](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Data))|Update the (absolute) wrist orientation, which moves realtive to the (absolute) lower arm transform. Note: This method is called before UpdateFingers() is called.|
|(v) -|ClearFeedback()|Clear refrences of what this hand model is touching, resetting the feedback parameters.|
|(v) -|CalibrateWrist()|Calibrate the wrist model of this handModel.|

# Intended Use

The SenseGlove_Wireframe is intended to be used with the Prefab of the same name, and is not compatible with SenseGlove_GrabScripts.