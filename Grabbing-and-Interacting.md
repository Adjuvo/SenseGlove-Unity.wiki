The SenseGlove GrabScript uses a series of colliders to determine when an object can be interacted with, and when this interaction should end. 
Currently, the SenseGlove can interact with an object if it is being touched by the thumb collider(s) or the hand palm, and at least one other finger collider. These settings can be changed through the [SenseGlove_PhysGrab](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_PhysGrab) script.

![The basic grabscript colliders](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/GrabColliders.png?raw=true)
 
The SenseGlove's grab script will only interact with a GameObject that has a [SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable) script attached to it. The object itself determines which type of interaction it provides. That way, the glove will not unintentionally pick up any GameObject that is part of the background. 

### SenseGlove_Interactable objects
This script can be extended to create dynamic controls, such as levers, buttons or drawers. Through the `isInteractable` property, one can control when these interactions become available to the user.
Currently, its only available ‘Interactable’ is the [SenseGlove_Grabable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Grabable) script, which one can attach to any object with a rigidbody. With this script attached, the object can be picked up by the SenseGlove’s grab script. 

### Gesture Recognition
Is currently not implemented, but is on the list of features for version 1.0. 
It should offer methods similar to the `GetKey()`, `GetKeyDown()` and `GetKeyUp()` of Unity’s Input class, allowing developers control over events like they would a keyboard. A rudimentary version can be implemented by third parties through the SenseGlove’s _handAngles_ variable.
