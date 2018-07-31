*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > HandModel*

A Physics-Based Grab script that uses SenseGlove_Touch Scripts to determine when to pick something up. It can only be attached to a GameObject that also has a SenseGlove_Object attached.

The finger colliders are placed in separate Lists so that each of them can be assigned via the inspector. It is possible to assign the HandModel's feedback colliders to the pickup colliders as well.

Parent Class : [SenseGlove_GrabScript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabScript)

## Properties
|Type|Name|Description|
|---|---|---|
|[SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object)|senseGlove|The Sense Glove connected to this physics-based grabscript, used for gesture recognition, etc.|
|[SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel)|handModel|An optional SenseGlove_Handmodel connected to this Grabscript.|
|GameObject|grabReference|When an object is picked up, this GameObject (Typically the wrist) is used as a reference for its movement.|
|Rigidbody|grabAnchor|A kinematic rigidbody that is used to create a fixedJoint between the grabReference and a SenseGlove_Interactable.|
|bool|checkStability|Set to true to prevent the user from grabbing/releasing (important) objects if the handModel is moving erratically.|
|[CheckIntention](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_CheckIntention)|checkIntention|Set to true to have the grabscript begin or end interaction based on user intention.|
||||
|Collider[]|thumbColliders|The colliders that will be used for the thumb pickup logic.|
|Collider[]|indexColliders|The colliders that will be used for the index finger pickup logic.|
|Collider[]|middleColliders|The colliders that will be used for the middle finger pickup logic.|
|Collider[]|ringColliders|The colliders that will be used for the ring finger pickup logic.|
|Collider[]|pinkyColliders|The colliders that will be used for the little finger pickup logic.|
||palmCollider|The collider that is used to detect hand palm colisions.|
||||
|bool[]|wantsGrab|Whether the user is intending to grab or hold an object with a specific finger (thumb...pinky). (Exposed for now.)|

## Methods
||Name|Description|
|---|---|---|
|Vector3|GetVelocity()|Retrieve the (x,y,z) velocity of this grabscript's grabReference.|
|Vector3|GetAngularVelocity()|Retrieve the (x,y,z) angular velocity of this grabscript's grabReference.|
||SetStable(bool)|Manually tell this grabscript it is stable.|
|bool|IsStable()|Check if the grabscript's reference's tracking is stable.|
||Setup()| Setup the colliders used for grab logic using the finger colliders assigned via the inspector. .|
||ManualRelease(float)|Force this grabscript to release the object(s) is it currently holding, if any. Optionally specify the time before it can pick up objects again.|
|bool|CanInteract()|Check if this grabscript can currently grab an object.|
||SenseGlove_Interactable[]|HeldObjects()|Returns an array of objects that this SenseGlove_grabscripts is holding.|
|bool|IsGrabbing()|Returns true if this grabscript is currently holding an object.|
|bool|IsTouching()|Returns true if the grabscript is touching an object.|
||ClearHeldObjects()|Remove any references to held objects, restoring the GrabScript as though it has not touched anything yet.|
||||
|bool|Setup(List<List<Collider>>, Collider)|Setup the colliders used for grab logic via code.|
|bool|SetupComplete()|Check if this SenseGlove_PhysGrab script is ready to go.|
||CleanupColliders(bool)|Cleanup and remove the old finger Colliders and SenseGlove_Touch Scripts.|
||||
||CheckGrab()|Check if this grabscript should start or end an interaction.|
||AlreadyHeld(SenseGlove_Interactable)|Check if an interactable is already being held by this GrabScript.|
