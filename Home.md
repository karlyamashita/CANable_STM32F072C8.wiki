Welcome to the CANable__STM32F072C8 wiki!

#### What's new
* This project now has all the drivers in the project instead of linking to certain drivers located outside of the project and in my `common_libraries` folder. Over the months/years I would make some updates to the drivers but then it would break the original projects because they were linked and were not compatible anymore.
* I am using the USB CDC driver instead of the Custom HID driver. So now the device connects as a COM port device. This makes it easier to work with and to avoid having to add data arguments to the `CUSTOM_HID_ReportDesc_FS` function in `usbd_custom_hid_if.c` file in the Custom HID version. 
* The USB driver I used for the PC was very limiting. After a handful of disconneting/connecting the CAN device to the computer, the software would eventually stop auto connecting to the device.