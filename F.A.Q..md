## Hardware Troubleshooting

**Q: My SenseGlove keeps disconnecting, then connecting again.**

A: The SenseGlove is trying to initialize its Inertial Measurement Unit; the sensor that measures wrist movement. This chip has trouble ‘waking up’ sometimes, so we have to keep resetting it until it does. The glove should sort itself out in a few seconds, but if you cannot stand the connection sound, try unplugging the glove, then plug it back in.

**Q: My virtual fingers are moving erratically or are spasming.**

A: Unfortunately, the SenseGlove prototypes see heavy use during their lifetime, and it is possible that some of the sensors have been worn out. Please contact the SenseGlove team to arrange a suitable replacement.

**Q: One or more of my virtual fingers are not moving.**

A: Open the diagnostics scene and check the model of the SenseGlove. Try to move a few of the individual segments of your glove to test if they are moving as expected. If none of them are moving, please ensure the glove is still connected and is not resetting itself. If some of the glove segments are not moving, or are moving in an odd way, one of the sensors might be broken. Please contact the SenseGlove team to arrange a suitable replacement.

**Q: The SenseGlove wrist orientation does not match that of my hand.**

A: Not all Inertial Measurement Units are positioned the same way inside each SenseGlove. Prototypes 1 to 11 make use of a software based correction contained within the SenseGlove_Object script to compensate. If you are using prototype 1 to 11, this issue is fixed by updating your Unity Package to at least version 0.7, which contains all of the hardware corrections.
Prototypes 12 and onward will have this hardware correction built into their firmware. If you are using one of these gloves and the wrist orientation does not match, contact the Adjuvo Team.

**Q: I don’t feel any force feedback. Is my SenseGlove broken?**

A: Your SenseGlove is fine. The first prototypes do not have force feedback yet. 

## Software Development

**Q: Why do I have to wait before the DeviceScanner has identified my SenseGlove(s)? Can you not just give me a list of all connected SenseGloves?**

A: Because in Unity, we can only access a list of all connected Serial Port addresses, nothing more. 
Certain other devices, such as Arduino boards, WIFI-dongles or USB-screens, also work via Serial Ports and will show up in this list. To ensure we are not trying to connect to your screen, we send an identification request to every connected device, which takes the SenseGlove a few milliseconds to respond to, hence the real-time delay. 

**Q: Why does the glove take a few milliseconds to get ‘ready’?**

A: Because each glove has different size(s), certain hardware-related variables are actually stored on the device itself. Until we know these variables, it is impossible to perform kinematic calculations. 
After identification, we load these variables, such as the lengths of each glove segment, from the device which, again, takes a few milliseconds to complete. 
If you require glove-related variables for initialization, you can subscribe to the OnGloveReady event of the SenseGlove_Object Script for your setup methods.

**Q: Why is the keyword ‘this’ used so frequently in your code?**

A: Unity Scripts contain a lot of global variables (class attributes), which are used together with local or temporary variables. We use the ‘this’ keyword in to make a clear distinction between a global variable and local variables.

**Q: Why did you use a right-handed coordinate system if Unity uses a left-handed coordinate system?**

A: Because the mathematics behind the SenseGlove were not initially designed with Unity in mind. The coordinate system was chosen to be intuitive from a physiotherapy point of view. 
