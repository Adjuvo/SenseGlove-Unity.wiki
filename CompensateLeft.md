*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Util*

Matches the transform of the attached object to another one, without using parenting. 
The current left hand version of the blue Sense Glove Hand model is simply a right-handed model scaled by -1 in z direction. However, this causes some issues when using Unity PhysicsJoints. Hence, this script is used to create a 'stable' Grab Refrence that is not scaled. Of course, it can also be used by other hand models suffering the same issue.

## Properties
|Type|Name|Description|
|---|---|---|
|GameObject|grabRefrence|The negatively scaled object that this object follows.|

