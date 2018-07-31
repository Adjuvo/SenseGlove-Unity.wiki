*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Util*

Manages Calibration Profiles of different users for a single SenseGlove_Object.
This script must be attached to a GameObject with a SenseGlove_Object attached, and only one of these scripts can be added to the same GameObject.

*With a number of changes to the Sense Glove Solving Algorithms and Calibration arhitecture, this script is due for high maintenance, and is not included in the SDK (v0_20).

Parent Class : [Monobehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)

## Properties
|Type|Name|Description|
|---|---|---|
|string|userName|The name of the profile that is assigned to this glove during Unity's Start() method. Change it during Awake() to apply a different profile.|

## Methods
|Type|Name|Description|
|---|---|---|
||SetProfile(string)|If this user exists within the database, apply their hand profile to this SenseGlove_Object.|