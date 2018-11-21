*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Interaction Scripts*

Used to create different types of interactions with the [SenseGlove_GrabScript](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Grabscript).

|Script|Function|
|---|---|
|[SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable)|Any object that can be interacted with using SenseGlove_GrabScripts. Is extended to create Buttons, Pickups, Doors, etc.|
|[SenseGlove_Breakable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Breakable)|Used to disable / swap objects with a breakable [SenseGlove_Material](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Material), and optionally play sound or particles.|
|[SenseGlove_BreakContainer](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_BreakContainer)|Extends the SenseGlove_Breakable with the option to spawn 'shards' and with contents that become interactive when their container breaks.|
|[SenseGlove_Dial](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Dial)|An objects that turns around a specific axis, using the Wrist movement as a refrence.|
|[SenseGlove_Door](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Door)|A SenseGlove_Hinge with events for opened and closed, as well as optional spawnable contents.|
|[SenseGlove_Drawer](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Drawer)|An object with optional handles, that moves only along a specified axis.|
|[SenseGlove_Grabable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Grabable)|An object that can be picked up and thrown.|
|[SenseGlove_Hinge](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Hinge)|An object that can rotate along a specific axis, assisted by Unity [HingeJoint](https://docs.unity3d.com/Manual/class-HingeJoint.html)s.|
