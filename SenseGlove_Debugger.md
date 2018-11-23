*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > [Util](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Utility-Scripts)*

*Namespace : UnityEngine / Parent Class : MonoBehaviour*

## Description
A class to recieve debug messages from both the SenseGloveCs.dll and the SenseGlove Unity SDK. As a developer, you can control which of these messages end up on your console.

## Properies
|Type|Name|Description|
|---|---|---|
|SenseGloveCs.DebugLevel|debugLevel|Determines the level of debug messages recieved from the SenseGloveCs dll, ranging from disabled to reporting which connections are found and enabled. Higher levels of debugging also inlude the messages from lower levels.|
|bool|unityEnabled|Enable or disable debug messages from the SenseGlove Unity SDK.|

## Methods
Used mainly by the Sense Glove SDK, though nothing stops a developer from using these methods to create their own toggle-able debug messages.

||Name|Description|
|---|---|---|
|(s)|Log(string)|Write a message to the Debug.Log() function of Unity if unityEnabled is true.|
|(s)|LogWarning(string)|Write a message to the Debug.Log() function of Unity if unityEnabled is true, but reporting it as a warning.|
|(s)|LogError(string)|Write a message to the Debug.Log() function of Unity if unityEnabled is true, but reporting it as an error.|
