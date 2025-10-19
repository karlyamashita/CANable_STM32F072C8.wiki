The FW uses queue buffers for CAN messages and for USB CDC messages. The queues are user adjustable in size. 
* All the processing is done outside of the interrupts. 
    * When the FW is processing data from either queue, more data coming in curing interrupt is saved into the next queue to avoid overwriting the data that is currently being processed. 

### USB interrupt
When you receive USB data, the function in 

### Commands
| Command | Reserved | Size | Data |
| --- | --- | --- | --- |
| uint8_t | uint16_t | uint8_t | uint8_t data[252] |

| Command value | Name | Description |
| --- | --- | --- |
| 0x80 | CAN message | Send/Receive CAN message
| 0x30 | CAN mode | Sets the CAN mode |
| 0x91 | CAN BTR | Get the CAN bit rate as register value |
| 0x92 | Version | Get the FW version |
| 0x93 | Hardware | Get the Hardware version |
| 0x94 | Frequency | Get the APB1 or PCLK1 frequency | 