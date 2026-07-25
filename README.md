# STM32F103C8T6 (Bluepill) Interrupt-Driven GPIO

A robust embedded project demonstrating external hardware interrupts, pull-up configurations, and software-based debounce filtering on an STM32 Bluepill using STM32CubeIDE and the HAL library.

---

## Project Overview

When a physical button is pressed, it triggers an external interrupt (`EXTI0`) on the microcontroller. This immediately calls an interrupt service routine (ISR) callback to toggle an external LED connected to a separate GPIO pin (`PA1`). 

To ensure reliable operation, the firmware implements a non-blocking software debounce filter using the system tick timer (`HAL_GetTick()`), overcoming mechanical switch contact bounce.

---

## Hardware Requirements

*   **Microcontroller:** STM32F103C8T6 development board
*   **Programmer:** ST-LINK V2
*   **Input:** 4-leg tactile push button
*   **Output:** External LED with appropriate current-limiting resistor
*   **Breadboard & Jumper Wires**

---

## Pinout & Wiring Configuration

| Component Pin | STM32 Pin | Configuration | Notes |
| :--- | :--- | :--- | :--- |
| **Tactile Button (Leg 1)** | **PA0** | `GPIO_EXTI0` (Falling Edge, Internal Pull-Up) | Straddle the breadboard center trench. |
| **Tactile Button (Leg 4)** | **GND** | Ground | Wire **diagonally** across the button to ensure proper electrical closure. |
| **External LED Anode (+)** | **PA1** | `GPIO_OUTPUT_PUSH_PULL` | High = ON, Low = OFF |
| **External LED Cathode (-)**| **GND** | Ground | Via current-limiting resistor |

---

## Core Implementation Logic

The interrupt callback routine utilizes system ticks to filter out rapid mechanical bounce noise:

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
  static uint32_t last_interrupt_time = 0;
  uint32_t interrupt_time = HAL_GetTick();

  // 200ms debounce window
  if (interrupt_time - last_interrupt_time > 200) 
  {
    if(GPIO_Pin == GPIO_PIN_0)
    {
      HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_1); 
    }
  }
  
  last_interrupt_time = interrupt_time;
}