(This is a new page, to be fleshed out.)

***

**Before powering on the CM.**

# Dip switch settings
1. Check that the dip switches are set appropriately to indicate which FPGAs are mounted 
1. Other dip switch settings? 

**Now the board can be powered on.**

# Checkout 
The following items should be checked
1. Check that the 12 V is in range and that the current draw is appropriate. Expected value: xx
1. Turn on the power `pwr on` and check the value of the current draw. Expected value: xx
1. Test with a DVM ever test point for the power supplies (INSERT LIST of SUPPLIES and image of silkscreen with the powers indicated.) Note that only power for the appropriate FPGA will be enabled. 
1. Check the output of the `adc` command against the DVM test. 
1. 

# EEPROM setup 
The checkout procedure should include programming the ID prom information. The information to be included is the following.
1. Enter the serial number. ADD COMMAND.
1. Enter the board revision. ADD COMMAND.
1. Enter the firefly configuration. ADD COMMAND. 
1. Reset the error buffer. ADD COMMAND.

# Mate with service module
All tests below should be done _after_ the CM and SM are mated, and in a shelf. 
# Link Testing
1. How to evaluate links/fireflies
