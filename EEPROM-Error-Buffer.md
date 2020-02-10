The TM4C EEPROM is being used to implement a ring buffer to store error messages. The EEPROM has 96 blocks of 16 words each, and as of now (Jan 29, 2020), only block 1 is being used for other purposes. To set the block range used by the buffer, set macros EBUF_MINBLK and EBUF_MAXBLK in `utils.h`. The buffer will use every block in the range [EBUF_MINBLK, EBUF_MAXBLK], inclusive. After changing buffer size, use the CLI command `buffer_reset`.

Each buffer entry is one 4-byte word, currently configured as such

| 2 bytes | 1 byte| 1 byte|  
| --------------| -------| ----    |
| timestamp  | error code | error data | 

The sizes of the error code and error data can be set by ERRCODE_OFFSET, in case more error codes (or bits of data) are required.

`errbuffer_entry(errcode, errdata)` can be used to create a buffer entry.

`errbuffer_put(ebuf, entry)` is used to put the entry in the buffer.

From the CLI, `buffer_in <entry>` can be used to manually add an entry, and `buffer_out` prints past entries, the number of which are defined by EBUF_NGET.

The error codes currently in use are listed below.

| error code | data |
| --------------| ----    |
| RESTART| N/A | 
| RESET_BUFFER| N/A | 
| TEMP_HIGH| Temperature (C) | 
| TEMP_NORMAL| N/A | 
