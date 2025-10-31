# Code implementation
Some code will need to be added to the already generated code by STM32CubeIDE. This should have been done in [Configuring Peripherals](https://github.com/karlyamashita/CANable_STM32F072C8/wiki/Configuring-Peripherals)

### USB interrupt
When you receive USB data, the function `CDC_Receive_FS` in `USB_DEVICE/App/usbd_cdc_if.c` file is called. 
You add the code `USB_AddRxBuffer(&usb_msg, Buf, *Len);` as shown below. The parsing of the USB data is done by my parsing routine.
```
static int8_t CDC_Receive_FS(uint8_t* Buf, uint32_t *Len)
{
  /* USER CODE BEGIN 6 */
  USBD_CDC_SetRxBuffer(&hUsbDeviceFS, &Buf[0]);
  USBD_CDC_ReceivePacket(&hUsbDeviceFS);

  USB_AddRxBuffer(&usb_msg, Buf, *Len);

  return (USBD_OK);
  /* USER CODE END 6 */
}
```

### main.c
In `main.c`, you will need to add 2 function calls. `PollingInit` before main while loop and `PollingRoutine` inside the main while loop.
```
 /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  PollingInit();
  while (1)
  {
	  PollingRoutine();
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
```
### `main.h`
In `main.h`, add the following includes and defines
```
/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */

#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>
#include <string.h>
#include <stdlib.h>
#include <math.h>
#include <errno.h>
#include <ctype.h>
#include <inttypes.h>
#define Nop() asm(" NOP ")

#include "ErrorStatus.h"
#include "ProtocolCommands.h"
#include "RingBuffer.h"
#include "CAN_Buffer.h"
#include "CAN_Filter.h"
#include "CAN_Mode.h"
#include "GPIO_Handler.h"
#include "STM32_UID.h"
#include "TimerCallback.h"
#include "UART_DMA_Idle_Circular_Drv_STM32.h"
#include "USB_CDC_Buffer.h"
#include "USB_CAN_Convert.h"

#include "PollingRoutine.h"

extern CAN_HandleTypeDef hcan;
extern UART_HandleTypeDef huart1;

extern TimerCallbackStruct timerCallback;
extern USB_MsgStruct usb_msg;
extern CAN_MsgStruct can_msg;
extern UART_DMA_Struct_t uart1_msg;

/* USER CODE END Includes */
```
# Generating firmware
You can now generate the firmware.

1. Click on the build icon to verify there are no build errors.
2. If you have a ST-LinkV2 or V3 and your CANable device has the SWD pins soldered to it, you can program directly using [ST-Link programming](https://github.com/karlyamashita/CANable_STM32F072C8/wiki/ST%E2%80%90Link-Programming).
3. If you don't have SWD pins, then proceed to [Programming BIN File](https://github.com/karlyamashita/CANable_STM32F072C8/wiki/Programming-BIN-File)


<br><br>

### USB Data structure
| Command | Reserved | Size | Data |
| --- | --- | --- | --- |
| 1 byte command | future use | Size of Data | The CAN data structure |
| uint8_t | uint16_t | uint8_t | uint8_t data[252] |

### `data` structure in `USB Data Structure`, (CAN Data structure)
| IDE | RTR/Err | Node | Reserved | ArbID | DLC | Data |
| --- | --- | --- | --- | --- | --- |--- |
| uint8_t | RTR:1/Err:1 | Node:4 | uint8_t | uint32_t | uint8_t | uint8_t data[8] |    

#### Commands
| Command value | Name | Description | Type |
| --- | --- | --- | --- |
| 0x80 | CAN message | Send/Receive CAN message | This command will send `Reserved`, `Size` and `Data` values.
| 0x30 | CAN mode | Sets the CAN mode |
| 0x90 | Info | Get's CAN BTR, Version, Hardware, and Frequency at once.
| 0x91 | CAN BTR | Get the CAN bit rate as register value | Will return a 4 byte value
| 0x92 | Version | Get the FW version | Will return a string value
| 0x93 | Hardware | Get the Hardware version | Will return a string value
| 0x94 | Frequency | Get the APB1 or PCLK1 frequency | Will return a string value
| 0x95 | CAN Baud rate | Set the baud rate. | This command will send `Reserved`, `Size` and `Data` values.