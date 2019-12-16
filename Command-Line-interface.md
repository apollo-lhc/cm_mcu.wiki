# Command line interface
The CL is available via the UART (front panel or eventually Zynq). As of 7/11 the available commands are listed below. 

The I2C controllers that can be currently addressed are 
1. I2C 1 (for power supplies)
2. I2C 2 (for clock synthesizer)
3. I2C 3 (for FF devices on the VU7P)
4. I2C 4 (for FF devices on the KU15P)
5. I2C 6 (for the two FPGAs)

## Nota Bene
* the ADC command output for the last four outputs (ADCIN 16-19) are weird. This affects the 3.3V, the V_MGTY2_VCCAUX, V_MGTY2_AVCC and V_MGTY2_AVTT voltages. Please ignore these values.
* to use the command line interface to manipulate the I2C 1 device you must first stop the monitoring task which reads the PMBUS status registers. This can be done via `task MON suspend` and restarted via `task MON resume`. The way this is implemented it just freezes the FreeRTOS task, so there might be some residual errors when you restart the task.



The output of the help command is listed below.
```
adc
 Displays a table showing the state of ADC inputs.
alm (clear|status|settemp #)
 Get or clear status of alarm task.
ff
 Displays a table showing the state of FF modules.
bootloader
 Call the boot loader
eeprom_read <address> 
 Reads 4 bytes from EEPROM. Address should be a multiple of 4.
eeprom_write <address> <data>
 Writes <data> to <address> in EEPROM. <address> should be a multiple of 4.
eeprom_info
 Prints information about the EEPROM.
fpga
 Displays a table showing the state of FPGAs.
fpga_reset (k|v)
 Resets either the KU15P or VU7P FPGA according to argument
i2cr <address> <number of bytes>
 Read I2C controller. Addr in hex.
i2crr <address> <reg> <number of bytes>
 Read I2C controller. Addr in hex
i2c_base <device>
 Set I2C controller number. Value between 0-9.
i2cw <address> <number of bytes> <value>
 Write I2C controller.
i2cwr <address> <reg> <number of bytes>
 Write I2C controller.
i2c_scan
 Scan current I2C bus.
led (0-4)
 Manipulate red LED.
mon <#>
 Displays a table showing the state of power supplies.
pwr (on|off|status)
 Turn on or off all power.
restart_mcu
 Restart mcu
simple_sensor
 Displays a table showing the state of temps.
task-stats
 Displays a table showing the state of each FreeRTOS task
task <name> <command>
 Manipulate task <name>. Options are suspend and restart.
uptime 
 uptime in minutes
version
 Displays information about MCU firmware
```