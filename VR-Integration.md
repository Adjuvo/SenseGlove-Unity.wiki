This guide will help you set up the Sense Glove in your Virtual Reality (VR) project. We assume that you are familliar with the Unity environment and that your VR project allows for positional tracking in some way.

The Sense Glove SDK does not rely on any 3rd party plugins, and is designed to work in any 3D Unity project, both with and without VR. Therefore, it does not come with any VR toolkits, such as Valve's SteamVR plugin. These will need to be installed seperately.

## Setting Up
[![Installation Instructions](https://img.youtube.com/vi/okSigP6aztE/0.jpg)](https://www.youtube.com/watch?v=okSigP6aztE)
[![Linking your gloves to VR](https://img.youtube.com/vi/AqDQuS2Xvhk/0.jpg)](https://www.youtube.com/watch?v=AqDQuS2Xvhk)

The images above link to tutorial videos. If you prefer written instructions, keep on reading.

### Set up your VR scene
Set up your VR project as per the instructions of your system. For example, you could use an HTC Vive HMD, the plugin of which can be found [here](https://www.assetstore.unity3d.com/en/#!/content/32647). 

Test your VR system, and ensure it is set up correctly before proceeding with the next step, especially when working with the [HTC Vive Trackers](https://www.vive.com/eu/vive-tracker-for-developer/) 

### Drag and drop the hand model
If you are using the SenseGlove SDK's prefab hand model, or have [set up your own](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Creating-your-own-hand-model), simply drag and drop it into your scene, and set it as a child to the GameObject that is tracked by the VR System. If required, adjust the model's local rotation and position so that it matches the way your tracked object is connected to the hand. Depending on the scale of your application, you might need to adjust the size (scale) of the virtual hand model.

### Testing
Run the scene and verify that you can control the hand with the Sense Glove, and that its position matches that of your tracked object. 

## Types of position tracking
With the Sense Glove it is possible to either track the wrist directy, or to track the position of the forearm, and having the Sense Glove's on board IMU handle the wrist orientation. The latter will create a greater level of immersion, but will take more [steps to calibrate](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Calibration#wrist).

If only the finger movement is required for your application, you should set the `updateWrist` variable of either your [SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object) or [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel) script to `false`. If you wish to have both forearm- and wrist tracking, you must set the `updateWrist` variable on both scripts to `true`, which is the default value.


## Troubleshooting

### The VHM is not visible inside the scene
- Ensure that the parent of the VHM is active within the scene. HTC Vive Trackers, for example, do not show up in the scene unless they are turned on and within the play area.

### The Prefab is visible, but both the hand and wrist remain in a static position
- Ensure that the Sense Glove is connected to the system, and that you are trying to connect to the correct VHM: Connecting a right-handed Sense Glove to a right handed VHM.
- As a last effort, you can check the SenseGlove_Object script(s) in your scene; ensuring that its ConnectionMethod is set to the correct version of `FindNextGlove`, `FindNextRightHand` or `FindNextLeftHand` 