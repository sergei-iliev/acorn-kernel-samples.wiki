Simple chat messaging between 2 PC's using OLIMEX PX128A1 board running XMEGA acorn micro kernel. Two UART chennels are used to connect 2 PCs that run [Chrome browser  Chat UI](https://sergei-iliev.github.io/serial-chat/) as clients written in vuejs. In contrast to [RS232Chat](https://github.com/sergei-iliev/acorn-kernel-samples/wiki/Simple-Chat-Between-2-PCs-Over-RS232-Serial-Port) that is using Windows exe  as UI client, here the client is rendered in Chrome Browser and Serial API is used to set up RS232 channel in both directions.  


###  OLIMEX PX128A1 board
![Web Browser Serial API Chat](https://github.com/sergei-iliev/acorn-kernel-samples/blob/master/screenshots/serial_ui.jpg) 


OLIMEX PX128A1 board runs 4 tasks concurrently within Acorn micro kernel, observing the Producer - Consumer design pattern to facilitate asynchronous communication within the 2 UART channels and LCD control screen. 

### Chrome web page client
![Web Browser Serial API Chat](https://github.com/sergei-iliev/acorn-kernel-samples/blob/master/screenshots/serial_ui_1.png) 
![Web Browser Serial API Chat](https://github.com/sergei-iliev/acorn-kernel-samples/blob/master/screenshots/serial_ui_2.png) 