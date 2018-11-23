*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Interactions](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Interaction-Scripts)*

*Namespace : UnityEngine / Parent Class : MonoBehaviour*

## Description

This script removes a GameObject from the scene when its connected [SenseGlove_Material](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Material) breaks, optionally replacing it with a "broken" version, and optionally plays a sound or a particle system.

## Properties
|Type|Name | Description |
|---| --- | --- |
|GameObject|wholeObject|The breakable GameObject, which will be disabled upon the material breaking|
|GameObject|brokenObject|The GameObject in its broken state, to be activated upon the wholeObject breaking|
|ParticleSystem|breakParticles|Optional Particle System that plays when the object breaks.|
|AudioSource|breakSound|Optional AudioSource to play when the material breaks.|
|[UnbreakType](https://github.com/Adjuvo/SenseGlove-Unity/wiki/UnbreakType)|unbreakMethod|Determines how the Breakable resets back to the whole object after the desired timeframe.||
|float|checkTime|The time, in seconds after the object breaks, after which the breakable checks if it needs to reset.|

## Methods
|Type|Name|Description |
|---| --- | --- |
|bool|IsBroken()|Returns true if the wholeObject is currently in its broken state.|
|(v)|Break()|Break the object: Hide the whole object, show the broken one and play the particle effect(s).|
|(v)|Unbreak()|Reset the object to before its broken state.|
|(v)|CheckUnbreak()|Check if this objects needs to be reset, depending on the object's state and unbreakMethod.|
|(v)|ResetObject()|Reset this object's position, materials and effects.|

## Events
|Type|Name|Description|
|---| --- | --- |
|e|ObjectBreaks|Fires when this object's Break() function has been called.|
|e|ObjectUnBreaks|Fires when this object's UnBreak() function has been called.|

# Examples
Create a new empty GameObject anywhere in your scene and attach a SenseGlove_Breakable script to it. 
Create a new SenseGlove_Interactable object, attach a SenseGlove_Material to it (with its `breakable` property set to true). Assign this interactable to the SenseGlove_Breakable script's `wholeObject` property via the inspector.
If you have another SenseGlove_Interactable that represents the broken object as well, assing this one this script's `brokenObject` property.

An example of an implementation of this script can be found in the *Examples > BreakableObject* scene, and a prefab version of an object using this script is available in the *Prefabs > Interactions* folder.