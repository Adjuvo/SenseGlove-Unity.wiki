A Physics-Based Grab script that uses Colliders te determine when to pick something up. It can only be attached to a GameObject that also has a SenseGlove_Object attached.

The finger colliders are placed in separate Lists so that each of them can be assigned via the inspector. It is possible to assign the HandModel's feedback colliders to the pickup colliders as well.

## Properties
|Type|Name|Description|
|---|---|---|
|SenseGlove_Object|senseGlove|The Sense Glove connected to this physics-based grabscript, used for gesture recognition, etc.|
|SenseGlove_HandModel|handModel|An optional SenseGlove_Handmodel connected to this Grabscript.|
|GameObject|grabReference|When an object is picked up, this GameObject (Typically the wrist) is used as a reference for its movement.|
|Rigidbody|grabAnchor|A kinematic rigidbody that is used to create a fixedJoint between the grabReference and a SenseGlove_Interactable.|
|bool|checkStability|Set to true to prevent the user from grabbing/releasing (important) objects if the handModel is moving erratically.|
|bool|checkIntention|Set to true to have the grabscript begin or end interaction based on user intention.|
||||
|Collider[]|thumbColliders|The colliders that will be used for the thumb pickup logic.|
|Collider[]|indexColliders|The colliders that will be used for the index finger pickup logic.|
|Collider[]|middleColliders|The colliders that will be used for the middle finger pickup logic.|
|Collider[]|ringColliders|The colliders that will be used for the ring finger pickup logic.|
|Collider[]|pinkyColliders|The colliders that will be used for the little finger pickup logic.|
||palmCollider|The collider that is used to detect hand palm colisions.|
||||
|PickupDebug|debugMode|The way in which the pickup colliders are shown to the user, used for debugging.|
|Color|debugColor|The color of the pickup colliders when shown to the user|
|bool[]|wantsGrab|Whether the user is intending to grab or hold an object with a specific finger (thumb...pinky).|

## Methods
||Name|Description|
|---|---|---|
|bool|IsGrabbing()|Returns true if this grabscript is currently holding an object|
|bool|IsTouching()|Check if one of the physGrab colliders is touching something.|
|GameObjects[]|CanPickup()|Return a list of objects that this pickup script is currently interacting with.|
||ManualRelease([float])|Force this grabscript to release the object(s) is it currently holding, if any. Optionally specify the time before it can pick up objects again.|
||GetPalm()|Deprecated: Retrieve the palm collider of a physics based grabscript.|
||Setup()|Setup the colliders used for grab logic using the finger colliders assigned via the inspector.|
||Setup(List<List<Collider>>, Collider)|Setup the colliders used for grab logic via code.|
||GetTouchScript(Collider)|Get the SenseGlove_Touch of a specified collider. If none is present, create a new one. Then apply the desired settings. Returns null if the Collider is NULL.|
||CleanupColliders(bool)|Cleanup and remove the old finger Colliders and SenseGlove_Touch Scripts.|
||CheckGrab()|Check if this grabscript should start or end an interaction.|
||GetGrabObjects()|Retrieve a list of all objects that CAN be grabbed.|
||GetTouch(int)|Get the first SenseGlove_Touch script of a finger that is touching an object, otherwise return null|
||CheckGestures|Check whether or not the user is intending to pick up any of the Interactables.|
||AlreadyHeld(SenseGlove_Interactable)|Check if an interactable is already being held by this GrabScript.|

