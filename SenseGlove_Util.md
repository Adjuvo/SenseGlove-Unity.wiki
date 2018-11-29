*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Util](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Utility-Scripts)*

*Namespace : UnityEngine / Parent Class : Object*

## Description
Contains utility methods to convert between Unity's left handed coordinate system and the right handed coordinate system witin the DLL. It also contains several ToString() methods to help debugging.

## Methods
|Type|Name|Description|
|---|---|---|
|(s) string|ToString(Vector3)|Convert a Unity Vector3 to a string with a greater precision than the default method.|
|(s) string|ToString(Quaternion)|Convert a Unity Quaternion to a string with a greater precision than the default method.|
|(s) string|ToString(float[])|Convert a float[] to a string with a greater precision than the default method.|
|(s) string|ToString(int[])|Convert an int[] to a string representation.|
|(s) Vector3|ToUnityPosition(Vect3D[])|Convert a Dll position vector into a Unity Position.|
|(s) Vector3[]|ToUnityPosition(Vect3D[])|Convert an array of Dll position vectors taken from the DLL into a Vector3[].|
|(s) Vect3D[]|ToPosition(Vector3)|Convert from a unity vector3 to a position vector used in the DLL.|
|(s) Vect3D[][]|ToPosition(Vector3[])|Convert an array of unity positions back into an array used by the DLL.|
|(s) Quaternion|ToUnityQuaternion(Quat)|Convert a quaternion taken from the DLL into a Unity Quaternion.|
|(s) Quat|ToQuaternion(Quaternion)|Convert a unity Quaternion into a quaternion rotation used in the DLL.|
|(s) Vector3|ToUnityEuler(Vect3D)|Convert a set of euler angles from the DLL into the Unity notation.|
|(s) Vect3D|ToEuler(Vector3)|Convert a unity eulerAngles notation into one used by the DLL.|
|(s) float|NormalizeAngle(float)|Normalize an angle (in degrees) such that it is within the -180...180 range. |
|(s) Vector3D|NormalizeAngles(Vector3)|Normalize a set of (euler) angles to fall within a -180... 180 range.|
|(s) Vector3|CalculateAngularVelocity(Quaternion, Quaternion)|Calculate the angular velocity of a GameObject, using its current rotation and that of the previous frame.|