An example on how to integrate the Sense Glove into a new virtual hand model, using the [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel) class. All it does is implement the abstract `CollectFingerJoints()` method of the SenseGlove_HandModel. The rest of the methods are left as they are.

## Properties
||Name|Description|
|---|---|---|
||senseGlove|The Sense Glove that controls this hand model. If no glove is assigned, the script will attempt to GetComponent from this object.|
||updateFingers|Whether or not to update the fingers of this Hand Model.|
||updateWrist|Whether or not to update the wrist of this Hand Model. Set to false when applying the controller directly to the Sense Glove.|
||forceFeedbackType|Determines how the force feedback of this handmodel is calculated. Passed on to the touchColliders|
||foreArmTransform|The GameObject representing the Forearm.|
||wristTransfrom|The GameObject representing the Wrist, moves relative to the foreArm.|
||handRoot|The GameObject on which the fingers are connected. Can be used to collect the finger joints.|
||touchColliders|A list of sphereColliders, sorted from thumb to index finger, that are used to determine force feedback levels.|


## Methods
||Name|Description|
|---|---|---|
||CollectFingerJoints()|Collect a proper (finger by joint) array, and assign it to this.fingerJoints(). Use the handRoot variable to help you iterate.|
||SetupGrabScript()|Setup a grabScript if one is attached to this handModel.|
||SetupFeedbackColliders()|Set up the touchColliders to send force feedback back to the hand.|
||CollectCorrections()|Collects the absolute angles of the fingers in their 'calibration' pose, and corrects these with the current wrist orientation.|
||UpdateHand(SenseGlove_Data)|Update the (absolute) finger orientations, which move realtive to the (absolute) wrist transform. Note: This method is called after UpdateWrist() is called.|
||UpdateWrist(SenseGlove_Data)|Update the (absolute) wrist orientation, which moves realtive to the (absolute) lower arm transform. Note: This method is called before UpdateFingers() is called.|
||UpdateForceFeedback()|Collect force feedback levels from the feedbackScripts and send these to the Sense Glove.|

## Collecting the Finger Joints
This handModel consists of a skinned mesh renderer that is controlled via a rig; a series of GameObjects. The GameObjects that control the finger joint movements are separated by another GameObject that 'corrects' the rotation. Since the model was created this way, removing these 'corrections' might break the prefab. As such, the model was left as is, and the `CollectFingerJoints()` method skips these corrections, as seen in its implementation of said method:

```
/// <summary> 
/// Collect a proper (finger x joint) array, and assign it to this.fingerJoints(). Use the handRoot variable to help you iterate. 
/// For this HandModel, the actual rotation joints are hidden a few children deep from the handRoot.
/// </summary>
protected override void CollectFingerJoints()
{
    this.fingerJoints.Clear();
    foreach (Transform fingerRoot in handRoot)
    {
        List<Transform> fingerList = new List<Transform>();
        {
            fingerList.Add(fingerRoot.GetChild(0));
            fingerList.Add(fingerRoot.GetChild(0).GetChild(0).GetChild(0));
            fingerList.Add(fingerRoot.GetChild(0).GetChild(0).GetChild(0).GetChild(0).GetChild(0));
        }
        this.fingerJoints.Add(fingerList);
    }
}
```
