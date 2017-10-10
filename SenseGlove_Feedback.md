Attacked to sphereColliders to calculate the force feedback level based on the chosen method and the material properties of the touched object.

The SenseGlove_Feedback collider is automatically assigned a kinematic Rigidbody, which means it can also trigger force feedback on objects that do not have a Rigidbody. If only triggers force feedback if a touched object has a [SenseGlove_Material](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Material) or [SenseGlove_Interactable](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Interactable) script attached.

## Properties

|Type|Name|Decription|
|---|---|---|
||touch|The SphereCollider that this feedback script uses to determine collision. Is set to isTrigger every Update.|
||touchedObject|The object that this feedback script is currently touching. Useful for objects with multiple (overlapping) colliders.|
||handModel|The SenseGlove_HandModel script to which this feedback collider, used for Glove Detection.|
||dist|How far this feedback collider has entered into the touched object's collider.|
||motorLevel|The latest force feedback level according to this feedback collider.|

## Methods

|Type|Name|Decription|
|---|---|---|
||SetUp(SenseGlove_HandModel)|Setup the Feedback Collider to use the chosen handmodel as a parent. It will use this parent's force feedback type.|
