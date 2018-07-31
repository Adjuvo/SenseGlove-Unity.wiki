Namespace: *SenseGloveMats*

Data struct to contain the editable Material Properties of a single [SenseGlove_Material](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Material).

## Properties
|Type|Name|Description|
|---|---|---|
|int|maxForce|The maximum force that this material can put on the Sense Glove.|
|float|maxForceDist|The distance [m] where the maximum force has been reached. Setting it to 0 will instantly send maxForce on touch.|
|float|yieldDist|The distance [m] at which the material breaks.|
|int|hapticForce|The magnitude [0..100%] of the buzz motor pulse.|
|int|hapticDur|The duration of the Haptic Feedback, in miliseconds.|

## Methods
|Type|Name|Description|
|---|---|---|
||MaterialProps(SenseGlove_Material)|Create a new MaterialProps data struct from an existing SenseGlove_Material script|
|(s)MaterialProps|Parse(List<string>)|Parse a MaterialProps from |
|(s)MaterialProps|Default()|Retrieve a 'default' material in case of a failed import.|



