## Getting Started
The default Wireframe model will suffice for testing purposes, but eventually you might want to control you own hand model with the Sense Glove. To do this, you only require an active [SenseGlove_Object](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object) script in your scene. Your model must have reference to this script in order to access its [data](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Data).  You can use the [source code](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/SenseGlove/Scripts/SenseGlove_WireFrame.cs) of the [SenseGlove_WireFrame](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_WireFrame) script as an example on how to access the data from a SenseGlove_Object and how to use it in you model.

## Setup
SenseGlove needs a few milliseconds after connecting to gather glove-specific data from the device. If your model depends on glove related variables (deviceID, right- or leftHand) for initialization, do not use Unity’s Start() method: Instead, you should subscribe to the `SenseGlove_Object.OnGloveLoaded` event, which fires just after all GloveData has been loaded from the SenseGlove, and its mathematical model is ready. 

## Update
With the variables in the SenseGlove_Data object, it is possible to create a fully articulated hand model. The `handAngles` and `relativeWrist`, combined with the `isRight` property, are most important to achieve this.

Most available hand models for Unity use a tree structure, where a joint’s rotation must be relative to the previous one. For these type of hand models, one should use the `handAngles` variable, given in Euler (Vector3) notation, which can easily be converted into quaternions using Unity’s `Quaternion.Euler(Vector3)` method. 

## Re-Sizing Fingers

You could choose to let your model re-size its finger lengths to match that of the user, after they complete [the calibration of their fingers](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Calibration). Doing so increases the accuracy of the on-screen model. You can subscribe to the `SenseGlove_Object.OnCalibrationFinished` event, which fires just after the new finger lengths are determined. It comes with finger calibration arguments that include the new finger lengths and new joint positions. Exactly how you implement the re-sizing depends on the structure of your hand model. 

Note that Unity will not allow you to modify the `Transform` of your hand model outside of the Main thread. The `OnCalibrationFinished` event might fire from a worker thread if you choose to offload the Calibration calculations.