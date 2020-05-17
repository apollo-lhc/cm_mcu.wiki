# Command line interface
The command line interface has a read-line support based on [microrl](https://github.com/Helius/microrl) from helios. This CLI uses control characters for up-arrow etc support, so care must be taken when reading from the CLI. 

The CL is available via the UART (front panel or Zynq).  

## I2C controllers
There is a command line interface for raw reads and writes to the I2C devices. The I2C controllers that can be currently addressed are 
1. I2C 1 (for power supplies)
1. I2C 2 (for clock synthesizer)
1. I2C 3 (for FF devices on the VU7P)
1. I2C 4 (for FF devices on the KU15P)
1. I2C 6 (for the two FPGAs)
The commands will interfere with the FreeRTOS tasks that also talk to these buses. I got rid of the task suspend interface because it wasn't used a lot and hence it was not worth maintaining. The clock synthesizer bus (I2C 2) is the only one that is not regularly addressed by the MCU.
The output of the help command is listed below (v0.22).
```
adc
 Displays a table showing the state of ADC inputs.
alm (clear|status|settemp #)
 Get or clear status of alarm task.
bootloader
 Call the boot loader
eeprom_info
 Prints information about the EEPROM.
eeprom_read <address>
 Reads 4 bytes from EEPROM. Address should be a multiple of 4.
eeprom_write <address> <data>
 Writes <data> to <address> in EEPROM. <address> should be a multiple of 4.
errorlog_entry <data>
 Manual entry of 2-byte code into the eeprom error logger.
errorlog <n>
 Prints last n entries in the eeprom error logger.
errorlog_info
 Prints information about the eeprom error logger.
errorlog_reset <data>
 Resets the eeprom error logger.
fpga_reset (k|v)
 Reset Kintex (k) or Virtex (V) FPGA
ff
 firefly monitoring command
fpga
 Displays a table showing the state of FPGAs.
id
 Prints board ID information.
i2c_base <device>
 Set I2C controller number. Value between 0-9.
i2cr <address> <number of bytes>
 Read I2C controller. Addr in hex.
i2crr <address> <reg> <number of bytes>
 Read I2C controller. Addr in hex
i2cw <address> <number of bytes> <value>
 Write I2C controller.
i2cwr <address> <reg> <number of bytes>
 Write I2C controller.
i2c_scan
 Scan current I2C bus.
help
 This help command
pwr (on|off|status)
 Turn on or off all power.
led (0-4)
 Manipulate red LED.
psmon <#>
 Displays a table showing the state of power supplies.
restart_mcu
 Restart the microcontroller
set_id <password> <address> <data>
 Allows the user to set the board id information.
set_id_password
 One-time use: sets password for ID block.
simple_sensor
 Displays a table showing the state of temps.
suart (on|off)
 Turn soft uart on/off.
stack_usage 
 Print out system stack high water mark.
task-stats 
 Displays a table showing the state of each FreeRTOS task
uptime
 Display uptime in minutes
version
 Display information about MCU firmware version
```