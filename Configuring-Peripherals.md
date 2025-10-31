
### STM32CubeIDE
This project uses the [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) Integrated Development Environment software. At the time of writing this Firmware, I have used version `1.19.00` with `STM32Cube FW_F0V1.11.5` Firmware package.

#### Starting a new project
1. In STM32CubeIDE, select `File>New>STM32 Project`
2. In the `MCU/MPU Selector` tab, search for the part number `STM32F072C8`, then select any row in the table. Click `Next`.
3. Type in a project name, the click `Finish`

#### Enable the CAN peripheral
1. In `Connectivity`, select `CAN`.
2. In `Parameter Settings` tab, we initiate for 500Kbit/s using the following values.
  * Note: If we don't initiate with a valid baud rate, the STM32 will go into a hard fault on POR.
<img width="563" height="529" alt="Image" src="https://github.com/user-attachments/assets/3099c403-fbe2-4b74-8480-8bc7db2ced88" />

3. Be sure to enable the NVIC
<img width="751" height="238" alt="Image" src="https://github.com/user-attachments/assets/86f2ceee-b742-43c8-8b41-cf1530be44a7" />

#### Enable USB for CDC
1. In `Connectivity`, select `USB`
2. In the `Mode` section, select `Device (FS)`
3. In `Parameter Setting` tab, enable `Speed` for `Full Speed 12MBit/s`
<img width="746" height="386" alt="Image" src="https://github.com/user-attachments/assets/2ed4de83-24e9-49a8-855a-d24145111414" />

4. In `Middleware and Software Packs`, select `USB_DEVICE`
5. In the `Mode` section, select `Communication Device Class (Virtual Port Com)`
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
