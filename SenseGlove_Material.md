*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Feedback-Scripts)*

*Namespace : UnityEngine / Parent Class : [Monobehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

## Description

Contains material properties that are assigned to a GameObject. Any gameObject that has a SenseGlove_Material attached will trigger the [SenseGlove_Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Feedback) colliders.

## Properties
|Type|Name|Description|
|---|---|---|
|[VirtualMaterial](https://github.com/Adjuvo/SenseGlove-Unity/wiki/VirtualMaterial)|material|The material-type of the SenseGlove_Material. Determines which options are shown in the inspector.|
|**Database Properties**||When loading material from external .txt|
|string|materialDataBase|Path to the material library file, relative to the project- or _Data folder. Leave it empty to use the default library file: "SenseGlove/Data/MaterialsLibrary.txt"|
|string|materialName|The name of the material to retrieve from the Material Database (case-insensitive)|
|**Material Properties**|||
|int|maxForce|The brake force [0...100 %] when the feedback collider is `maxForceDist` inside the object.|
|float|maxForceDist|The distance [m] where the `maxForce` is reached.|
|bool|hapticFeedback|Set to true to trigger a haptic pulse when the object is touched.|
|int|hapticMagnitude|The magnitude or intensity of the haptic pulse [0..100%]|
|int|hapticDuration|The (maximum) duration of the haptic pulse in ms.|
|**Break Properties**|||
|bool|breakable|Determines if this object can break at all.|
|float|yieldDistance|Similar to maxForceDist, determines how far a feedback collider must be inside the object before (in m) it breaks.|
|bool|mustBeGrabbed|Determines if the object must first be picked up before it can be broken.|
|bool|requiresThumb|Determines if the object must be broken by the thumb.|
|int|minimumFingers|Determines how many fingers (aside from the thumb) must have broken the object before it actually yields.|

## Methods
|Type|Name|Description|
|---|---|---|
|bool|IsBroken()|Check if this material is broken|
|bool|Unbreak()|Unbreak the material, allowing it to give feedback and raise the break event again.|
|int|CalculateForce(float)|Calculate the Force Feedback Level based on how far inside the collider we are. Used when the ForceFeedbackType is set to MaterialBased.|
|int|CalculateHaptics()|Calculate the haptic pulse based on material properties.|
|-|LoadMaterialProps(VirtualMaterial)|Load the hard-coded properties of the chosen material|
|(s) int|CalculateResponseForce(float, int, float)|The actual method to calculate response force, used by both default and custom materials.|

## Events
||Name|Description|
|---|---|---|
|(e)|MaterialBreaks|Fires when the material breaks under the conditions set through the Material Properties.|
