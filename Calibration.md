When a new SenseGlove object is created, a default hand model is used. To get the most out of your SenseGlove, you calibrate its mathematical model to use your finger lengths and joint positions. Both are required for optimal performance of the virtual hand model. 

## Wrist
The Inertial Measurement Unit inside the SenseGlove knows nothing about the virtual world. The wrist model calibration tells the SenseGlove where its forearm is. After calibration, all wrist movement is performed relative to this forearm. 

![Wrist Calibration.](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/Wrist%20Calibration.png?raw=true)

The wrist calibration can be called via the SenseGlove_Object.CalibrateWrist() function. This function automatically uses the orientation of the SenseGlove_Object’s foreArm, if available. You can also pass a Quaternion rotation to use as a forearm instead.
The calibration method is called automatically when connecting to a SenseGlove. Of course, if you are not using the wrist movement, or you have a tracker mounted directly onto your SenseGlove, this calibration step is not required. 

# Fingers

## 3D Kinematics
The Sense Glove's 3D Kinematics algorithm requires the finger lengths of its user to accurately determine thier joint angles.

The SenseGlove team has developed an algorithm to determine the wearer’s finger lengths and MCP joint positions based on three 'snapshots', like the three shown below. The algorithm determines the radius and origin of a circle, based on 3 points. In this situation, the MCP joint is the origin, and the total finger length is the radius. By multiplying the total finger length with a set of ratio’s, it determines the individual lengths. For this algorithm, any three points will do in any order, but the further apart the three calibration points are, the more accurate the result.  

![Three Calibration Points.](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/Finger%20Calibration.jpg?raw=true)

The thumb is calibrated in the same manner, using thumb abduction in place of finger flexion as seen in the figure below.

![Three Thumb Calibration Points.](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/Thumb%20Calibration.jpg?raw=true)

## Calibration Methods

The SenseGlove SDK offers three ways to perform finger calibration: Manual, Semi-Automatic and Automatic calibration, shown in the figure below. These methods are each called using SenseGlove_Object methods: `StartManualCalibration()`, `StartSemiAutoCalibration()` and `StartAutoCalibration()`. 

Each of these methods impact your application in different ways; one uses more computational power, another requires more memory and yet another requires more effort from the developer and/or user. Each of them causes the `SenseGlove_Object.OnCalibrationFinished` event to fire. 

![Manual, Semi-Automatic and Automatic calibration](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/CalibrationMethods.png?raw=true)

### Manual Calibration
Through Manual Calibration, the developer has full control of which three points are used for calibration, after calling the `StartManualCalibration()` method. Calling this method allows one to specify certain options, such as which fingers to calibrate. For easy implementation, the start function is already wrapped in the `NextCalibrationStep(Keycode)`.

When the developer decides to add a snapshot to the calibration sequence they call the `NextCalibrationStep(Keycode)` function. The Keycode variable is used to send a debug message to the developer via the console. It is possible to link this function to a key press, which is implemented in the [SenseGlove_Keybinds ](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Keybinds) script.

#### Options
|Name | Description |
| --- | --- |
|calculateAsync|Determine whether or not to run the calculations in a background thread.|

### Semi-Automatic Calibration
This calibration method gathers snapshots if the user holds their hand (a.k.a. the SenseGlove) steady for a specified amount of time, and if this snapshot is sufficiently different from the ones already recorded. 

#### Options
|Name | Description |
| --- | --- |
| calculateAsync |Determine whether or not to run the calculations in a background thread.|
| distinctionDistance | The minimal distance, in mm, the current snapshot must be from the others before it can be added to the collection. |
| steadyTime | The time the glove must remain 'steady' for before we can add its current position to the collection. |
| steadyDistance | The glove is considered 'steady' if all thimble positions remain within this distance, in mm, from its previous point(s). |

### Automatic Calibration
Another way to calibrate the finger lengths, which records a set of snapshots, then chooses which ones to use. This calibration function can run in the background, and does not require the user to take on a set of positions. However, the amount of snapshots it requires can take up a large amount of memory. To limit this, the Automatic calibration comes with a set of options, to limit the amount of memory it consumes.

Automatic calibration is started by calling the `StartAutoCalibration()` method. Through (optional) paramters, one can specify how many snapshots one wishes to collect, and/or how long the calibration takes. 

#### Options
|Name | Description |
| --- | --- |
|processAsync|Determine whether or not to process the snapshots and run the calculations in a background thread.|
| maxTime| The time, in seconds, during which to collect snapshots before processing begins. Set this value to 0 to ignore this constraint. |
| maxPoints | The number of snapshots to gather before processing begins. Set this value to 0 to ignore this constraint. |
| minPoints | The minimum amount of points that must be gathered before processing can begin, even if the time limit has passed. |

## Creating your own calibration
You might decide to try your hand at making your own calibration algorithm, or maybe you want to load or save a calibration profile. The _SenseGlove_Object_ offers two wrapper functions to interact with the finger lengths used in the DLL: The _GetFingerLengths()_ and _SetFingerLengths()_ methods. 

The _GetFingerLengths()_ method gives you a 5x3 array containing the lengths of each finger segment of each finger, in mm. The _SetFingerLengths()_ method takes the same 5x3 array as an input, and updates the finger lengths that are used in the DLL. The latter method should be used when your custom calibration algorithm finishes, so that the mathematical model has access to the latest finger lengths.

If you’re also working with the MCP or CMC joint positions, you can update these using the _GetStartJointPositions()_ and _SetStartJointPositions()_ method. These methods work with another 5x3 array containing the x,y,z positions of the first joints or each finger, relative to the common origin. 
