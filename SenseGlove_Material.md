Contains material properties that are assigned to a GameObject. Any gameObject that has a SenseGlove_Material attached should trigger the [SenseGlove_Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Feedback) colliders.

## Properties
||Name|Description|
|---|---|---|
|**Material Properties**|||
|int|maxForce|The brake force [0...255] when the feedback collider is `maxForceDist` through the object.|
|float|maxForceDist|The distance [m] where the `maxForce` is reached.|
|bool|hapticFeedback|Set to true to trigger a haptic pulse when the object is touched.|
|**Break Properties**|||
|bool|breakable|Determines if this object can break at all.|
|float|yieldDistance|Similar to maxForceDist, determines how far a feedback collider must be inside the object before it breaks.|
|bool|mustBeGrabbed|Determines if the object must first be picked up before it can be broken.|
|bool|requiresThumb|Determines if the object must be broken by the thumb.|
|int|minimumFingers|Determines how many fingers (aside from the thumb) must have broken the object before it actually yields.|
|bool|isBroken|is true when the object has been broken.|
|**Mesh Properties**|||
|bool|deforms|Set to true to have the object's mesh deform based on the feedback colliders of a hand model.|
|MeshFilter|meshFilter|The Meshfilter of this object. Must be assigned manually for not.|
|DisplaceType|displaceType|The way that a feedback collider deforms the mesh. Currently, the only option is to have it deform as though a 3D plane squishes it.|
|float|maxDisplacement|The maximum distance that a mesh vertex can move from the location where the feedback collider touches it.|

## Methods
||Name|Description|
|---|---|---|
||CalculateForce(float)|Calculate the Force Feedback Level based on how far inside the collider we are. Used when the ForceFeedbackType is set to MaterialBased.|
|s|CalculateDefault(float)|The CalculateForce function using default values, in case no SenseGlove_Material is attached to a SenseGlove_Interactable.|
