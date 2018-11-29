*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Feedback-Scripts)*

*Namespace : UnityEngine.SenseGloveMats / Parent Class : MonoBehaviour*

## Description
Static class to keep track of all the material libraries that have been loaded into an application. It stores [MaterialProps](https://github.com/Adjuvo/SenseGlove-Unity/wiki/MaterialProps)  that can then be loaded by [SenseGlove_Material](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Material) scripts.


## Methods
|Type|Name|Description|
|---|---|---|
|(s) -|LoadLibrary(string, string)|Load a materials library file from a specific directory.|
|(s) MaterialProps|GetMaterial(string)|Retrieve the Material Properties of a SenseGlove_Material, based on its materialName|
|(s) -|ClearLibraries()|Clear the libraries & loaded materials, allowing one to load new properties.|