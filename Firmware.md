The FW uses queue buffers for CAN messages and for USB CDC messages. The queues are user adjustable in size. 
* All the processing is done outside of the interrupts. 
    * When the FW is processing data from either queue, more data coming in curing interrupt is saved into the next queue to avoid overwriting the data that is currently being processed. 

# Configuring the peripherals
1. Configure CAN peripheral


2. Configure the USB for CDC


3. Configure the Clock


4. Generate code

# Code implementation
Some code will need to be added to the already generated code by STM32CubeIDE.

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