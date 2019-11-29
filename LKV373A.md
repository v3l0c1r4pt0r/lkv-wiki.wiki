![PCB by danman](https://raw.githubusercontent.com/v3l0c1r4pt0r/lkv-wiki/master/media/PHOTO_20160611_095005.jpg?token=AFOV4LITeWncuR0D34DOx45XuNdLi5A3ks5ZoGEPwA%3D%3D)

LKV373A contains two main chipsets. They do not have any markings on top, so nobody knows for sure what are their names. Both of them were probably manufactured by ITE Corp. Responsibility of the first chip of TX device is likely sending UDP data to RX device, providing HTTP server and other mysterious services. The other chip is described as decoder, so almost certainly it decodes HDMI traffic, and perhaps unpacks HDCP encryption.

# Chipsets

![PCB schema](https://raw.githubusercontent.com/v3l0c1r4pt0r/lkv-wiki/master/media/schema.png?token=AFOV4LITeWncuR0D34DOx45XuNdLi5A3ks5ZoGEPwA%3D%3D)

Most important parts of the board are:
* **MU1** - SoC (most likely IT9079-H chip, or IT985x)
* **U2** - encoder - [`ITE IT9919-H`](https://github.com/gyrex/CrystalVideo/tree/master/Docs/Parts/ITE%20IT9910%20(H.264%20Encoder))
* **U9** - Ethernet chip - [`Realtek RTL8201F`](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/Realtek-RTL8201F)
* **U3** - SPI flash - [`Winbond 25Q32FVSIG`](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/Winbond-25Q32FVSIG)
* **U4** - SPI flash - [`Winbond 25Q32FVSIG`](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/Winbond-25Q32FVSIG)
* **J4** - [Debug port](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/Header-Pinouts)

# High resolution images

* [Top](https://github.com/v3l0c1r4pt0r/lkv-wiki/blob/master/media/LKV373A_top.jpg?raw=true)
* [Bottom](https://github.com/v3l0c1r4pt0r/lkv-wiki/blob/master/media/LKV373A_bot.jpg?raw=true)