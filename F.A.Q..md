## Hardware Troubleshooting

**Q: One or more of my virtual fingers are not moving.**

A: Open the diagnostics scene and check the model of the SenseGlove. Try to move a few of the individual segments of your glove to test if they are moving as expected. If none of them are moving, please ensure the glove is still connected and is not resetting itself. If some of the glove segments are not moving, or are moving in an odd way, one of the sensors might be broken. In that case, please contact the SenseGlove team.


**Q: How fast does the SenseGlove update its variables?**

A: The SenseGlove sends its latest sensor data every 10ms, (100 times per second or 100Hz). However, it only performs calculations when the `Update()` function is called, so the actual update rate is dependent on your framerate. In doing so, slower computers will automatically run fewer calculations, while faster computers will run them more often. 
Both the HTC Vive and Occulus Rift use refresh rates of up to 90Hz, which means that the SenseGlove, with its 100Hz, will always have access to ‘fresh’ sensor data when the next frame is calculated.
It is possible to give the SenseGlove a fixed update rate by updating your SenseGlove_Object in Unity’s FixedUpdate() instead.


## Software Development

**Q: Why do I have to wait before the DeviceScanner has identified my SenseGlove(s)? Can you not just give me a list of all connected SenseGloves?**

A: Because in Unity, we can only access a list of all connected Serial Port addresses, nothing more. 
Certain other devices, such as Arduino boards, WIFI-dongles or USB-screens, also work via Serial Ports and will show up in this list. To ensure we are not trying to connect to your screen, we send an identification request to every connected device, which takes the SenseGlove a few milliseconds to respond to, hence the real-time delay. 

**Q: Why does the glove take a few milliseconds to get ‘ready’?**

A: Because each glove has different size(s), certain hardware-related variables are stored on the device itself. Until we know these variables, it is impossible to perform kinematic calculations. 
After identification, we load these variables, such as the lengths of each glove segment, from the device which, again, takes a few milliseconds to complete. 
If you require glove-related variables for initialization, you can subscribe to the OnGloveLoaded event of the [SenseGlove_Object script](https://github.com/Adjuvo/SenseGlove-Unity/wiki/SenseGlove_Object#events) for your setup methods.

**Q: Why is the keyword ‘this’ used so frequently in your code?**

A: Unity Scripts contain a lot of global variables (class attributes), which are used together with local or temporary variables. We use the ‘this’ keyword to make a clear distinction between a global variable and local variables.

**Q: Why are the SenseGlove’s Quaternion rotations all relative to a common origin?**

A: It makes it easier to calculate the inverse kinematics of the hand and to calibrate finger lengths. If you require a quaternion rotation relative to the previous joint, use the handAngles variable instead. This array contains the output from the inverse kinematics: Euler angles relative to the previous joint. These can then be converted into a quaternion using the Quaternion.Euler(Vector3) method.

**Q: My SenseGlove connects fine in the Unity Editor, but when I build my project into an executable, the glove refuses to connect**

A: The SenseGlove relies on the `System.IO.Ports` assembly to achieve communication with the SenseGlove. This assembly is not included in Unity's `.Net 2.0 subset`. This can be fixed by changing the _API Compatibility Level_ of your project to `.Net 2.0` in its player settings (Edit > Project Settings > Player). Note that changing this setting means that your project is no longer cross-compatible with Web, iPhone, or Android. 


## Legacy Prototypes (The Sense Glove Mk12)

**Q: My SenseGlove keeps disconnecting, then connecting again.**

A: The SenseGlove is trying to initialize its Inertial Measurement Unit; the sensor that measures wrist movement. This chip has trouble ‘waking up’ sometimes, so we have to keep resetting it until it does. The glove should sort itself out in a few seconds, but if you cannot stand the connection sound, try unplugging the glove, then plug it back in.

**Q: My virtual fingers are moving erratically or are spasming.**

A: Unfortunately, the Mk 12 SenseGlove prototypes see heavy use during their lifetime, and it is possible that some of the sensors have been worn out. Please contact the SenseGlove team to arrange a suitable replacement.


**Q: The SenseGlove wrist orientation does not match that of my hand.**

A: Not all Inertial Measurement Units are positioned the same way inside each SenseGlove. Prototypes 1 to 11 make use of a software based correction contained within the SenseGlove_Object script to compensate. If you are using prototype 1 to 11, this issue is fixed by updating your Unity Package to at least version 0.7, which contains all of the hardware corrections.
Prototypes 12 and onward will have this hardware correction built into their firmware. If you are using one of these gloves and the wrist orientation does not match, contact the SenseGlove Team.

**Q: I don’t feel any force feedback. Is my SenseGlove broken?**

A: Your SenseGlove is fine. The first prototypes do not have force feedback yet. 