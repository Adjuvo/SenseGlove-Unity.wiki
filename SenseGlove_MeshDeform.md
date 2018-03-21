
||||
|---|---|---|
|**Mesh Properties**|||
|bool|deforms|Set to true to have the object's mesh deform based on the feedback colliders of a hand model.|
|MeshFilter|meshFilter|The Meshfilter of this object. Must be assigned manually for now.|
|DisplaceType|displaceType|The way that a feedback collider deforms the mesh. Currently, the only option is to have it deform as though a 3D plane squishes it.|
|float|maxDisplacement|The maximum distance that a mesh vertex can move from the location where the feedback collider touches it.|