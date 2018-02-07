The SenseGlove_VirtualHand is based on the [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel) script, which automatically gathers data from a [SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object) to create a moving virtual hand model (VHM). The joint transforms of the VHM can be assigned via the inspector, allowing for easier integration with existing hand models.

## Properties

### Finger Joints
Each of these Transform[] are assigned via the inspector (or via an external script, since they are public). They represent the joints of the specified finger, from proximal (closest to the palm) to distal (furthest from the palm). It is possible to assign three to four Transforms per finger, which will be treated as follows: [MCP joint, PIP joint, DIP joint, fingerTip]. Assinging a fourth Transform (the fingertip) is not required for hand movement, but is needed when the hand model resizes to fit that of the user. During Unity's Start() function, the Transforms are collected and bound to the Hand Model.

||Name|Description|
|---|---|---|
|Transform[]|thumbJoints|The joint transforms of the Thumb.|
|Transform[]|indexFingerJoints|The joint transforms of the index finger.|
|Transform[]|middleFingerJoints|The joint transforms of the middle finger.|
|Transform[]|ringFingerJoints|The joint transforms of the ring finger.|
|Transform[]|pinkyJoints|The joint transforms of the pinky.|