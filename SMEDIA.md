![SMEDIA](https://github.com/v3l0c1r4pt0r/lkv-wiki/blob/master/media/smedia.png)

SMEDIA is easily identifiable by magic string `SMEDIA02` at its beginning. After header of unknown format, it contains another blob of data ([SMAZ](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMAZ)), storing compressed machine code.

Data stored in this container are all big-endian. It is different than in ITEPKG container.