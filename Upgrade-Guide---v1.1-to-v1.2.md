First, delete ‘old’ SenseGlove folder, and import v1.2

In you script’s that use the SenseGlove SDK
1. Find and Replace “SenseGlove_Object” with “SG_SenseGloveHardware”
1. Find and Replace “SenseGlove_” with “SG_”
1. Scripts using SenseGlove; either add `using SG;` at the top of the script, or add `SG.` in front of the class/function.
1. Remove the old prefabs “SenseGloveHand – Left / SenseGloveHand - Right” from your scene
1. Place the new SG_LeftHand and SG_RightHand into your scene
1. Link the left and right hand to the appropriate tracked objects (such as your VIVE Trackers).
