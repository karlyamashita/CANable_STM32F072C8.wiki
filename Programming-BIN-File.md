## How to program the CANable device

Be sure to download the BIN file for your specific device. Each FW has their own hardware name embedded. When you connect to the device using CAN-X, the device name will show so you know which device you are communicating with, if you have multiple CAN-X opened. 

Go to this website and use the DFU updater https://devanlai.github.io/webdfu/dfu-util/


### Be sure to put your CANable into boot mode. Refer to the document for your CANable device for setting it in boot mode. 

### 1. Click on the Connect button.

<img width="713" height="716" alt="Image" src="https://github.com/user-attachments/assets/7ee1b2f7-a3e0-450e-802d-053927c2f6c4" />

### 2. A pop-up window will show. Select the device you want to connect to. It's usually the one that shows STM32 bootloader. Click Connect button.

<img width="440" height="440" alt="Image" src="https://github.com/user-attachments/assets/07064c55-3fa0-49d1-b777-4b8c2bb9ec92" />

### 3. Another window will pop-up indicating there are several DFU interfaces. Select the one that says `Internal Flash` and press `Select Interface` button.

<img width="662" height="158" alt="Image" src="https://github.com/user-attachments/assets/42375141-969d-41a7-b5e5-a1011d52902a" />

### 4. Click on the `Choose File` and select the bin file for your CANable interface. Click on `Download` button to start the update.

<img width="698" height="802" alt="Image" src="https://github.com/user-attachments/assets/d5532d77-679f-42fc-a40d-7b174e525abd" />

### 5. If successful, you should get a `Done!` indication. 

<img width="713" height="522" alt="Image" src="https://github.com/user-attachments/assets/8ac3ca60-674d-429d-b492-7bfa1dc1158b" />
<br><br>


6. Disconnect the CANable from the USB cable or computer and disable the boot pin.
7. Re-connect the USB cable back to the CANable and you should hear it connect to the computer.
8. The 2 LED's should blink 3 times as an indication that the FW is running. 
   * Some devices have a green/blue LED's while others may have the same color for both LED's.
   * A 3rd LED usually indicates Power when connected to a USB port.
9. If you don't get the LED's to blink, then double check to be sure you have selected the correct FW for your device and try updating again. 