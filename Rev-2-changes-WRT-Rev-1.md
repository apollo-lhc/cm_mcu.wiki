# Changes to the MCU code in moving from Rev 1 to Rev 2 (and supporting both)

1. Replace K_, V_ -> F1_, F2_ universally. All instances of KU -> F1, VU -> F2. 
1. add new #ifdef that must be defined as either REV1 or REV2 (and not both)