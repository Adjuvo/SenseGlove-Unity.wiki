*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > HandModel*

Data struct that is used in the [SenseGlove_PhysDebug Script](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_PhysDebug) for visualization logic. It has access to the relevant scripts.

## Methods

|Type|Name|Description|
|---|---|---|
||DebugCollider([SenseGlove_Touch](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Touch), Renderer)|Create a new instance of a DebugCollider.|
||SetColor(Color)|Set the color of this renderer and its associated render state|
||DeleteObj()|Delete the GameObject associated with this DebugCollider. Used when deleting the SenseGlove_PhysDebug Script.|
||SetActive(bool)|Turn the rendering component of this DebugCollider on or off.|
||CheckToggle()|Check if this Debug Collider should turn on or off, depending on if it is touching something.|