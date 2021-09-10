# Changes to the MCU code in moving from Rev 1 to Rev 2 (and supporting both)

1. Replace K_, V_ -> F1_, F2_ universally. All instances of KU -> F1, VU -> F2. 
1. add new #ifdef that must be defined as either REV1 or REV2 (and not both)


# building FW for Rev 1 vs Rev 2
The only change is that you need to define either REV1=1 or REV2=1 when invoking make at the top level
```
make REV1=1
```
The code will error without defining one or the other (currently no default) or if you define both. This is set at the top-level makefile. 
```
(base) ➜  apollo_cm_mcu git:(rev2_checkout) ✗ make       
Makefile:12: *** "Must define either REV1 or REV2".  Stop.
```