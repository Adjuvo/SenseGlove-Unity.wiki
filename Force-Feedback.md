The SenseGlove achieves its force-feedback by braking its glove sections in the grasping direction.
The force feedback is not yet fully integrated into the DLL at this revision of the Documentation. However, we can reveal several points which will prepare developers for its implementation:

1.	There is a limit to how many motor commands the SenseGlove can process. After all, it needs time to send back its sensor data. The DLL will guard against an overflow of commands.

2.	You can expect to send your force-feedback commands to the SenseGlove via a wrapper function in the SenseGlove_Object script; “SendForceFeedbackCommands()”. 

3.	This method will allow you to specify the type of response (step/ramp/pulse), its intensity, and its duration.

4.	The DLL will verify if the SenseGlove you are trying to reach has force-feedback capabilities. If not, the command is not sent. This means you can call the function without having to check if your SenseGlove actually has this capability.

5.	You will be able to check your SenseGlove’s capabilities through a HasFunction() method of the SenseGlove_Object script, which will take a GloveFunctions enumerator as input. For example: `if ( mySenseGlove.HasFunction(GloveFunction.ForceFeedback) ) {    }`

