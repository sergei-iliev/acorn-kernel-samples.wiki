RFID Card Reader powered by Acorn kernel RTOS and ATMega168PA used as CPU. WiFi over ESP8266 is used to transfer card data. The kernel reads data from the card and construct a REST service request to a remote web based server. REST service response is parsed to inspect validity of the code. Android program is used to set proper TCP configuration values(IP,port,url root,device id) into CPU eerpom. 
###
[WiFi Card Reader ATMega168PA](https://github.com/sergei-iliev/acorn-kernel-samples/tree/master/WiFIWebCardReader_Mega168)
###
![WiFi Web Card Reader](https://github.com/sergei-iliev/acorn-kernel-samples/blob/master/screenshots/card_reader_mega168_cir.jpg)
###
![WiFi Web Card Reader](https://github.com/sergei-iliev/acorn-kernel-samples/blob/master/screenshots/card_reader_mega168_brd.jpg)

