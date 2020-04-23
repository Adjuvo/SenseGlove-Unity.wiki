*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Util*

namespace: `Util`

Ensures that .txt files are properly handled by Unity. It can, of course, be used for other purposes.

## Methods
|Type|Name|Description|
|---|---|---|
|(s) bool|SaveTxtFile(string, string, string[], bool)|Attempt to save a string[] to a filename within a desired directory. Returns true if succesful. Can append or overwrite the file.|(s)bool|ReadTxtFile(string, out string[])|Attempt to read all lines from a file and place them in the string[]. Returns true if succesful. If unable to open the file, the string[] will be empty.|
|(s) bool|ReadTxtFile(string, out string[])|Attempt to read all lines from a file and place them in the string[]. Returns true if succesful. If unable to open the file, the string[] will be empty.|