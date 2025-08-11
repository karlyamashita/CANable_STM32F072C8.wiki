Welcome to the CANable__STM32F072C8 wiki!

### What's new
* This project now has all the drivers in the project instead of linking to certain drivers located outside of the project and in my `common_libraries` folder. Over the months/years I would make some updates to the drivers but then it would break the original projects because they were linked and were not compatible anymore.
* I am using the USB CDC driver instead of the Custom HID driver. So now the device connects as a COM port device. This makes it easier to work with and to avoid having to add data arguments to the `CUSTOM_HID_ReportDesc_FS` function in `usbd_custom_hid_if.c` file in the Custom HID version. 
* The USB driver I used for the PC was very limiting. After a handful of disconneting/connecting the CAN device to the computer, the software would eventually stop auto connecting to the device. So that is why I have moved away from Custom HID and now using CDC.



### CAN bus anaylyzer software
[CAN-X CDC](https://github.com/karlyamashita/CAN-X) has been updated to work with these devices. There are some pending issues but so far sending and receiving CAN messages works.



### Hardware
Here is some info on the hardware I'm using
* FYSETC UCAN
  * STM32F072CB - 128 Kbytes of Flash memory
  * LED's
    * TX (Red) = PA0
    * RX (Red) = PA1
  * Get [FYSETC UCAN](https://amzn.to/3HpTOA6) on Amazon. Currently $16.99

![alt](https://m.media-amazon.com/images/I/61+qriSkn9L._AC_SX679_.jpg)

* Jhoinrch
  * STM32F072CB - 128 Kbytes of flash memory
  * LED's
    * Tx (Yellow) = PB0
    * Rx (Yellow) = PB1
  * Get [USB to CAN Bus Converter](https://amzn.to/45cS3PZ) on Amazon. Currently $18.99

![alt](https://m.media-amazon.com/images/I/61HXb2xW04L._AC_SX679_.jpg)


* P_CAN 0.7e
  * STM32F072C8 - 64 Kbytes of Flash memory
  * LED's
    * TX (Green) = PA0
    * RX (Blue) = PA1
    * Uses inverse logic for LED control.
  * https://www.aliexpress.us/item/3256806155538036.html?spm=a2g0o.order_list.order_list_main.232.2308180259DakN&gatewayAdapt=glo2usa
![Image](https://github.com/user-attachments/assets/e3d27cf0-35b3-4221-a780-e724107bc9ce)

* CANable V1 Pro Isolated
  * STM32F072C8 - 64 Kbytes of Flash memory
  * https://www.aliexpress.us/item/3256808639155688.html
  * LED's
    * TX (Red) = PA0
    * RX (Blue) = PA1


### Firmware
The FW uses queue buffers for CAN messages and for USB CDC messages. The queues are user adjustable in size. 
* All the processing is done outside of the interrupts. 
    * When the FW is processing data from either queue, more data coming in curing interrupt is saved into the next queue to avoid overwriting the data that is currently being processed. 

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

--- 

### FW Validation
I'm am using Cangaroo and Docklight to verify that the FW works.

#### Cangaroo
I'm using Cangaroo and an original CANable to send/receive CAN messages to the CANable_STM32G431C8. I have 2 Cangaroo transmit messages that you can see that Docklight has received.

<img width="1259" height="649" alt="Image" src="https://github.com/user-attachments/assets/fb604948-fc9f-4670-b9bc-20ee216bfd6b" />

#### Docklight 
I'm temporarily using Docklight until I update CAN-X to work with COM port instead of Custom HID. Here you can see I send 3 STD CAN messages and 1 EXT CAN message. In the Cangaroo software you can see it received the messages.

<img width="1334" height="413" alt="Image" src="https://github.com/user-attachments/assets/2139a17b-9c18-45df-a027-792e565ef52a" />