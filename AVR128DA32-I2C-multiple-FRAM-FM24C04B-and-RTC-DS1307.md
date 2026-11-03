Acorn Mega micro kernel firmware running on **AVR128DA32**. Four tasks running together: an LED heartbeat, a USART consumer, DS1307 time measurement connected to I2C channel 0 and multiple FRAMs FM24C04B connected to I2C channel 1. Access to USART shared resource is synchronized with lock.

![Multiple I2C buses and sensors](https://github.com/sergei-iliev/acorn-kernel-samples/blob/master/screenshots/avr128da32_i2c_multichannel.png) 

[Link to firmware](https://github.com/sergei-iliev/acorn-kernel-samples/tree/master/avr128da32_i2c_multi_channel) 
 