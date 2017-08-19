![SMAZ](https://raw.githubusercontent.com/v3l0c1r4pt0r/lkv-wiki/master/media/smaz.png?token=AFOV4A0VPurmdm2w1HsSXo8DFyYFKTrsks5ZoXVMwA%3D%3D)

Container for compressed machine code. Splits data into chunks. Every chunk is compressed separately. Supposed maximum length of such chunk is 0x40000 bytes of uncompressed data. More on compression can be found on [Compression](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/Compression) page.

Data stored in this container are big-endian, which opposed outer containers.

Few bytes at the end of this container are of unknown purpose and length. They seem to always contain zeros.