*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Interactions*

This script removes a GameObject from the scene when its SenseGlove_Material breaks, optionally replacing it with a "broken" version, and optionally plays a sound or a particle system.

Parent Class : [SenseGlove_Breakable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Breakable)

## Setup
Create a new empty GameObject anywhere in your scene and attach a SenseGlove_Breakable script to it. 
Create a new SenseGlove_Interactable object, attach a SenseGlove_Material to it (with its `breakable` property set to true). Assign this interactable to the SenseGlove_Breakable script's `wholeObject` property via the inspector.
If you have another SenseGlove_Interactable that represents the broken object as well, assing this one this script's `brokenObject` property.

## Properties
|Type|Name | Description |
|---| --- | --- |
|GameObject|wholeObject|The breakable GameObject, which will be disabled upon the material breaking|
|GameObject|brokenObject|The GameObject in its broken state, to be activated upon the wholeObject breaking|
|ParticleSystem|breakParticles|Optional Particle System that plays when the object breaks.|
|AudioSource|breakSound|Optional AudioSource to play when the material breaks.|
|bool|resets|Whether or not this object resets back to its 'whole' form after a specified time.|
|float|resetTime|The time, in seconds, after which the object resets if the *resets* property is set to true|

## Methods
|Type|Name | Description |
|---| --- | --- |
|bool|IsBroken()|Returns true if the wholeObject is currently in its broken state.|
||Break()|Break the object: Hide the whole object, show the broken one and play the particle effect(s) |
||Unbreak()|Reset the object to before its broken state.|
||ResetObject()|Reset this objects position and materials.|