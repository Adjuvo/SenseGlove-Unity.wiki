*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Hand-Model-Scripts)*

*Namespace : UnityEngine / Parent Class : [Monobehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

## Description
An abstract class with many virtual methods, which is used to assign the proper joint angles calculated by the Sense Glove; from forearm to fingertips. The _HandModel class is also responsible for collecting motor levels from its [SenseGlove_Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Feedback) scripts, and sending these to the Sense Glove.

When looking for an easy way to implement a HandModel controlled by the Sense Glove, check out the [SenseGlove_VirtualHand](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_VirtualHand) script.

See also: [SenseGlove_VirtualHand](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_VirtualHand), [SenseGlove_WireFrame](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_WireFrame)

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

## Override Methods

Abstract methods must be implemented by child classes, while virtual methods are optional.

|Type|Name|Description|
|---|---|---|
|(a) -|CollectFingerJoints()|Collect a proper (finger by joint) array, and assign it to `this.fingerJoints`. Use the handRoot variable to help you iterate.|
|(v) -|SetupGrabScript()|Setup a grabScript if one is attached to this handModel.|
|(v) -|SetupFeedbackColliders()|Set up the touchColliders to send force feedback back to the hand.|
|(v) -|CollectCorrections()|Collects the absolute angles of the fingers in their 'calibration' pose, and corrects these with the current wrist orientation.|
|(v) -|ResizeHand(float[][])|Resize the finger lengths of this hand model to reflect that of the current user.|
|(v) -|UpdateForceFeedback()|Collect force feedback levels from the feedbackScripts and send these to the Sense Glove.|
|(v) -|UpdateHapticFeedback()|Collect the haptic feedback commands from the feedback colliders and send these to the Sense Glove.|

# Implementation
To implement a child class of the SenseGlove_HandModel, the abstract `CollectFingerJoints()` method must be overriden. Inside this method, the `fingerJoints` variable must be assigned the Transforms of each of the hand joints, from thumb to pinky, from closest to furthest from the hand palm. This variable, of Type `List<List<Transfrom>>`, is used in the parent class methods to update the hand model. The first index must point to a finger, while the second index must point to a joint. For example, `fingerJoints[1][0]` would refer to the MCP joint (joint 0) of the Index Finger (finger 1).

The code below shows how the `fingerJoints` are assigned in the [SenseGlove_VirtualHand](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_VirtualHand) class, based on five sets of `List<Transform>` variables that are assigned via the Inspector.
```
/// <summary> Take the joints assigned via the inspector and add them to the list of fingerJoints. </summary>
protected override void CollectFingerJoints()
{
    this.fingerJoints.Clear();
    this.fingerJoints.Add(this.thumbJoints);
    this.fingerJoints.Add(this.indexFingerJoints);
    this.fingerJoints.Add(this.middleFingerJoints);
    this.fingerJoints.Add(this.ringFingerJoints);
    this.fingerJoints.Add(this.pinkyJoints);
}
```


# Examples
[Click here](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Using-the-SenseGlove_HandModel) for a tutorial on how to implement a Hand Model.