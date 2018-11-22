*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Interactions](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Interaction-Scripts)*

*Namespace : UnityEngine / Parent Class : [SenseGlove_Breakable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Breakable)*


## Description
A SenseGlove_Breakable that contains objects and optionally spawns shards of itself upon breaking.

## Properties
|Type|Name | Description |
|---| --- | --- |
|GameObject|wholeObject|The breakable GameObject, which will be disabled upon the material breaking|
|GameObject|brokenObject|The GameObject in its broken state, to be activated upon the wholeObject breaking|
|ParticleSystem|breakParticles|Optional Particle System that plays when the object breaks.|
|AudioSource|breakSound|Optional AudioSource to play when the material breaks.|
|bool|resets|Whether or not this object resets back to its 'whole' form after a specified time.|
|float|resetTime|The time, in seconds, after which the object resets if the *resets* property is set to true|
|GameObject|shardContainer|Contains the GameObjects that represent the shards of the broken object.|
|GameObject|contentsContainer|Contains SenseGlove_Interactable objects that will be released (and set to interactable) upon the container breaking.|


## Methods
|Type|Name | Description |
|---| --- | --- |
|bool|IsBroken()|Returns true if the wholeObject is currently in its broken state.|
||Break()|Break the object: Hide the whole object, show the broken one and play the particle effect(s) |
||Unbreak()|Reset the object to before its broken state.|
||ResetObject()|Reset this objects position and materials.|

# Examples

## Within the SDK
An example of an object using this script can be found in the *Examples > BreakableObjects* scene, and a prefab version of this object can be found in the *Prefabs > Interactions* folder.

## Setup
Create a new empty GameObject anywhere in your scene and attach a SenseGlove_Breakable script to it. 
Create a new SenseGlove_Interactable object, attach a SenseGlove_Material to it (with its `breakable` property set to true). Assign this interactable to the SenseGlove_Breakable script's `wholeObject` property via the inspector.
If you have another SenseGlove_Interactable that represents the broken object as well, assing this one this script's `brokenObject` property.

### Contents
Add another (empty) gameObject as a child to the wholeObject (for ease, call it ContentsContainer). Add the desired contents as children to this GameObject. These children will stay within the container and will be set to interactable once the material breaks.

### Shards
Add another (empty) gameObject as a child to the brokenObject (for ease, call it ShardsContainer). Add the desired shards as children to this GameObject. These children will be set to active when the material breaks.
