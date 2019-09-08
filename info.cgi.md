# Actions overview

Specified as `/dev/info.cgi?action=<name>`.

Action       | Brief
-------------|-------
network      | 
macaddr      | 
logout       | 
reboot       | 
resetsdevice | 
videoinfo    | 
streaminfo   | 
uartinfo     | 
changepwd    | 
userlogin    | 

# Requests
### Change MAC address
```?action=macaddr&macaddr0=00&macaddr1=11&macaddr2=22&macaddr3=33&macaddr4=44&macaddr5=55```

Changes MAC address to 00:11:22:33:44:55

### DHCP stuff
```?action=network&ipaddr0=&ipaddr1=&ipaddr2=&ipaddr3=&netmask0=&netmask1=&netmask2=&netmask3=&gw0=&gw1=&gw2=&gw3=&t=```

### Video settings

```?action=videoinfo&videoin_res=1920x1080_60P&videoin_frate=60&videoout_fhd=0&videoout_hd=1&videoout_brate_fhd=15000&videoout_brate_hd=12000&videoout_brate_sd=4000```

### SoftAP
```?action=softap&ssid=&password=&security=&t=```

Most likely unavailable

### WiFi
```?action=wifi&ssid=&password=&security=&t=```

Most likely unavailable

### Reboot device
```?action=reboot&reboot=Reboot```

### Reset to factory defaults
```?action=Reset&Reset=Reset```

### Upgrade
```?action=upgrade&t=```