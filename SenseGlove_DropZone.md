*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Control](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Control-Scripts)*

*Namespace : UnityEngine / Parent Class : MonoBehaviour / Requires : Collider*

## Description
Detects [SenseGlove_Grabable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Grabable)s, and optionally snaps them to the desired transform.

## Properties
||Name|Description|
|---|---|---|
|bool|disableInteraction| If set to true, the SenseGlove_Interactable(s) within the dropzone will no longer be interactable.|
|bool|snapToMe|Determines whether or not to snap object to this collider's origin.|
|bool|takeFromHand|The object will be taken from the hand as soon as they touch the collider|
|Transform|snapTarget|Optional transform that the object will copy. If left unassigned, the transform of this GameObject is used.|
|SenseGlove_Grabable[]|objectsToGet|The objects that should be inside this DropZone. Leave it empty to snap to all SenseGlove_Grabables.|

## Methods
||Name|Description|
|---|---|---|
|int|ListIndex(SenseGlove_Grabable)|Check if a SenseGlove_Grabable is (already) inside this dropzone.|
|bool|IsTarget(SenseGlove_Grabable)|Check if this SenseGlove_Grabable is one of the "goal" objects.|
|-|AddObject(SenseGlove_Grabable)|Add an object to this DropZone, and apply the desired settings.|
|-|RemoveObject(int)|Remove an object with a specified index from this dropzone and restore its original settings. Best when combined with the ListIndex function.|
|SenseGlove_Grabable[]|ObjectsInside()|Get a list of all Grabables currently inside this DropZone.|
|int|NumberOfObjects()|Check the amount of objects within this DropZone.|
|bool|AllObjectsDetected()|Check if all objects in the objectsToGet list have been found inside this zone.|

## Events
||Name|Description|
|---|---|---|
|e|[ObjectDetected](https://github.com/Adjuvo/SenseGlove-Unity/wiki/DropZoneArgs)|Fires when one of the desired SenseGlove_Grabable objects is detected.|
|e|[ObjectRemoved](https://github.com/Adjuvo/SenseGlove-Unity/wiki/DropZoneArgs)|Fires when one of the SenseGlove_Grabables that was detected earlier is removed. |