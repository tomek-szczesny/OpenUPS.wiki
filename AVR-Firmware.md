# This document is a draft.

Everything is subject to changes. Thank you for your understanding.

Values explicitly marked as TBC (To be confirmed) are a product of exceptional guesswork.

# AVR Firmware

AVR microcontroller handles a number of functions within OpenUPS. Due to limited availability of microcontrollers, the choice has been narrowed down to AVR DB family in 28-pin packages. Any memory size will be adequate as the firmware is not expected to get large in size.

Some of the tasks handled by AVR chip include communication with internal I2C devices as well as external I2C communication with host SBC, battery charger logic and charge monitoring, fan driver and monitor, and miscellaneous functions such as driving status LEDs.

None of the functions handled by AVR is safety critical, and AVR RISC CPU is not expected to handle real-time tasks. 

## Functional Description

AVR MCU handles a few functions with varying degree of dependence across each other.

### External I2C Communication

OpenUPS provides Qwiik-compatible ports for communication with host SBC. As far as the end user is concerned, OpenUPS *is* a I2C slave device that accepts commands and queries from a host. The external I2C address is **0x66** (TBC) and clock speed is 400kHz.

A computer software daemon handles communication on the host side, and being a bus master, will always initiate communication.

External I2C communication protocol handles two distinct types of messages:

- Read requests, called **Queries**,

- Write requests, called **Commands**.

Queries are used for obtaining integer and boolean status data from the device. Similarly, commands may be used for manipulating certain device settings.

Following the industry standards, Query is executed by a host as a single byte write, followed by n-byte read in consecutive I2C connection. Should Host attempt to read more bytes than the response format specifies, the following bytes are unspecified.

Both Queries and Commands have short mnemonics assigned to them for easier human interaction. Some Commands may be **restricted** and require a special flag passed to the host software daemon, for protection against fatal mistakes. These functionalities are implemented in Host Software.

Unrecognized Queries and Commands are not acknowledged (NACK-ed) by the AVR Firmware. Invalid Commands (with arguments out of range) have unspecified effect, as those shall be filtered out by the host software. This behavior is intended for debugging or power users.

Multi-byte arguments and returns assume most significant bytes sent first.

Clock stretching is implemented and supported in order to give AVR required time to gather requested data.



| Command | Number | Argument format  | Reset Value | Description                                                                                                                                                                                               |
| ------- | ------ | ---------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FAN1    |        | One byte [0-255] | 255         | Sets Fan 1 PWM                                                                                                                                                                                            |
| FAN2    |        | One byte [0-255] | 255         | Sets Fan 2 PWM                                                                                                                                                                                            |
| VADJ    |        | One byte [0-255] | 255         | Sets Vadj output voltage, in 100mV steps. <br/>Values below 1V (10) disable the output. <br/>Value of 255 enables Voltage Mirror mode. <br/>Values above input voltage + 1V (except 255)  are restricted. |
| ICHG    |        | One byte [0-255] | 100         | Battery charger current, in 10mA steps.<br/>Values below 250mA (25) disable the charger.                                                                                                                  |
|         |        |                  |             |                                                                                                                                                                                                           |
|         |        |                  |             |                                                                                                                                                                                                           |
|         |        |                  |             |                                                                                                                                                                                                           |

| Query | Number | Response format  | Description                                         |
| ----- | ------ | ---------------- | --------------------------------------------------- |
| FAN1  |        | One byte [0-255] | Number of Fan 1 revolutions per 1s (TBC).           |
| FAN2  |        | One byte [0-255] | Number of Fan 2 revolutions per 1s (TBC).           |
| V5    |        | One byte [0-255] | Output voltage of 5V output, in 25mV steps (TBC)    |
| V12   |        | One Byte [0-255] | Output voltage of 12V output, in 100mV steps (TBC)  |
| VAdj  |        | One Byte [0-255] | Output voltage of Vadj output, in 100mV steps (TBC) |
|       |        |                  |                                                     |
|       |        |                  |                                                     |

### Internal I2C Communication

In this communication channel, AVR assumes a role of a sole Bus Master, maintaining control over internal I2C-enabled devices througout the OpenUPS PCB. Those include Vadj and 12V voltage converters, driven by NCP81599. The Internal I2C clock speed is 1MHz.

Communication is initiated mostly on demand, through Commands and Queries received from external I2C interface.



## Implementation

### General assumptions

AVR Dx families offer many improvements over previous generations of AVR MCUs. Those include mechanisms for direct communication between peripherals ("Events"), as well as simple programmable logic cells resembling FPGA LUTs. The baseline firmware and hardware design assumption is to delegate all the work to peripherals, and use AVR core only for glueing everything together. This ensures low reaction time for external and internal requests.

The firmware architecture is interrupt based where applicable, with only a few low priority functionalities working in main program loop.

Firmware is by default compiled with no optimizations for the most predictable outcome in hardware, especially in terms of execution time.



### I2C Communication

AVR Dx families split I2C Master and Slave engines into separate entities, with independent physical pin pairs for each. This feature is used in OpenUPS for separating internal and external I2C communication. The reason for keeping them searated is maximum SBC compability, some of which may not support multi-master I2C busses.

I2C Communication in both modes is handled by TWI0 peripheral. 



#### External I2C Communication

TWI0 peripheral's Slave part supports independent address match detection. This peripheral generates interrupts on address match and data byte received. Both interrupts are in use. 

This interrupt occurs when Slave interface receives matching address and receives data byte. Internal state machine decides what to do on each interrupt. All this behavior is encapsulated in an interrupt handler, `ISR (TWI0_TWIS_vect)`.

External I2C communication is enabled as the last step of the AVR initialization procedure.



#### Internal I2C Communication

In order to simplify achitecture of AVR Firmware, it is assumed that internal I2C communication may only be initialized either by:

- External I2C Query or Command,

- Initialization procedure. 

Since external I2C communication is disabled during AVR initialization, internal I2C communication code does not need to handle concurrent access to its resources.

Access to TWI0 Master interface is provided by the following set of functions:

| Syntax                                                                                        | Description                                                                                                                                         |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| void II2C_Write(byte addr, byte data)<br/>void II2C_Write2(byte addr, byte data1, byte data2) | Polls the TWI0 Master if busy. Once free, writes data to a specified slave. Returns after the last byte has been submitted to TWI peripheral. (TBC) |
| void II2C_Read(byte addr)                                                                     | Polls the TWI0 Master if busy. Once free, connects to I2C slave with intention of reading bytes from it. Exits immediately.                         |
| byte II2C_Fetch(bool ack)                                                                     | Polls for Slave data to arrive. Once it's there, sends ACK or NACK depending on whether more bytes are anticipated.                                 |






