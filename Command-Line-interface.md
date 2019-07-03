# Command line interface
The CL is available via the UART (front panel or eventually Zynq). As of 7/3 the available commands are listed below. 

The I2C controllers that can be currently addressed are I2C 1 (for power supplies) and 4 (for FF devices).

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