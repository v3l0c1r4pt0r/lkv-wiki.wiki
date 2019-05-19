# DPU (0xD0900000)
## SMAZ Decoder (+0x300)
| Address   | Name        | Description                                            |
|-----------|-------------|--------------------------------------------------------|
| `+0x00`   | `CTRL`      | Control Register - write `0x22` to begin SMAZ decode.  |
| `+0x08`   | `SRC_ADDR`  | Source Address of SMAZ compressed data.                |
| `+0x0C`   | `DST_ADDR`  | Destination Address for decompressed data.             |
| `+0x10`   | `SRC_LEN`   | Length of source data in bytes.                        |
| `+0x14`   | `DST_LEN`   | Length of decompressed data in bytes.                  |
| `+0x1C`   | `STAT`      | Bit 0: 1 when decompression completes.                 |
