Contains utility methods to convert between Unity's left handed coordinate system and the right handed coordinate system witin the DLL. It also contains several ToString() methods to help debugging.

## Methods
||returns|Name|Description|
|---|---|---|---|
|s|string|ToString(Vector3)|Convert a Unity Vector3 to a string with a greater precision than the default method.|
|s|string|ToString(Quaternion)|Convert a Unity Quaternion to a string with a greater precision than the default method.|
|s|string|ToString(float[])|Convert a float[] to a string with a greater precision than the default method.|
|s|Vector3|ToUnityPosition(float[])|Convert a float[3] position taken from the DLL into a Unity Position.|
|s|Vector3[]|ToUnityPosition(float[][])|Convert an array of float[3] positions taken from the DLL into a Vector3[].|
|s|float[]|ToPosition(Vector3)|Convert from a unity vector3 to a float[3] used in the DLL.|
|s|float[][]|ToPosition(Vector3[])|Convert an array of unity positions back into an array used by the DLL.|
|s|Quaternion|ToUnityQuaternion()|Convert a float[4] quaternion taken from the DLL into a Unity Quaternion.|
|s|float[]|ToQuaternion()|Convert a unity Quaternion into a float[4] used in the DLL.|
|s|Vector3|ToUnityEuler(float[])|Convert a set of euler angles from the DLL into the Unity notation.|
|s|float[]|ToEuler(Vector3)|Convert a unity eulerAngles notation into one used by the DLL.|
|s|float|NormalizeAngle(float)|Normalize an angle (in degrees) such that it is within the -180...180 range. |
|s|Vector3|CalculateAngularVelocity(Quaternion, Quaternion)|Calculate the angular velocity of a GameObject, using its current rotation and that of the previous frame.|