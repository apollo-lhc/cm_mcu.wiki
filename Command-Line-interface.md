# Command line interface
The CL is available via the UART (front panel or eventually Zynq). As of 7/11 the available commands are listed below. 

The I2C controllers that can be currently addressed are 
1. I2C 1 (for power supplies)
2. I2C 2 (for clock synthesizer)
3. I2C 3 (for FF devices on the VU7P)
4. I2C 4 (for FF devices on the KU15P)
5. I2C 6 (for the two FPGAs)

```
help:
 Lists all the registered commands

task-stats
 Displays a table showing the state of each FreeRTOS task
i2cr <address> <number of bytes>
 Read I2C controller. Addr in hex.
i2c_base <device>
 Set I2C controller number. Value between 0-9.
i2crr <address> <reg> <number of bytes>
 Read I2C controller. Addr in hex
i2cw <address> <number of bytes> <value>
 Write I2C controller.
i2cwr <address> <reg> <number of bytes>
 Write I2C controller.
i2c_scan
 Scan current I2C bus.
pwr (on|off|status)
 Turn on or off all power.
led (0-4)
 Manipulate red LED.
mon <#>
 Displays a table showing the state of power supplies.
adc
 Displays a table showing the state of ADC inputs.
task <name> <command>
 Manipulate task <name>. Options are suspend and restart.
```