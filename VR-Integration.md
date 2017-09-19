This guide will help you set up the Sense Glove in your Virtual Reality (VR) project. It is assumed that your VR project allows for positional tracking in some way.

The Sense Glove SDK does not rely on any 3rd party plugins, and is designed to work in any 3D Unity project, both with and without VR. Therefore, it does not come with any VR toolkits, such as Valve's SteamVR plugin. These will need to be installed seperately.

### Install your VR system.
Set up your VR project as per the instructions of your system, preferably in an empty scene. For example, you could use an HTC Vive HMD, the plugin of which can be found [here](https://www.assetstore.unity3d.com/en/#!/content/32647). 

Ensure that your VR system is set up correctly before proceeding with the next step, especially when working with the [HTC Vive Trackers](https://www.vive.com/eu/vive-tracker-for-developer/) 

### Drag and drop the hand model
If you are using a [custom hand model](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Creating-your-own-hand-model), simply drag and drop it into your scene, and set it as a child object to the GameObject that is tracked by the VR System. 


- Explain the two tracking methods : Parent or TrackedObject

- Explain the difference between anchor points when using TrackedObject
