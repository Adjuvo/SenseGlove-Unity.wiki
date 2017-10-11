A tutorial on how to integrate your own virtual hand model with the SenseGlove SDK, using the [SenseGlove_HandModel script](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel).

# 1 - Preparing the model

The kinematic model of the Sense Glove SDK uses a specific coordinate system, which can be seen below. To integrate one's own hand model, it should match this coordinate system in Unity. 

![Unity Coordinate System](https://github.com/Adjuvo/SenseGlove-Unity/blob/master/Images/Unity%20Coordinate%20System.png?raw=true)

# 2 - Collecting finger joints
One of the more complex steps, collecting the finger joints can be done one of two ways; via the inspector or via code.

## Via the inspector
The simplest way to assign figner joints, which is done by adding the [SenseGlove_VirtualHand](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_VirtualHand) script to the hand model.

Via the inspector, one should assign the Transforms for each finger via the `thumbJoints`, `indexFingerJoints`, `middleFingerJoints`, `ringFingerJoints`, and `pinkyJoints` variables. These public `List<Transfrom>` variables will have an initial size of 0, which should be set to 3 before assignment. 

# Via code
Slightly more complex, but also allows for more freedom. This step requires one to create a new script; one that extends the [SenseGlove_HandModel](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_HandModel) class. 

Assigning the finger joints is done by implementing the `CollectFingerJoints()` method. The purpose of this method is to collect a "list of lists of Transforms" (`List<List<Transfrom>>`), that contains the finger joints, from thumb to to pinky, from proximal to distal, and to assign it to the SenseGlove_Handmodel's fingerJoints variable. Take a look at this example from the [SenseGlove_Hologram](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Hologram) script:
```
/// <summary> 
/// Collect a proper (finger x joint) array, and assign it to this.fingerJoints(). Use the handRoot variable to help you iterate. 
/// For this HandModel, the actual rotation joints are hidden a few children deep from the handRoot.
/// </summary>
protected override void CollectFingerJoints()
{
    this.fingerJoints.Clear();
    foreach (Transform fingerRoot in handRoot)
    {
        List<Transform> fingerList = new List<Transform>();
        {
            fingerList.Add(fingerRoot.GetChild(0));
            fingerList.Add(fingerRoot.GetChild(0).GetChild(0).GetChild(0));
            fingerList.Add(fingerRoot.GetChild(0).GetChild(0).GetChild(0).GetChild(0).GetChild(0));
        }
        this.fingerJoints.Add(fingerList);
    }
}
```

# 3 - Assign the Forearm and Wrist
Like any public variable, the foreArm and wrist transfroms can be assigned via the inspector.

# 4 - Adding Force Feedback colliders




