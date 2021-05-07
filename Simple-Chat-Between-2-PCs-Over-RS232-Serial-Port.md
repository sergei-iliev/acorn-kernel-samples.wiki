Simple chat messaging between 2 PC's using Arduino Mega 2560 Pro . The board has 4 UART channels so we are going to utilize 2 of them to connect 2 PCs that run a simple Chat program with basic input/output interface. Firmware is build around Acorn micro-kernel.


###
[RS232Chat](https://github.com/sergei-iliev/acorn-kernel-samples/tree/master/RS232Chat)
![RS232Chat](https://github.com/sergei-iliev/acorn-kernel-samples/blob/master/screenshots/rs232chat.png)

Arduino Mega 2560 runs 4 tasks concurrently within Acorn micro kernel observing the Producer - Consumer design pattern to facilitate asynchronous communication with the 2 UART channels 

### Task #1 character producer for channel 1
```assembler
rs232_ch1_task_producer:		 
  rcall rs232_ch1_init
  _THRESHOLD_BARRIER_WAIT InitTasksBarrier,TASKS_NUMBER 

  _INTERRUPT_DISPATCHER_INIT temp,RX1_INT_ID
  ;input
  	ldi ZL,low(buffer_input_one)
	ldi ZH,high(buffer_input_one)
	
	rcall queue8_init

rs232mainInt:
	ldi ZL,low(buffer_input_one)
        ldi ZH,high(buffer_input_one)
	
        ldi axl,QUEUE_CLIENT_ONE_MAX_SIZE    
	
	_INTERRUPT_WAIT RX1_INT_ID
		lds argument,rxByte1
		rcall queue8_enqueue
	_INTERRUPT_END RX1_INT_ID
	
	;sbi PORTF,PF1    
	cpi argument,10
	brne rs232mainInt
    _EVENT_SET   RX1_EVENT_ID, TASK_CONTEXT

rjmp rs232mainInt
```