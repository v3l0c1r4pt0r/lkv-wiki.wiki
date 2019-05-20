# DPU (0xD0900000)
## SMAZ Decoder (+0x300)
| Address   | Name        | Description                                            |
|-----------|-------------|--------------------------------------------------------|
| `+0x00`   | `CTRL`      | Control Register - write `0x22` to begin SMAZ decode.  |
| `+0x08`   | `SRC_ADDR`  | Source Address of SMAZ compressed data.                |
| `+0x0C`   | `DST_ADDR`  | Destination Address for decompressed data.             |
| `+0x10`   | `SRC_LEN`   | Length of source data in bytes.                        |
| `+0x14`   | `DST_LEN`   | Length of decompressed data in bytes.                  |
| `+0x1C`   | `STAT`      | `0x20084000` before decoding, `0x2007400A` during decoding, `0x2078000A` after decoding  |

# SSP0/1
| SSP   | Base Address  |
|-------|---------------|
| SSP0  | `0xDE800000`  |
| SSP1  | `0xDE900000`  |

| Address   | Name        | Description                                            |
|-----------|-------------|--------------------------------------------------------|
| `+0x0C`   | `DATA`      | Write to begin SPI transfer.                           |
| `+0x18`   | `STAT`      | Status of SPI transfer.                                |