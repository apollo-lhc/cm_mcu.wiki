There are two ways to load a new firmware onto the TM4C.  These instructions refer to 

1. If you have a SEGGER J-Link programmer connected, follow the [instructions](https://github.com/apollo-lhc/cm_mcu/wiki/Recovering-a-locked-TM4C#re-programming-via-jlinkexe) in the page to recover a locked TM4C. If you are using Eclipse or some other debugger it might be as simple as starting a debugging session.
2. If you do not have a Segger (normally not installed on the board) the alternative is to use the front panel cable to install a new binary via the boot loader.