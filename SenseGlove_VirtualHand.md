The SenseGlove_VirtualHand is based on the [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel) script, which automatically gathers data from a [SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object) to create a moving virtual hand model (VHM). The joint transforms of the VHM can be assigned via the inspector, allowing for easier integration with existing hand models.

## Properties
### Base Class
||Name|Description|
|---|---|---|
|SenseGlove_Object|senseGlove|The Sense Glove that controls this hand model. If no glove is assigned, the script will attempt to GetComponent from this object.|
|bool|updateFingers|Whether or not to update the fingers of this Hand Model.|
|bool|updateWrist|Whether or not to update the wrist of this Hand Model. Set to false when applying the controller directly to the Sense Glove.|
|ForceFeedbackType|forceFeedbackType|Determines how the force feedback of this handmodel is calculated. Passed on to the touchColliders|
|bool|resizeFingers|Set to true to resize the fingers of this handModel to reflect the one of the users.|
|Transform|foreArmTransform|The Transform representing the Forearm.|
|Transform|wristTransfrom|The Transfrom representing the Wrist, which rotates relative to the foreArm.|
|SphereCollider[]|touchColliders|A list of sphereColliders, sorted from thumb to index finger, that are used to determine force feedback levels.|
|int[5]|motorLevels|The latest motor levels of the Sense Glove's brakes.|
|bool|debugMotorLevels|Text appears on top of the touchColliders, showing the motorLevels to the user.|

### Finger Joints
Each of these `Transform[]` are assigned via the inspector (or via an external script, since they are public). They represent the joints of the specified finger, from proximal (closest to the palm) to distal (furthest from the palm). It is possible to assign three to four Transforms per finger, which will be treated as follows: [MCP joint, PIP joint, DIP joint, fingerTip]. Assinging a fourth Transform (the fingertip) is not required for hand movement, but is needed when the hand model resizes to fit that of the user. During Unity's `Start()` function, the Transforms are collected and bound to the Hand Model.

||Name|Description|
|---|---|---|
|Transform[3-4]|thumbJoints|The joint transforms of the Thumb.|
|Transform[3-4]|indexFingerJoints|The joint transforms of the index finger.|
|Transform[3-4]|middleFingerJoints|The joint transforms of the middle finger.|
|Transform[3-4]|ringFingerJoints|The joint transforms of the ring finger.|
|Transform[3-4]|pinkyJoints|The joint transforms of the pinky.|