*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > HandModel*

Enumerator that determines The way that the Force-Feedback of a [SenseGlove_Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Feedback) collider is calculated. Also exposed in the [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel) script to control mulitple SenseGlove_Feedback Colliders at once.

|Index|Enum|Description|
|---|---|---|
|0|Off|No Force feedback is calculated for this SenseGlove.|
|1|Simple|On/Off style force feedback using the Material's 'maximum force'|
|2|MaterialBased|Force feedback is calculated based on how far the fingers have collided within the object.|