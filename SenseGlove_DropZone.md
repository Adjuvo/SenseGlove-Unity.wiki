Detects SenseGlove_Interactables and snaps them to the desired transform.

## Properties
||Name|Description|
|---|---|---|
||disableInteraction| If set to true, the SenseGlove_Interactable(s) within the dropzone will no longer be interactable.|
||snapToMe|Determines whether or not to snap object to this collider's origin.|
||takeFromHand|Take objects from the grab script, one does not have to let go of the object.|
||snapTarget|Optional transform that the object will copy. If left unassigned, the transform of this GameObject is used.|
||objectsToGet|The objects that should be inside this DropZone. Leave it empty to snap to all SenseGlove_Grabables.|

## Methods
||Name|Description|
|---|---|---|
||ListIndex(SenseGlove_Grabable)|Check if a SenseGlove_Grabable is (already) inside this dropzone.|
||IsTarget(SenseGlove_Grabable)|Check if this SenseGlove_Object is one of the "goal" objects.|
||AddObject(SenseGlove_Grabable)|Add an object to this DropZone, and apply the desired settings.|
||RemoveObject(int)|Remove an object with a specified index from this dropzone and restore its original settings.|
||ObjectsInside()|Get a list of all objects inside this DropZone.|
||NumberOfObjects()|Check the amount of objects within this DropZone.|
||AllObjectsDetected()|Check if all objects in the objectsToGet list have been detected inside the zone.|

## Events
||Name|Description|
|---|---|---|
||ObjectDetected|Fires when a new SenseGlove_Grabable enters this detection zone.|
||ObjectRemoved|Fires when a new SenseGlove_Grabable is removed from this detection zone.|