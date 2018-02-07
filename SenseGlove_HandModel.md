An abstract class with many virtual methods, which is used to assign the proper joint angles calculated by the Sense Glove; from forearm to fingertips. The HandModel class is also responsible for collecting motor levels from its SenseGlove_Feedback scripts, and sending these to the Sense Glove.

## Properties
||Name|Description|
|---|---|---|
|SenseGlove_Object|senseGlove|The Sense Glove that controls this hand model. If no glove is assigned, the script will attempt to GetComponent from this object.|
|bool|updateFingers|Whether or not to update the fingers of this Hand Model.|
|bool||updateWrist|Whether or not to update the wrist of this Hand Model. Set to false when applying the controller directly to the Sense Glove.|
|ForceFeedbackType|forceFeedbackType|Determines how the force feedback of this handmodel is calculated. Passed on to the touchColliders|
|bool|resizeFingers|Set to true to resize the fingers of this handModel to reflect the one of the users.|
|Transform|foreArmTransform|The Transform representing the Forearm.|
|Transform|wristTransfrom|The Transfrom representing the Wrist, which rotates relative to the foreArm.|
|SphereCollider[]|touchColliders|A list of sphereColliders, sorted from thumb to index finger, that are used to determine force feedback levels.|
|int[5]|motorLevels|The latest motor levels of the Sense Glove's brakes.|
|bool|debugMotorLevels|Text appears on top of the touchColliders, showing the motorLevels to the user.|


## Methods
||Name|Description|
|---|---|---|
|a|CollectFingerJoints()|Collect a proper (finger by joint) array, and assign it to this.fingerJoints(). Use the handRoot variable to help you iterate.|
|v|SetupGrabScript()|Setup a grabScript if one is attached to this handModel.|
|v|SetupFeedbackColliders()|Set up the touchColliders to send force feedback back to the hand.|
|v|CollectCorrections()|Collects the absolute angles of the fingers in their 'calibration' pose, and corrects these with the current wrist orientation.|
|v|UpdateHand(SenseGlove_Data)|Update the (absolute) finger orientations, which move realtive to the (absolute) wrist transform. Note: This method is called after UpdateWrist() is called.|
|v|UpdateWrist(SenseGlove_Data)|Update the (absolute) wrist orientation, which moves realtive to the (absolute) lower arm transform. Note: This method is called before UpdateFingers() is called.|
|v|UpdateForceFeedback()|Collect force feedback levels from the feedbackScripts and send these to the Sense Glove.|