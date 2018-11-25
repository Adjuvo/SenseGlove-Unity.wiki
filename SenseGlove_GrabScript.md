*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Hand-Model-Scripts)*

*Namespace : UnityEngine / Parent Class : [Monobehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)*

## Description
An abstract class that contains all shared methods and properties for grabscripts using the SenseGlove. In doing so, gesture-based, physics-based, and even custom grabscripts can all interact with [SenseGlove_Interactable ](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable) scripts. See also; [SenseGlove_PhysGrab](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_PhysGrab).

## Properties
||Name|Description|
|---|---|---|
|[SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object)|senseGlove|The Sense Glove connected to this grabscript. Used for gesture recognition and setup logic.|
|[SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel)|handModel|An optional SenseGlove_Handmodel connected to this Grabscript, used to send feedback via the Interactables.|
|GameObject|grabReference|When an object is picked up, this GameObject (Typically the wrist) is used as a reference for its movement.|
|Rigidbody|grabAnchor|A rigidBody to connect Interactables to via a FixedJoint.|
|bool|checkStability|If set to true, the position and rotation of the grabscript must be stable (not move erratically) before one can start / end interaction.|

## Methods
||Name|Description|
|---|---|---|
|Vector3|GetVelocity()|Retrieve the (x,y,z) velocity of this grabscript's grabReference.|
|Vector3|GetAngularVelocity()|Retrieve the (x,y,z) angular velocity of this grabscript's grabReference.|
||SetStable(bool)|Manually tell this grabscript it is stable.|
|bool|IsStable()|Check if the grabscript's reference's tracking is stable.|
|(a) -|Setup()|Run setup on this grabscript; creating and/or resizing the proper colliders etc.|
|(a) -|ManualRelease([float])|Force this grabscript to release the object(s) is it currently holding, if any. Optionally specify the time before it can pick up objects again.|
|(a) bool|CanInteract()|Check if this grabscript can currently grab an object.|
|(v) SenseGlove_Interactable[]|HeldObjects()|Returns an array of objects that this SenseGlove_grabscripts is holding.|
|(a) bool|IsGrabbing()|Returns true if this grabscript is currently holding an object.|
|(a) bool|IsTouching()|Returns true if the grabscript is touching an object.|
|(a)|ClearHeldObjects()|Remove any references to held objects, restoring the GrabScript as though it has not touched anything yet.|
|(a)|UpdateGrabScript()|Update the Grabscript logic; called automatically every Update() frame.|
|(v) bool|||
|(v) bool|WantsRelease(SenseGlove_Interactable)| Check if an object wants to be released [Should be moved to the SenseGlove_Interactable]|