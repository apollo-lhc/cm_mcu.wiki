The TM4C microcontroller has a boot loader now installed. The boot loader is a mild customization of the boot loader included in the Tivaware package and can be found under `cm_mcu/boot_loader` in the repository.

The functioning of the boot loader is as follows.

### Memory layout in FLASH
Both the boot loader and the application are stored in flash.

| First Header  | Second Header | third | 
| ------------- | ------------- | -—-   |
| Content Cell  | Content Cell  | a     |
| Content Cell  | Content Cell  | b     |

| Address Start | Address End | Program |
| -—- | -—- |
| 0x0 | 0x3FFF | Boot loader | 
| 0x4000 | 0x00100000 | Application |