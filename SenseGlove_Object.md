The SenseGlove_Object script uses several classes within the DLL access the data from a SenseGlove. No matter your application, you will most likely use this script.
Drag this script into your scene, and you can access a single SenseGlove’s data: Every Update(), this class retrieves the latest data, such as joint angles and battery level. It also ensures that all resources and connections are properly disposed of when the program shuts down again.
 

## Communication Settings
The communication settings determine how Unity will establish a connection with the glove via the connectionMethod variable. 

### connectOnStartUp
Set this Boolean to true if you wish to look for SenseGloves once the application starts. If you wish to manually decide when the SenseGlove_Object connects, set this Boolean to false and use the RetryConnection() method instead.

### connectionMethod
This enumerator determines how the connection is established. Its default value is FindNextGlove, which will have the SenseGlove_Object connect to the first unconnected glove, if any are available. FindNextRightGlove and FindNextLeftGlove work the same way, but will specifically connect to a left- or right handed glove. Finally, the HardCoded connection method has the script connect to the port listed in the address variable. The type of connection depends on the address format.

### address
The address that the SenseGlove is connected to, or will connect to in case the connectionMethod is set to HardCoded. It is always set to the correct value during each Update().

### rightHand
Shows if the glove connected to this SenseGlove_Object is a left or right hand. It is always set to the correct value during each Update().

## HandModel Settings
These settings apply to the kinematic model of the hand that is used by the SenseGlove. By changing them, you can decrease the amount of calculations required by the DLL, and use only the data relevant for your project. 

### updateTo
You can change the level of kinematic calculations using the UpdateTo variable. Most calculations, such as the Hand Angles, require that we have access to the latest Glove Positions first.
Updating to the GlovePositions will give you enough to create a model of the SenseGlove, while updating to the HandAngles will give you access to the joint (Euler) angles relative to the previous joint. Finally, updating all the way to HandPositions will give you the location of each joint in the hand [x,y,z, in mm], relative to the common origin.

### updateWrist
Using the updateWrist, you can determine if the SenseGlove’s wrist model is also updated. This can be done ‘on the fly’. Note that this option is disabled automatically when the SenseGlove_Object is tracked by a SenseGlove_WireFrame that is attached to the wrist.

### foreArm
By entering a GameObject into the foreArm property of the SenseGlove_Object, that object is treated as the ‘lower arm’ for its wrist model. This GameObject’s orientation will become the ‘base’ position for the hand. If you are not using the lower arm functionality of the SenseGlove, you may ignore this setting.
