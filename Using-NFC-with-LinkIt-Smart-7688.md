There are several existed hardware and software components to use NFC with LinkIt 7688 easily.

### Hardware
+ [LinkIt Smart 7688](http://www.seeedstudio.com/depot/LinkIt-Smart-7688-p-2573.html)
+ [Breakout for LinkIt Smart 7688](http://www.seeedstudio.com/depot/Breakout-for-LinkIt-Smart-7688-p-2590.html)
+ [Grove - NFC](http://www.seeedstudio.com/depot/Grove-NFC-p-1804.html)- PN532 NFC module

### Software
+ libnfc


### Get Started
1. The libnfc is pre-packaged for LinkIt 7688, we can install the software using opkg.

  ```
  opkg update
  opkg install libnfc nfc-utils
  ```

2. create a config file `/etc/nfc/libnfc.conf` with the following content:

  ```
  allow_autoscan = true
  allow_intrusive_scan = false
  log_level = 1
  device.name = "PN532 Module"
  device.connstring = "pn532_uart:/dev/ttyS1"
  ```

3. test

  ```
  nfc-list
  ```


![](https://github.com/xiongyihui/LinkIt_Smart_7688/raw/master/linkit7688_nfc.jpg)
