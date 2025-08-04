# RA0E1 Tutorial – Getting Started with FPB-RA0E1

This guide helps you get started with the RA0E1 Fast Prototyping Board (FPB-RA0E1) using e² studio and the Flexible Software Package (FSP).

📄 [Original Document (PDF)](https://www.renesas.com/ja/document/gde/ra0e1-group-fpb-ra0e1-tutorial?language=en&r=25539626)

---

## Overview

This tutorial covers:
- Setting up the development environment
- Creating a new FSP project
- Blinking an LED on the FPB-RA0E1 board
- Debugging and running the project
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/4810b32e-0fd4-455f-bf54-bd53d2686e16" />

---

## Requirements

- **Board**: FPB-RA0E1
- **IDE**: e² studio (2024-01.1 or later)
- **FSP**: Version 5.2.0 or later
- **Cable**: USB Micro-B

---

## Step 1: Install e² studio

1. Download Renesas e² studio & FSP from [GitHub](https://github.com/renesas/fsp/releases).
- Please download the appropriate file for your operating system from the Release Notes section.
If you're using Windows, click the "here" link inside the red box.
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/d3e83933-0a65-4b6b-b864-b99f7ee21849" />
---

## Step 2: Create a New Project

1. Launch e² studio.
<img width="704" height="326" alt="image" src="https://github.com/user-attachments/assets/7949239d-ce79-4b75-81c9-da7d261bdd97" />

2. Select `File > New > Renesas RA C/C++ Project`.
<img width="980" height="164" alt="image" src="https://github.com/user-attachments/assets/01e74741-cc27-476b-bab1-93cf4c2103e0" />

3. Project name Write any name and click "Next"
<img width="984" height="372" alt="image" src="https://github.com/user-attachments/assets/cc1482c5-5bcf-47de-a9e1-f60723010d11" />

4. Choose `FPB-RA0E1` as your board.
<img width="551" height="459" alt="image" src="https://github.com/user-attachments/assets/c51ed05f-ff20-40a9-a18b-6336d2f68909" />

5. Confirm the settings in the red framed areas and click "Next.
<img width="785" height="719" alt="image" src="https://github.com/user-attachments/assets/0fa2a011-08f1-4a66-a536-0759eec4dbee" />

6.Set the following:
   - **Artifact Type**: `Executable`
   - **RTOS**: `No RTOS`
<img width="966" height="382" alt="image" src="https://github.com/user-attachments/assets/e646a2de-2835-4ffb-9880-700661d27405" />

7.Set Template type `Bare Metal - Minimal`
- Bare Metal - Blinky will generate an application which toggles all on board LEDs determined from the BSP using a simple software delay.
- Bare Metal - Minimal will generate an empty application with basic C-runtime setup but no executable code.
<img width="661" height="577" alt="image" src="https://github.com/user-attachments/assets/36c15478-6890-4d80-bc7b-802541a941b0" />


---

## Step 3: Configure FSP

1. Open the **Configuration.xml** file.
2. Set up the clock tree.
3. Configure **pins** to control LED1 (P205).
4. Add a software delay using **gpt** or **software delay module**.

---

## Step 4: Add Code to Main Function

```c
#include "hal_data.h"

void R_BSP_WarmStart(bsp_warm_start_event_t event)
{
    if (BSP_WARM_START_POST_C == event)
    {
        R_IOPORT_PinWrite(&g_ioport_ctrl, BSP_IO_PORT_02_PIN_05, BSP_IO_LEVEL_HIGH);
    }
}

void hal_entry(void)
{
    while (1)
    {
        R_IOPORT_PinWrite(&g_ioport_ctrl, BSP_IO_PORT_02_PIN_05, BSP_IO_LEVEL_HIGH);
        R_BSP_SoftwareDelay(500, BSP_DELAY_UNITS_MILLISECONDS);
        R_IOPORT_PinWrite(&g_ioport_ctrl, BSP_IO_PORT_02_PIN_05, BSP_IO_LEVEL_LOW);
        R_BSP_SoftwareDelay(500, BSP_DELAY_UNITS_MILLISECONDS);
    }
}

```

## Step 5: Build and Debug

1. Click **Build Project** in e² studio.
2. Connect the **FPB-RA0E1** board to your PC via USB.
3. Click **Debug** to program and run the code on the hardware.

✅ You should see the onboard LED blink at **1Hz**.

---

### Tips

- If the LED does not blink, double-check the **pin configuration**. The LED is connected to **P205**.
- Use the **IOPORT module** to control GPIO pins effectively.