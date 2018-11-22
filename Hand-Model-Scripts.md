*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Hand Model Scripts*

Scripts containing logic to animate hand models and for them to interact with [SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable)s.

|Script|Logic|
|---|---|
|[SenseGlove_ARGlove](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabScript)|A type of HandModel for Augmented Reality (AR) that draws only the fingertips.|
|[SenseGlove_GrabScript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_GrabScript)|Abstract Script containing generic functions for all Sense Glove related (Grab) Scripts.|
|[SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel)|Abstract Script with access to the 'joints' of a virtual hand model, that updates these to match the Sense Glove's hand model.|
|[SenseGlove_PhysDebug](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_PhysDebug)|A debugger for the SenseGlove_PhysGrab script, used to visually indicate collision and intention.|
|[SenseGlove_PhysGrab](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_PhysGrab)|A grab-script based on physics eninge collisions combined with a small bit of gesture recognition.|
|[SenseGlove_Touch](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Touch)|Attached to the grab-script Colliders, remembers the SenseGlove_Interactable object it is currently touching.|
|[SenseGlove_WireFrame](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_WireFrame)|A SenseGlove_HandModel script that shows the internal Kinematic model of the Sense Glove.|