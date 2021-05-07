Simple chat messaging between 2 PC's using Arduino Mega 2560 Pro . The board has 4 UART channels so we are going to utilize 2 of them to connect 2 PCs that run a simple Chat program with basic input/output interface. Firmware is build around Acorn micro-kernel.


###
[RS232Chat](https://github.com/sergei-iliev/acorn-kernel-samples/tree/master/RS232Chat)
![RS232Chat](https://github.com/sergei-iliev/acorn-kernel-samples/blob/master/screenshots/rs232chat.png)

Arduino Mega 2560 runs 4 tasks concurrently within Acorn micro kernel observing the Producer - Consumer design pattern to facilitate asynchronous communication with the 2 UART channels 

### Task #1 character producer for channel 1
```javascript
if (isAwesome){
  return true
}
```