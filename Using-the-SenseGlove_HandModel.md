A tutorial on how to integrate your own virtual hand model with the SenseGlove SDK, using the [SenseGlove_HandModel script](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel).

# 1 - Preparing the model

The kinematic model of the Sense Glove SDK uses a specific coordinate system, which can be seen below. To integrate one's own hand model, it should match this coordinate system in Unity. 

![Unity Coordinate System](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/Unity%20Coordinate%20System.png?raw=true)

Finally, one must add a SenseGlove_HandModel script to their model, preferably to the base GameObject that contains the model.

# 2 - Assign the Forearm and Wrist
Like any public variable, the foreArm and wrist transfroms can be assigned via the inspector.

# 3 - Collecting finger joints


# 4 - Adding Force Feedback colliders




