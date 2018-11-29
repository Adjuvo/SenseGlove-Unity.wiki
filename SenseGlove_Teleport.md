*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Controls](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Control-Scripts)*

*Namespace : UnityEngine / Parent Class : MonoBehaviour*

## Description
Attach this object to a SenseGlove_HandModel to allow the user to teleport around a room. It relies on the logic from a [SenseGlove_FingerDetector](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_FingerDetector) (for now).

## Properties
|Type|Name|Description|
|---|---|---|
|GameObject|cameraRig|The camerRig object that controls the position of the VR setup within the scene, including that of the camera_eye.|
|GameObject|camera_eye|The HMD within the cameraRig.|
|Transform|pointerOriginZ|The origin of the pointer, which extends from its forward (Z) axis.|
|SenseGlove_HandModel|senseGlove||
|SenseGlove_FingerDetector|gestureDetector|A collider placed in the hand that is used to detect gestures.|
|float|coolDown|The cooldown (in seconds) in between teleports|
|LayerMask|collisionLayers|The layers that this Teleporter uses for collision.|
|PointerOption|pointerStyle|The way that the teleport position is calculated|
|bool|ignoreY|Whether or not the cameraRig can move in the y-direction.|
|Color|indicatorColor|The color of the pointer / indicator|
|Renderer|activeIndicator|An optional GameObject that appears (for example in the hand) to indicate that teleportation is active.|
|List<Renderer>|teleportHighlights|Highlighters (to aid navigation) that are set to active while the pointer is active.|
|s float|activationTime|Time (seconds) that the user must point with the index finger before the pointer activates.|
|s float|teleportTime|Time (seconds) that the user must press with their thumb before the teleportation activates.|

## Methods
|Type|Name|Description|
|---|---|---|
|-|SetPointer(bool)| Set the pointer and its active indicator to true/false.|
|-|SetHighlights(bool)|Activate / Deactivate the teleport HighLights|
|-|ActivateTeleporter()|Activate the teleporter manually, untill you call a disable function.|
|-|DisableTeleporter()|Disable the teleporter untill you call ActivateTeleport.|
|bool|CalculateDesiredPos(out Vector3)|Calculates the desired position of the teleporter based on the chosen PointerOption |
|-|Teleport()|Teleport to the position of the endPointTracker, but only if it is active on a valid position.|
|-|Teleport(Vector3)|Set the position of the CameraRig so that the HMD is at the new desired location.|
|bool|ShouldActivate()|Returns true if the laser should activate.|
|bool|ShouldTeleport()|Returns true if we should teleport.|
|bool|IsActive()|Check if the teleporter is currently active.|
|bool|IsOnCoolDown()|Check if the cooldown timer is currently running.|

# Example
As indicated in the image below; pointing with one's index finger activates the pointer. While the pointer is active and a valid position is determined, the user can then flex their thumb to teleport to the indicated location.

![Teleport Instructions](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/TeleportInstructions.png?raw=true)
