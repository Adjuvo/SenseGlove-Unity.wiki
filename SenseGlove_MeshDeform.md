*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Feedback-Scripts)*

*Namespace : UnityEngine / Parent Class : [Monobehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) / Requires : [SenseGlove_Material](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Material)*

## Description
A class that can hook itself up to a [SenseGlove_Material](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Material) and deform its mesh to create visual feedback.

## Properties
|Type|Name|Description|
|---|---|---|
|MeshFilter|meshFilter|The filter used to extract the mesh of the object to deform. If no Mesh Filter is assigned via the inspector, the script will attempt to retrieve one from the GameObject it is attached to.|
|[DisplaceType](https://github.com/Adjuvo/SenseGlove-Unity/wiki/DisplaceType)|displaceType|The way that a feedback collider deforms the mesh.|
|float|maxDisplacement|The maximum distance that a mesh vertex can move from the location where the feedback collider touches it, in meters.|

## Methods
|Type|Name|Description|
|---|---|---|
|-|SetDeform(bool)|Enable / Disable mesh deformation of this script. Default set to true.|
|bool|SameVertex(Vector3, Vector3)|Check if one Vertex equals another.|
|-|AddDeformation(Vector3, Vector3, float)|Add a deformation to the queue, to be applied during the next mesh update. Called by the SenseGlove_Feedback scripts.|
|-|ResetMesh()|Reset the mesh to its original state.|