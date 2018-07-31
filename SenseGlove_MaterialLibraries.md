Namespace: *SenseGloveMats*

Static class to keep track of all the material libraries that have been loaded into an application. 

Data struct to contain the editable Material Properties of a single [SenseGlove_Material](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Material).

## Methods
|Type|Name|Description|
|---|---|---|
|(s)|LoadLibrary(string, string)|Load a materials library file from a specific directory.|
|(s) MaterialProps|GetMaterial(string)|Retrieve the Material Properties of a SenseGlove_Material, based on its materialName|
|(s)|ClearLibraries()|Clear the libraries & loaded materials, allowing one to load new properties.|