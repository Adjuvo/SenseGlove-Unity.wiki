Section explaining (visually) the coordinate system and variables related to the SenseGlove.

The SenseGlove_Object allows access to its GloveData, which can be seen as a ‘snapshot’ of all of the SenseGlove’s values for this particular frame. This GloveData is updated with every Update() event in Unity and converted into a SenseGlove_Data object. The SenseGlove_Data, which contains the GloveData converted into Unity-friendly variables, can be accessed by other scripts using the GloveData() method. 
Note that both GloveData and SenseGlove_Data are copies from the GloveData contained within the DLL, and that any changes made to these objects will not be passed back to the SenseGlove object. If you wish to change any of the values within the SenseGlove (which you shouldn’t unless you know what you are doing), use the wrapper functions provided through the SenseGlove_Object script.

## Initialization
Upon connecting, the DLL will begin to load glove-specific data from the SenseGlove, referred to as ‘constants’, which takes a few milliseconds. These constants include the lengths and number of segments in the glove, as well as other data that is required before it can begin calculations. It is therefore advised to subscribe scripts that are dependent on glove-specific data for their initialization to the OnGloveLoaded event of the SenseGlove_Object. This event fires just after the constants have been received and parsed.

## Format & Notation
The SenseGlove_Data follows anatomical terms; always working from thumb to pinky, from proximal (closest to the body) to distal (furthest from the body).
All Euler angles in the DLL are given in degrees, while all positions are given in millimeters, relative to a common origin. Both the hand and the glove positions are relative to this common origin. Quaternion rotations are also given relative to the common origin. 

## Multidimensional Arrays
Within the SenseGlove_Data, you will find a number of multidimensional arrays. These are used to separate the different types of data for each joint in the hand and the glove. Because one can iterate over these arrays, it keeps the models flexible.
When dealing with 2-dimensional (N x M) arrays, the first index (N) is used to indicate the fingers, from the thumb (0) to the pinky (4). The second index (M) is used to access a specific point / joint in that array, from proximal to distal.
 
## Coordinate System
The SenseGlove_Data uses Unity’s left-handed coordinate system. This coordinate system is the same for both the left- and right hand. Currently, the common origin is placed in the index finger link of the glove, where it meets the main body of the glove.


•	The x-axis is aligned along the metacarpal bone of the middle finger.
•	The y-axis runs perpendicular to the hand palm, going up from the dorsal side of the hand.
•	The z-axis points towards the thumb of the right hand, and towards the pinky of the left hand.

When working with joint angles, note that pronation/supination and abduction/adduction have opposite signs (+/-) for a left- and right hand due to them being opposite sides of the body. 

•	Pronation / Supination, a.k.a. the twist of the finger, is the angle around the x-axis (roll).
•	Abduction / Adduction, a.k.a. the spreading of the fingers, is the angle around the y-axis (yaw).
•	Flexion / Extension of the finger is the angle around the z-axis (pitch)
