Preemptive Acorn Mega Kernel firmware for the **AVR128DB48**. Four tasks start together: an LED heartbeat, a USART consumer, a DS1302 producer, and a DS1307 + TC74A1 producer.

![I2C sensor bus](https://github.com/sergei-iliev/acorn-kernel-samples/blob/master/screenshots/avr128db48_i2c_sensors.png) 

Each sensor task is the only producer of its own queue. **`usart0_task`** is the only consumer of both queues and writes the bytes to the serial port.

## Requirements

| Item | Value |
|------|--------|
| MCU | AVR128DB48 |
| CPU clock | 24 MHz |
| Kernel | Acorn Mega Kernel 3.0 |
| Task count | 4 (`TASKS_NUMBER`) |

All registered tasks wait on `InitTasksBarrier` before their main loops.

## Hardware

| Function | Pins |
|----------|------|
| LED | PB4 |
| USART0 (ALT1, 57600 8N1) | PA4 Tx, PA5 Rx |
| TWI0 (I2C 100 kHz) | PA2 SDA, PA3 SCL |
| DS1307 | I2C address `0x68` on TWI0 |
| TC74A1 | I2C address `0x49` on TWI0 |
| DS1302 | PC0 CE, PC1 I/O, PC2 SCLK |

## Active tasks

Registered in **`main.asm`**.

### `blink_led_task`

- **Stack:** 60
- **Source:** **`tasks/blink_led_task.asm`**

Toggles the LED on PB4, then sleeps. Shows that the scheduler is running.

### `usart0_task`

- **Stack:** 60
- **Source:** **`tasks/usart0_task.asm`**

Single consumer of `i2c_queue` and `aux_queue`. Initializes USART0 and both queues. Each pass pops 8 bytes from `i2c_queue`, then 8 bytes from `aux_queue`, and transmits each byte with `usart0_send`. An empty pop waits on that queue until its producer pushes a byte. After both frames are sent, the task sleeps 2000 ticks.

| Call | Role |
|------|------|
| `usart0_i2c_queue` | Push `argument` onto `i2c_queue` |
| `usart0_aux_queue` | Push `argument` onto `aux_queue` |
| `usart0_send` | Write `argument` to `USART0_TXDATAL` |

### `ds1302_task`

- **Stack:** 100
- **Source:** **`tasks/ds1302_task.asm`**

3-wire RTC producer for `aux_queue`. Initializes the DS1302, writes `18:30:00` and `5 Oct 2026`, then periodically reads time and calendar and pushes an 8-byte packet marked `0xFF` with `usart0_aux_queue`. Sleeps about 20000 ticks between samples.

### `ds1307_tc74a1_task`

- **Stack:** 100
- **Source:** **`tasks/ds1307_tc74a1_task.asm`**

I2C producer for `i2c_queue`. Initializes TWI0, starts the DS1307 oscillator, writes an initial time and date, then periodically reads DS1307 time/date and TC74A1 temperature and pushes an 8-byte packet marked `0x00` with `usart0_i2c_queue`. Sleeps about 20000 ticks between samples.

## Queues

`usart0_task` owns two 8-bit single-producer / single-consumer queues from **`kernel/single-producer-consumer.asm`**. Each queue is a circular buffer: the head index is the next byte to read, and the tail index is the next free slot to write. One slot stays empty so a full queue is distinct from an empty one. The 8-bit push and pop do not mask interrupts. That contract holds only while one task pushes and one task pops.

| Queue | Buffer | Producer | Push | Consumer | Pop |
|-------|--------|----------|------|----------|-----|
| `i2c_queue` | 50 bytes (49 usable) | `ds1307_tc74a1_task` | `usart0_i2c_queue` | `usart0_task` | `spc_queue8_pop` |
| `aux_queue` | 50 bytes (49 usable) | `ds1302_task` | `usart0_aux_queue` | `usart0_task` | `spc_queue8_pop` |

A push stores the byte in `argument`. `T` is set when the byte is queued and clear when the queue is full. A pop returns the byte in `return`. `T` is set when a byte was taken and clear when the queue is empty.

The consumer finishes one 8-byte frame from `i2c_queue` before it reads `aux_queue`. That matches the packet each producer pushes on a sample.

## UART protocol

Raw binary bytes, not ASCII. Time and date are BCD. Temperature is a signed Celsius byte.

| Source | Packet |
|--------|--------|
| DS1307 + TC74A1 | `00 HH MM SS YY MO DD TEMP` |
| DS1302 | `FF HH MM SS YY MO DD DOW` |

Markers `0x00` and `0xFF` identify which chip sent the packet. `0x00` travels on `i2c_queue`. `0xFF` travels on `aux_queue`.

[Link to firmware](https://github.com/sergei-iliev/acorn-kernel-samples/tree/master/avr128db48_i2c_sensors) 

