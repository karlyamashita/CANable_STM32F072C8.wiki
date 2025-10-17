Welcome to the CANable__STM32F072C8 wiki!

### What's new
* This project now has all the drivers in the project instead of linking to certain drivers located outside of the project and in my `common_libraries` folder. Over the months/years I would make some updates to the drivers but then it would break the original projects because they were linked and were not compatible anymore.
* I am using the USB CDC driver instead of the Custom HID driver. So now the device connects as a COM port device. This makes it easier to work with and to avoid having to add data arguments to the `CUSTOM_HID_ReportDesc_FS` function in `usbd_custom_hid_if.c` file in the Custom HID version. 
* The USB driver I used for the PC was very limiting. After a handful of disconneting/connecting the CAN device to the computer, the software would eventually stop auto connecting to the device. You would have to restart the software to get it to recognize the device again. So that is why I have moved away from Custom HID and now using CDC.



### CAN-X CAN bus analyzer software
[CAN-X CDC](https://github.com/karlyamashita/CAN-X/wiki) has been updated to work with these devices. 

***

### Hardware
Here are some info on all the hardware I'm using
### FYSETC UCAN
  * Pros
    * Build quality is good. Nice and narrow
    * USB Type C connector
    * Removable screw terminal connector.
  * Cons
    * I wish the Tx/Rx LED's were different color like green and blue on the original CANable.
    * I wish the SWD pins 3.3V, GND, SWCLK, SWDIO were grouped as 4 pin header. This requires a custom programming harness if you want to debug. 
    * Need to solder at least 2 pin header for the boot pin.
    * No case, but I already knew that prior to purchasing. 
  * STM32F072CB - 128 Kbytes of Flash memory
  * LED's
    * TX (Red) = PA0
    * RX (Red) = PA1
  * Get [FYSETC UCAN](https://amzn.to/3HpTOA6) on Amazon. Currently $16.99

![alt](https://m.media-amazon.com/images/I/61+qriSkn9L._AC_SX679_.jpg)

***

### Jhoinrch
  * Pros
    * Has nice PCB top and bottom covers sandwiching the main PCB board. 
    * The Boot pin and 120 Ohm terminating resistor are selectable by switches.
    * Company provided schematic upon request.
  * Cons
    * LED's are not using the default PA0/PA1 pins.
    * I wish the LED's were different colors like the original CANable.
    * Uses USB Type A connector. 
    * The device no longer goes into boot mode so isn't recognized. However, it still can be programmed by SWD pins using ST-LinkV2. Will need to replace since it's from Amazon and under 30 days.
  * STM32F072CB - 128 Kbytes of flash memory
  * LED's
    * Tx (Yellow) = PB0
    * Rx (Yellow) = PB1
  * Get [USB to CAN Bus Converter](https://amzn.to/45cS3PZ) on Amazon. Currently $18.99

![alt](https://m.media-amazon.com/images/I/61HXb2xW04L._AC_SX679_.jpg)


***

### P_CAN 0.7e
(The only distinguishable name on the PCB)
  * Pros
    * Build quality is good.
    * Has spring type connector for CANH/CANL.
    * 120 Ohm terminating resistor switch.
    * USB Type C connector
  * Cons
    * No case
    * Needs GND terminal in spring connector.
  * STM32F072C8 - 64 Kbytes of Flash memory
  * LED's
    * TX (Green) = PA0
    * RX (Blue) = PA1
    * Uses inverse logic for LED control.
  * Get it on [Amazon](https://amzn.to/4mWfjaP)
![Image](https://m.media-amazon.com/images/I/61hjrz11lmL._AC_SL1500_.jpg)


***

### CANable V1 Pro Isolated
  * Pros
    * Build quality is good.
    * Uses ADM3053 Isolation IC.
    * Has push button for Boot pin. 
    * USB Type C connector
  * Cons
    * LED's are different colors but not following CANable defaults. Green is uses as power indicator while red is used for CAN Rx. They should be swapped.
  * STM32F072C8 - 64 Kbytes of Flash memory
  * https://www.aliexpress.us/item/3256808639155688.html
  * LED's
    * TX (Red) = PA0
    * RX (Blue) = PA1

![alt](https://github.com/user-attachments/assets/f8872b67-39c0-4ea1-8e25-0339760766f3)
>Note: Doesn't come with the 4-pin header as seen in picture. I soldered some pins in for SWD debugging.

***

### Innomaker USB2CAN-X2
* Pros
    * Has 2 CAN channels with their own STM32F072C8
    * USB Hub controller built-in. So only need one USB A to B cable.
    * Build quality is good.
    * Uses CAN Isolation IC. 
    * Has CAN Tx and Rx LED's for both CAN nodes
* Cons
    * The STM32 is code protected with RDP level 2 so you can't erase and re-flash with custom code. You will need to replace both the STM32F072C8 microcontrollers. 
    * Same green LED's for Tx/Rx indicators per CAN node.
* STM32F072C8 - 64 Kbytes of Flash memory
* https://amzn.to/434sq2r
* LED's
    * TX (Green) = PB2
    * RX (Green) = PB10
    * Status (Blue) = PB11

<img alt="Image" src="https://github.com/user-attachments/assets/81525b50-3ec1-4cbf-9a1c-1ac4ac0a45ee" />

***
 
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


***
 

### FW Validation
At this point I have the FW working and CAN-X working so I no longer am using Cangaroo and it's companion FW.
I now have 2 to 3 CANable devices using v3.0.1 FW and CAN-X sending CAN messages back and forth.

### Building the Project
This project was developed in [STM32CubeIDE V1.19.0](https://www.st.com/en/development-tools/stm32cubeide.html) with FW Package `STM32Cube FW_F0 V1.11.5`.
Be sure to use the same versions as to not run into any build issues.


### CAN Jammer
While you're here, check out the [CAN Jammer](https://github.com/karlyamashita/CAN_Jammer_STM32F405RG) project that uses a dual CAN device to help reverse engineer CAN bus messages.