## Finger Tracking
A Calibration Scene can be found in the [SenseGlove > Calibration](https://github.com/Adjuvo/SenseGlove-Unity/tree/master/SenseGlove/Calibration) folder. Running this scene will guide the user though the process of calibrating their virtual hand parameters. 

The results of this calibration is stored on disk, in the  `MyDocuments/SenseGlove/Calibration/` directory, and can used by all applications that have been built with SenseGlove SDK 1.2.

As per Unity SDK v1.2, the SenseGlove solves its hand poses through an interpolation model, and it is not possible to change the solver manually until the next update, which focuses on improving the Finger Tracking through a different algorithm.

## Wrist Tracking / IMU
The Inertial Measurement Unit (IMU) inside the SenseGlove knows nothing about the virtual world. The wrist calibration tells the SenseGlove where its forearm is. After calibration, all wrist movement is performed relative to this forearm. Of course, if you are not using the wrist movement, or you have a tracker mounted directly onto your SenseGlove, this calibration step is not required. 

![Wrist Calibration.](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/Wrist%20Calibration.png?raw=true)

The wrist calibration can be called via the ~SG_HandAnimator~ script's `CalibrateWrist()` function.
The calibration method is called automatically when connecting to a SenseGlove. 

