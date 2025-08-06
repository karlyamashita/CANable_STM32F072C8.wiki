Welcome to the CANable__STM32F072C8 wiki!

### What's new
* This project now has all the drivers in the project instead of linking to certain drivers located outside of the project and in my `common_libraries` folder. Over the months/years I would make some updates to the drivers but then it would break the original projects because they were linked and were not compatible anymore.
* I am using the USB CDC driver instead of the Custom HID driver. So now the device connects as a COM port device. This makes it easier to work with and to avoid having to add data arguments to the `CUSTOM_HID_ReportDesc_FS` function in `usbd_custom_hid_if.c` file in the Custom HID version. 
* The USB driver I used for the PC was very limiting. After a handful of disconneting/connecting the CAN device to the computer, the software would eventually stop auto connecting to the device. So that is why I have moved away from Custom HID and now using CDC.



### Software
 I will be working on converting the original CAN-X software to work in COM port mode. Once it is done then I will post a link to the project.


### Hardware
Here is some info on the hardware I'm using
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

* FYSETC UCAN
  * STM32F072CB - 128 Kbytes of Flash memory
  * LED's
    * TX (Red) = PA0
    * RX (Red) = PA1
  * https://www.aliexpress.us/item/3256804693531192.html?spm=a2g0o.order_list.order_list_main.423.47011802yfY2JM&gatewayAdapt=glo2usa

### Firmware
