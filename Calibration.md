When a new SenseGlove object is created, a default hand model is used. To get the most out of your SenseGlove, you calibrate its mathematical model to use your finger lengths and joint positions. Both are required for optimal performance of the virtual hand model. 

## Fingers

The SenseGlove team has developed an algorithm to determine the wearer’s finger lengths and MCP joint positions, based on three positions shown below, which is wrapped in the _SenseGlove_Object.NextCalibrationStep()_ method. 

![Three Calibration Points.](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/Finger%20Calibration.jpg?raw=true)

The algorithm determined the radius and origin of a circle, based on 3 points. In this situation, the MCP joint is the origin, and the total finger length is the radius. By multiplying the total finger length with a set of ratio’s, it determines the individual lengths. For this algorithm, any three points will do in any order, but the further apart the three calibration points are, the more accurate the result.  

The first time the _NextCalibrationStep()_ is called, no position is stored, but a (debug) message is printed. 
By calling the NextCalibrationStep() method three more times for each of the steps, you can complete the calibration, receiving new instructions with each step. Once the last calibration step completes, the _SenseGlove_Object_ fires the _OnCalibrationFinished_ event, which can be used to rescale your hand model.

## Thumb
An experimental method to calculate the thumb length and CMC position is available through the _SenseGlove_Object.CalibrateThumb()_ method. This method uses the thimble of the index finger as a 'feeler' or 'probe' to estimate the CMC joint position.

To perform this calibration, enusre that your are wearing the glove on at least your thumb. Next, remove the glove from your index finger, and place its thimble on your CMC joint. Then, call the _CalibrateThumb()_ function. The SenseGlove should now have an estimation of your CMC joint position, which it uses to calculate the total length of the thumb.

![Using the thimble as a feeler.](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/CMC%20Probing.png?raw=true)

## Creating your own calibration
You might decide to try your hand at making your own calibration algorithm, or maybe you want to load or save a calibration profile. The _SenseGlove_Object_ offers two wrapper functions to interact with the finger lengths used in the DLL: The _GetFingerLengths()_ and _SetFingerLengths()_ methods. 

The _GetFingerLengths()_ method gives you a 5x3 array containing the lengths of each finger segment of each finger, in mm. The _SetFingerLengths()_ method takes the same 5x3 array as an input, and updates the finger lengths that are used in the DLL. The latter method should be used when your custom calibration algorithm finishes, so that the mathematical model has access to the latest finger lengths.

If you’re also working with the MCP or CMC joint positions, you can update these using the _GetStartJointPositions()_ and _SetStartJointPositions()_ method. These methods work with another 5x3 array containing the x,y,z positions of the first joints or each finger, relative to the common origin. 

## Wrist
The Inertial Measurement Unit inside the SenseGlove knows nothing about the virtual world. The wrist model calibration tells the SenseGlove where its forearm is. After calibration, all wrist movement is performed relative to this forearm. 

![Wrist Calibration.](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/Wrist%20Calibration.png?raw=true)

The wrist calibration can be called via the SenseGlove_Object.CalibrateWrist() function. This function automatically uses the orientation of the SenseGlove_Object’s foreArm, if available. You can also pass a Quaternion rotation to use as a forearm instead.
This calibration is called automatically when connecting to a SenseGlove. Of course, if you are not using the wrist model, or you have a tracker mounted directly onto your SenseGlove, this calibration step is not required. 
