This guide will help you set up the Sense Glove in your Virtual Reality (VR) project. It is assumed that your VR project allows for positional tracking in some way.

The Sense Glove SDK does not rely on any 3rd party plugins, and is designed to work in any 3D Unity project, both with and without VR. Therefore, it does not come with any VR toolkits, such as Valve's SteamVR plugin. These will need to be installed seperately.

### Set up your VR scene
Set up your VR project as per the instructions of your system, preferably in an empty scene. For example, you could use an HTC Vive HMD, the plugin of which can be found [here](https://www.assetstore.unity3d.com/en/#!/content/32647). 

Ensure that your VR system is set up correctly before proceeding with the next step, especially when working with the [HTC Vive Trackers](https://www.vive.com/eu/vive-tracker-for-developer/) 

### Drag and drop the hand model
If you are using a [custom hand model](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Creating-your-own-hand-model), simply drag and drop it into your scene, and set it as a child object to the GameObject that is tracked by the VR System. 


### Alternative Tracking
There is an alternate method to make the glove track your GameObject: If it is using the SenseGlove_WireFrame prefab, you can assign the desired GameObject to its `trackedObject` property. This can be any GameObject that you track, either through your VR system or through traditional contollers. 

Use this option if you wish to keep the Sense Glove prefab part of its on separate group.

### Types of position tracking
With the standard SDK prefabs it is possible to track the glove directy, or to track the position of the forearm, and having the Sense Glove's on board IMU handle the hand orientation. The latter will create a greater level of immersion, but will take more time to set up.

You can change the type of psoition tracking through the SenseGlove_Wireframe's 'anchorPoint' option. Setting this tho 'Wrist' will have the prefab remove its lower arm collider, and track the glove itself. Note that this option altomatically disables the SenseGlove's wrist movement, since this is now tied to the tracked object.
 
Setting the anchorPoint to 'ForeArm' will have the prefab tracking the foreArm, and the Sense Glove's IMU will keep track of the hand orientation. This option requires an additional calibration step, which is detailed [here](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Calibration#wrist). 


## Troubleshooting

- When using the standard prefabs, ensure that the `trackedObject` in the `SenseGlove_Wireframe` script is unassigned, especially if you set up your scene from one of the examples in the SDK. The SenseGlove_Wireframe gives priority to track any assigned `trackedObject`. 