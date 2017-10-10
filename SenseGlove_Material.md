Contains material properties that are assigned to a GameObject.

## Properties
||Name|Description|
|---|---|---|
||passiveForce|The force feedback level that is sent when ForceFeedbackType is set to Simple|
|s|defaultPassiveForce|The passiveForce applied when no SenseGlove_Material is present in an interactable.|


## Methods
||Name|Description|
|---|---|---|
||CalculateForce(float)|Calculate the Force Feedback Level based on how far inside the collider we are. Used when the ForceFeedbackType is set to MaterialBased.|
|s|CalculateDefault(float)|The CalculateForce function using default values, in case no SenseGlove_Interactable is present in this interactable.|
