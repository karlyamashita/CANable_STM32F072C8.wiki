Welcome to the CANable__STM32F072C8 wiki!

#### What's new
* This project now has all the drivers in the project instead of linking to certain drivers located outside of the project and in my `common_libraries` folder. Over the months/years I would make some updates to the drivers but then it would break the original projects because they were linked and were not compatible anymore.
* I am using the USB CDC driver instead of the Custom HID driver. This makes it easier to work with and to avoid having to add data arguments to the `CUSTOM_HID_ReportDesc_FS` function in `usbd_custom_hid_if.c` file. 