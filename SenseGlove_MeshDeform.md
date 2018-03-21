A class that can hook itself up to a SenseGlove_Interactable or Material, and deform its mesh.

## Properties
|Type|Name|Description|
|---|---|---|
|MeshFilter|meshFilter|The filter used to extract the mesh of the object to deform. Automatically assign.|
|DisplaceType|displaceType|The way that a feedback collider deforms the mesh. Currently, the only option is to have it deform as though a 3D plane squishes it.|
|float|maxDisplacement|The maximum distance that a mesh vertex can move from the location where the feedback collider touches it, in meters.|

## Methods
|Type|Name|Description|
|---|---|---|
||SetDeform()|Enable / Disable mesh deformation of this script. Default set to true.|
|bool|SameVertex(Vector3, Vector3)|Check if one Vertex equals another.|
||AddDeformation(Vector3, Vector3, float)|Add a deformation to the queue, to be applied during the next mesh update. Called by the SenseGlove_Feedback scripts.|
||ResetMesh()|Reset the mesh to its original state.|