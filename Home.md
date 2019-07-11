# Apollo SM microcontroller

This project is a c/c++ based project that is used on the Apollo Microcontroller. See the README.md file for build instructions.

The code is organized in the following manner.  At the top level there are two directories, `common` and `projects` that are local. The `driver lib` and `inc` directories are copied from the TIVAWARE library (should probably reconsider this.) The `common` directory has functions that are useful for different projects. 

The projects directory contains a few projects used to bring up the MCU and the main project, called _project2_ (clearly needs to be renamed.) This project is FreeRTOS based and currently is used to control the power supplies for the CM and monitor the board. Currently no action is taken based on the measured currents, temperatures or voltages except print messages to the console.

As of 7/11 the project has a few tasks. 
```
% task-stats
Task     State   Time  Fraction    #
************************************************
CON		        1798		<1%
IDLE		     8498691		98%
ADC		        1634		<1%
LED		           0		<1%
POW		       40943		<1%
MON		       46038		<1%
```
The tasks are a console task `CON`, a task to monitor input voltages via the built-in ADC `ADC`, a task to manipulate the red LED `LED`, a task to monitor the PMBUS registers on the power supplies `MON` and a supply to monitor the DC-DC power supplies themselves `POW`. The `IDLE` task is the FreeRTOS idle task. 

See the table above right for other wiki pages.