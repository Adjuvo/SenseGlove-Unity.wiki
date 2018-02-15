A subclass of the SenseGlove_HandModel, used to debug the Sense Glove's sensor output and the internal Kinematic model.  

## Properties
||Name|Description|
|---|---|---|
|**Base Class Properties**|||
|SenseGlove_Object|senseGlove|The Sense Glove that controls this hand model. If no glove is assigned, the script will attempt to GetComponent from this object.|
|bool|updateFingers|Whether or not to update the fingers of this Hand Model.|
|bool||updateWrist|Whether or not to update the wrist of this Hand Model. Set to false when applying the controller directly to the Sense Glove.|
|ForceFeedbackType|forceFeedbackType|Determines how the force feedback of this handmodel is calculated. Passed on to the touchColliders|
|bool|resizeFingers|Set to true to resize the fingers of this handModel to reflect the one of the users.|
|Transform|foreArmTransform|The Transform representing the Forearm.|
|Transform|wristTransfrom|The Transfrom representing the Wrist, which rotates relative to the foreArm.|
|SphereCollider[]|touchColliders| **[N/A]** A list of sphereColliders, sorted from thumb to index finger, that are used to determine force feedback levels.|
|int[5]|motorLevels| **[N/A]** The latest motor levels of the Sense Glove's brakes.|
|bool|debugMotorLevels| **[N/A]** Text appears on top of the touchColliders, showing the motorLevels to the user.|
|**Wireframe Properties**|||
||gloveBase|The GameObject that will contain the glove sections.|
||gloveSection|A GameObject with four children: Three cylinders representing dX dY dZ, and a sphere representing the point itself.|
||handBase|The GameObject that will contain the finger sections (phalange models). |
||phalangeSection|A GameObject with two children, One Cylinder representing the Phalange Lengths, and a sphere representing the joint.|
||handPalmModel|A simple model representing the hand palm, to help make the model less abstract.|
||previewGroup|A group of models that represent a preview of the hand, which will be deleted upon the glove connecting.|

## Methods
||Name|Description|
|---|---|---|
||SetGlove(bool)|Enable / Disable the drawing of the Glove.|
||SetHand(bool)| Enable / Disable the drawing of the Hand Model.|
||UpdateHand(GloveData)|(Manually) Update the glove- and hand models|
||ResizeHand(float[][])|Resizes the (white) cylinders that connect to the hand.|
