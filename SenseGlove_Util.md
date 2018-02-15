Contains utility methods to convert between Unity's left handed coordinate system and the right handed coordinate system witin the DLL. It also contains several ToString() methods to help debugging.

## Methods
||Name|Description|
|---|---|---|
|s|ToString(Vector3)|Convert a Unity Vector3 to a string with a greater precision that it default method.|
|s|ToString(Quaternion)|Convert a Unity Quaternion to a string with a greater precision that it default method.|
|s|ToString(float[])|Convert a float[] to a string with a greater precision that it default method.|
|s|ToUnityPosition(float[])|Convert a float[3] position taken from the DLL into a Unity Position.|
|s|ToUnityPosition(float[][])|Convert an array of float[3] positions taken from the DLL into a Vector3[].|
|s|ToPosition(Vector3)|Convert from a unity vector3 to a float[3] used in the DLL.|
|s|ToPosition(Vector3[])|Convert an array of unity positions back into an array used by the DLL.|
|s|ToUnityQuaternion()|Convert a float[4] quaternion taken from the DLL into a Unity Quaternion.|
|s|ToQuaternion()|Convert a unity Quaternion into a float[4] used in the DLL.|
|s|ToUnityEuler(float[])|Convert a set of euler angles from the DLL into the Unity notation.|
|s|ToEuler(Vector3)|Convert a unity eulerAngles notation into one used by the DLL.|
|s|NormalizeAngle(float)|Normalize an angle (in degrees) such that it is within the -180...180 range. |
|s|CalculateAngularVelocity(Quaternion, Quaternion)|Calculate the angular velocity of a GameObject, using its current rotation and that of the previous frame.|