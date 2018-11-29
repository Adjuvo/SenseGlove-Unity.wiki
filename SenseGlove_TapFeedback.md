*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Feedback](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Feedback-Scripts)*

*Namespace : UnityEngine / Parent Class : Monobehaviour / Requires : RigidBody*

## Description
A WIP Script that allows one to feel 2nd order feedback: Vibration when a tool that is being held hits something else.

## Properties
|Type|Name|Description|
|---|---|---|
|[SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable)|linkedObject|The object which to test for 2nd Order feedback.|
|int|buzzMagnitude|The Magnitude (0..100%) of vibration feedback on a hit.|
|int|buzzTime|The time in ms to pulse the Buzz Motors for on a hit.|

# Intended Use
Add this Script to the RigidBody of an interactable from 2nd order feedback is required. RigidBodies are required, otherwise collisions will not register.

If the linked object is held, and this script touches something (OnTriggerEnter) that is not a Hand Model collider, then feedback is sent to the Sense Glove holding it (via Interactable > GrabScript > Object).
