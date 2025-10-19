
#### Enable the CAN peripheral
1. In Connectivity, select CAN.
2. In parameter settings tab, we initiate for 500Kbit/s using the following values.
  * Note: If we don't initiate with a valid baud rate, the STM32 will go into a hard fault on POR.
<img width="563" height="529" alt="Image" src="https://github.com/user-attachments/assets/3099c403-fbe2-4b74-8480-8bc7db2ced88" />

3. Be sure to enable the NVIC
<img width="751" height="238" alt="Image" src="https://github.com/user-attachments/assets/86f2ceee-b742-43c8-8b41-cf1530be44a7" />

#### Enable USB for CDC
1. In `Connectivity`, select `USB`
2. Under `Mode`, select `Device (FS)`
3. In `Parameter Setting` tab, enable `Speed` for `Full Speed 12MBit/s`
<img width="746" height="386" alt="Image" src="https://github.com/user-attachments/assets/2ed4de83-24e9-49a8-855a-d24145111414" />

4. In `Middleware and Software Packs`, select `USB_DEVICE`
5. Under `Mode`, select `Communication Device Class (Virtual Port Com)`
<img width="752" height="538" alt="Image" src="https://github.com/user-attachments/assets/52513c6e-6424-49b7-8b06-67923a3d59be" />

#### LEDs
All LEDs are set as an output.
1. Left click on a specific pin, set as an `GPIO_Output`.
2. Right click the pin and select `Enter User Label` to rename.
<img width="494" height="248" alt="Image" src="https://github.com/user-attachments/assets/0567a841-3e8d-4f2c-9a72-ed6b9d42bf4e" />

### Generate code
1. In the menu, select `Project` and then `Generate Code`. Short cut `Alt+K`
<img width="185" height="256" alt="image" src="https://github.com/user-attachments/assets/2ca243d7-adcd-4de1-aa79-d3d3dd3d441b" />

2. Go on to the [Firmware](https://github.com/karlyamashita/CANable_STM32F072C8/wiki/Firmware) section to add code
