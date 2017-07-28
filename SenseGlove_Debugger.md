A class to recieve debug messages from both the SenseGloveCs.dll and the SenseGlove SDK. As a developer, you can control which of these messages end up on your console.

## Properies
||Name|Description|
|---|---|---|
|(s)|dllEnabled|Enable or disable debug messages from the SenseGloveCs.dll.|
|(s)|unityEnabled|Enable or disable debug messages from the SenseGlove Unity SDK.|

## Methods
||Name|Description|
|---|---|---|
|(s)|Log(string)|Write a message to the Debug.Log() function of Unity if unityEnabled is true.|
