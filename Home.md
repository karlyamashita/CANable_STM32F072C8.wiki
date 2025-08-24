Welcome to the CANable__STM32F072C8 wiki!

### What's new
* This project now has all the drivers in the project instead of linking to certain drivers located outside of the project and in my `common_libraries` folder. Over the months/years I would make some updates to the drivers but then it would break the original projects because they were linked and were not compatible anymore.
* I am using the USB CDC driver instead of the Custom HID driver. So now the device connects as a COM port device. This makes it easier to work with and to avoid having to add data arguments to the `CUSTOM_HID_ReportDesc_FS` function in `usbd_custom_hid_if.c` file in the Custom HID version. 
* The USB driver I used for the PC was very limiting. After a handful of disconneting/connecting the CAN device to the computer, the software would eventually stop auto connecting to the device. So that is why I have moved away from Custom HID and now using CDC.



### CAN bus analyzer software
[CAN-X CDC](https://github.com/karlyamashita/CAN-X) has been updated to work with these devices. There are some pending issues but so far sending and receiving CAN messages works.



### Hardware
Here is some info on the hardware I'm using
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
    * Provided schematic upon request.
  * Cons
    * LED's are not using the default PA0/PA1 pins.
    * I wish the LED's were different colors like the original CANable.
    * Uses USB Type A connector. 
    * The device no longer goes into boot mode so isn't recognized. However, it is still can be programmed by SWD pins. Will need to replace since it's from Amazon and under 30 days.
  * STM32F072CB - 128 Kbytes of flash memory
  * LED's
    * Tx (Yellow) = PB0
    * Rx (Yellow) = PB1
  * Get [USB to CAN Bus Converter](https://amzn.to/45cS3PZ) on Amazon. Currently $18.99

![alt](https://m.media-amazon.com/images/I/61HXb2xW04L._AC_SX679_.jpg)

***

### Innomaker USB2CAN
  * Pros
    * Build quality is good. 
    * ISO1050 CAN bus isolation IC.
    * Uses standard DB9 CAN bus pinouts.
    * Has adapter from DB9 to screw terminals.
    * Has a status LED that can be controlled by STM32. I just blink it for a SOH so you know it's running.
    * Looks to have UART and I2C pin access. Need to schematic to confirm which pins are used.
  * Cons
    * LED's are not using the default PA0/PA1 pins. 
    * I wish the LED's were different colors like the original CANable.
    * Uses micro-USB connector. 
    * No case for this version I have. Innomaker does have another version in a case. I need to get a hold of one for validation. 
    * Need to solder a 2 pin header for the Boot pin.
    * Need to solder a 2 pin header for the 120 Ohm terminating resistor.
  * STM32F072C8 - 128 Kbytes of flash memory
  * LED's    
    * Tx (Red) = PB2
    * Rx (Red) = PB10
    * Status (Red) = PB11
  * Get [USB2CAN](https://amzn.to/4fMHYNc) on Amazon.

![alt](https://m.media-amazon.com/images/I/71sFoVlvxCL._AC_SL1500_.jpg)

***

### P_CAN 0.7e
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
  * https://www.aliexpress.us/item/3256806155538036.html?spm=a2g0o.order_list.order_list_main.232.2308180259DakN&gatewayAdapt=glo2usa
![Image](https://github.com/user-attachments/assets/e3d27cf0-35b3-4221-a780-e724107bc9ce)
  >Note: It does not come with the 4-pin white connector as seen in picture. I soldered one in for using SWD debbuging.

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

