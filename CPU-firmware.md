Firmware file is easily identifiable by magic string at its beginning - `ITEPKG`. Therefore, firmware as a whole will be called [ITEPKG](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/ITEPKG) throughout this Wiki.

# Structure
```
ITEPKG
|- SMEDIA02
  |- SMAZ
    |- chunk
|- SMEDIA02
  |- SMAZ
    |- chunk
    |- chunk
    |- (...)
|- file
|- dir
|- (...)
|- file
|- checksum
```

# Contents
- bootloader in [SMEDIA](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMEDIA)/[SMAZ](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMAZ) container
- ?OS? in [SMEDIA](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMEDIA)/[SMAZ](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMAZ) container
- filesystem for configuration/web page