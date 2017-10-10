Contains material properties that are assigned to a GameObject. Any gameObject that has a SenseGlove_Material attached should trigger the [SenseGlove_Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Feedback) colliders.

## Properties
||Name|Description|
|---|---|---|
||passiveForce|The force feedback level that is sent when ForceFeedbackType is set to Simple|
|s|defaultPassiveForce|The passiveForce applied when no SenseGlove_Material is attached to a SenseGlove_Interactable.|


## Methods
||Name|Description|
|---|---|---|
||CalculateForce(float)|Calculate the Force Feedback Level based on how far inside the collider we are. Used when the ForceFeedbackType is set to MaterialBased.|
|s|CalculateDefault(float)|The CalculateForce function using default values, in case no SenseGlove_Material is attached to a SenseGlove_Interactable.|
