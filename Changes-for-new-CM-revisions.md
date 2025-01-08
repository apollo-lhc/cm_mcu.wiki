# Changes for move from Rev2 to Rev3

1. New #ifdef for Rev3
1. All clock chips are now Si5395 (simplification)
1. Rework I/O expanders for optics/fireflies 
1. Update to new Firefly layout (merge 3 4-channel transceivers into one 12-channel transmit/receive pair).
1. Consider dropping support for Rev1?
1. new production test firmware.

## What hasn't changed
1. no changes to peripheral layout
1. no changes to clocking I/O expander, DC/DC converters


# Changes to the MCU code in moving from Rev 1 to Rev 2 (and supporting both)

1. Replace K_, V_ -> F1_, F2_ universally. All instances of KU -> F1, VU -> F2. 
1. add new #ifdef that must be defined as either REV1 or REV2 (and not both)

## Peripherals
|     |  Rev 1              | Rev 2     	       	   |
|-----|---------------------|------------------------------|
|UART0|  IPMC comm (unused) |    Zynq and FP coms	   |
|UART1|  Zynq comms         |				   |
|UART2|                     |				   |
|UART3|                     |    IPMC comm (unused)	   |
|UART4|  front panel UART   |    Zynq Tx-only mon data     |
|UART5|                     |				   |
|     |                     |				   |
|I2C0 |EEPROM and I2C slave from IPMC|   I2C slave from IPMC	   |
|I2C1 |  power supplies     |     power supplies           |
|I2C2 |  clocks             |     EEPROM and clocks 	   |
|I2C3 |  Fireflies, F2      |       Fireflies, F2	   |
|I2C4 |  Fireflies, F1      |       Fireflies, F1	   |
|I2C5 |                     |       FPGA readout           |
|I2C6 |  FPGA readout       |				   |

## JTAG

Rev1: jumpers to select JTAG, shared chain between FPGAs and MCU. Auto-switch between FP and Zynq

Rev2: MCU must set jumpers via GPIO pinouts and select Zynq/FP via GPIO

## Zynq monitoring path
The code 'just works' with the hard UART with the exception that we need to change the register setting for one value in the Zynq (sets the sampling rate of the UART): 
```
regwrite=CM.CM_1.MONITOR.COUNT_16X_BAUD 0x1a
```
this shows both the register setting that needs to be updated (is 0x1b for the soft UART in Rev1). This line should go in /etc/SMBOOT.


## building FW for Rev 1 vs Rev 2
The only change is that you can define either REV1=1 or REV2=1 when invoking make at the top level
```
make REV1=1
```
The code will default to Rev2 and will error if you define both. This is set at the top-level makefile. 
