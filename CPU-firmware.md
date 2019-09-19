Firmware file is easily identifiable by magic string at its beginning - `ITEPKG`. Therefore, firmware as a whole will be called [ITEPKG](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/ITEPKG) throughout this Wiki.

# Structure
```
 ITEPKG
 |- SMEDIA(0x0)
 |- SMEDIA(0x80000)
 |- Unknown(0x110000, 0x0)
 |- File('/backdoor.html')
 |- Dir('/backup')
 |- Dir('/backup/B')
 |- File('/backup/B/iptv.ini')
 |- File('/devmode.html')
 |- File('/info.js')
 |- File('/iptv_info.html')
 |- File('/jedi.rom')
 |- File('/jquery.min.js')
 |- File('/snapshot.jpg')
 |- File('/user_login.html')
 |- Unknown(0x40000, 0x0)
 `- End
```

# Contents
- bootloader in [SMEDIA](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMEDIA)/[SMAZ](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMAZ) container. Contains program for ARM9 core
- OS in [SMEDIA](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMEDIA)/[SMAZ](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMAZ) container. Contains program for ARM9 core
- filesystem:
  - webpages for embedded webserver
  - Jedi ROM in [SMEDIA](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMEDIA)/[SMAZ](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMAZ) container. Contains code for some or1k core

# Similar Firmware
## EZCap
Many stand-alone HDMI encoders produced by EZCAP use the IT9919 chip stand-alone, without an application processor. These firmware files closely match the Lenkeng firmware, including the presence of the `SMEDIA02` and `SMAZ` chunks:

* http://www.ezcap.com/cn/download/jedi.rar
* http://www.ezcap.com/en/download/286_i30_no_splite_20171030.rar
* http://www.ezcap.com/en/download/286_i30_splitte_20171030.rar
* http://www.ezcap.com/en/download/ezcap293firmware.rar
* http://www.ezcap.com/en/download/jedi_280%20NTFS%20no%20cut.rar
* http://www.ezcap.com/en/download/jedi_280%20red%20board.rar
* http://www.ezcap.com/en/download/jedi_284.rar
* http://www.ezcap.com/en/download/jedi_2842.rar
* http://www.ezcap.com/en/download/jedi_2842_20180327.rar
* http://www.ezcap.com/en/download/jedi_2842_20180523.rar
* http://www.ezcap.com/en/download/jedi_284_20171019.rar
* http://www.ezcap.com/en/download/jedi_286.rar
* http://www.ezcap.com/upfile/support/jedi_280P%20blue%20board.rar
