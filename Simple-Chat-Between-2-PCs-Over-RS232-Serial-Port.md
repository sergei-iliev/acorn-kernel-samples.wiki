Simple chat messaging between 2 PC's using Arduino Mega 2560 Pro . The board has 4 UART channels so we are going to utilize 2 of them to connect 2 PCs that run a simple Chat program with basic input/output interface. Firmware is build around Acorn micro-kernel.

RFID Card Reader powered by Acorn kernel RTOS. WiFi over ESP8266 is used to transfer card data. The kernel reads data from the card and construct a REST service request to a remote web based server. REST service response is parsed to inspect validity of the code. Android program is used to set proper TCP configuration values(IP,port,url root,device id) into CPU eerpom.
###
[WiFiWebCardReader](https://github.com/sergei-iliev/acorn-kernel-samples/tree/master/WiFiWebCardReader)
![WiFi Web Card Reader](https://github.com/sergei-iliev/acorn-kernel-samples/blob/master/screenshots/wifiwebcardreader.jpg)