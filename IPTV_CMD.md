**IPTV_CMD** is a control service for IPTV Control Center. It uses two connections - one for each direction. Device listens for requests on TCP port 9001.

# Basic structure

![IPTV_CMD](https://raw.githubusercontent.com/v3l0c1r4pt0r/lkv-wiki/master/media/iptv_cmd.png)

IPTV_CMD packets consists of header and payload. Header has always same meaning regardless of function selected. Payload is dependent on the exact function.

General header consists of:
* **`cb_ipv4`** and **`cb_port`** - Callback IP and callback port - LKV373A will try to connect to this address to provide its response
* **`cmd`** - command identifier - number of function to call. Responses always have id incremented by one
* **`len`** - length of payload
* **`payload`** - function dependent
* **`checksum`** - least significant byte of sum of bytes - there are two checksums - first secures `cmd` and `len`, second the `payload`

# Command List

 Value | Purpose
-------|---------
   0x1 | 
   0x3 | 
   0x5 | 
   0x7 | 
   0x9 | 
   0xB | 
   0xD | 
   0xF | 
  0x11 | Get Video Lock
  0x13 | 
  0x15 | 
  0x17 | Get Baud Rate
  0x19 | Get IP Config
  0x1b | Get MAC Address
  0x1d | 
  0x1f | Get Name
  0x21 | 
  0x23 | 
  0x25 | 
  0x27 | 
  0xf0 | Reboot
  0xfe | Discovery
 0x101 | 
 0x105 | 
 0x107 | 
 0x109 | Get Bitrate
 0x10b | 
 0x10d | 
 0x10f | Get Version Information
0xffff | 

# Command description

## 0x11

# Further reading

* [lkctl README](https://github.com/John-K/lkctl/blob/master/Readme.md)