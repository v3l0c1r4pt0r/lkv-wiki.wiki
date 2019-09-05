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

# Commands

# Further reading

* [lkctl README](https://github.com/John-K/lkctl/blob/master/Readme.md)