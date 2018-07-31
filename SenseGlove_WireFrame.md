*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > HandModel*

A subclass of the [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel), used to debug the Sense Glove's sensor output and the internal Kinematic models.  

Parent Class : [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel)

## Properties
||Name|Description|
|---|---|---|
|GameObject|gloveBase|The GameObject that will contain the glove sections.|
|GameObject|gloveSectionModel|A GameObject with four children: Three cylinders representing dX dY dZ, and a sphere representing the point itself.|
|GameObject|handBase|The GameObject that will contain the finger sections (phalange models). |
|GameObject|phalangeModel|A GameObject with two children, One Cylinder representing the Phalange Lengths, and a sphere representing the joint.|
|GameObject|handPalmModel|A simple model representing the hand palm, to help make the model less abstract.|
|GameObject|previewGroup|A group of models that represent a preview of the hand, which will be deleted upon the glove connecting.|

## Methods
||Name|Description|
|---|---|---|
|v|UpdateHand(GloveData)|(Manually) Update the glove- and hand models|
|v|ResizeHand(float[][])|Resizes the (white) cylinders that connect to the hand.|
||SetGlove(bool)|Enable / Disable the drawing of the Glove.|
||SetHand(bool)| Enable / Disable the drawing of the Hand Model.|
