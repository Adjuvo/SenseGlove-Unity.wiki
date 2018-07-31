Namespace: *SenseGloveMats*

A Struct that contains all variables needed to perform Deformations, and to evaluate two deformations.

## Properties
|Type|Name|Description|
|---|---|---|
|Vector3|absEntryVector|The absolute entry vector of the Deformation|
|Vector3|absDeformPosition|The (current) absulute position of the deformation.|
|float|distance|How far the abdDeformPosition is from the entry point|

## Methods
|Type|Name|Description|
|---|---|---|
||Deformation(Vector3, Vector3, float)|Create a new Deformation data struct.|