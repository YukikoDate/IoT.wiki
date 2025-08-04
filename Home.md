<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Renesas FSP Wiki (Proposal)</h1>
<p>This is a proposal to create a Renesas FSP Wiki, inspired by the <a href="https://github.com/renesas/Arduino/wiki">Renesas Arduino Wiki</a>, to support developers using RA family MCUs with FSP.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>
<p><a href="https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#welcome">Welcome</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#getting-started">Getting Started</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#blinky-tutorial">Blinky Tutorial</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#fsp-configuration">FSP Configuration</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#board-support">Board Support</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#peripheral-examples">Peripheral Examples</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#rtos-integration">RTOS Integration</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#debug--flash">Debug &amp; Flash</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#troubleshooting">Troubleshooting</a></p>
</li>
</ol>
<hr>
<h2>Welcome</h2>
<p>Welcome to the Renesas FSP Wiki!</p>
<p>This Wiki provides step-by-step guidance to help you get started with FSP-based development on RA family MCUs. Whether you're new to embedded systems or just new to Renesas, you'll find useful information here.</p>
<hr>
<h2>Getting Started</h2>
<h3>What is FSP?</h3>
<p>FSP (Flexible Software Package) is Renesas’ software framework that simplifies development on RA MCUs. It includes drivers, middleware, RTOS integration, and configuration tools.</p>
<h3>Step 1: Install e² studio</h3>
<ul>
<li>
<p>Download e² studio from: <a href="https://www.renesas.com/software-tool/e-studio">Renesas Downloads</a></p>
</li>
<li>
<p>Install the latest version and make sure FSP is included in the setup</p>
</li>
</ul>
<h3>Step 2: Connect Your Board</h3>
<ul>
<li>
<p>Plug your evaluation board into your PC via USB</p>
</li>
<li>
<p>Confirm that the COM port appears in your device manager</p>
</li>
</ul>
<hr>
<h2>Blinky Tutorial</h2>
<p>Create your first project from scratch with a simple LED blink demo.</p>
<h3>Step-by-step:</h3>
<ol>
<li>
<p>Open e² studio and create a new Renesas RA project</p>
</li>
<li>
<p>Select your target board (e.g. EK-RA8M1)</p>
</li>
<li>
<p>Configure clock and pins in the FSP configurator</p>
</li>
<li>
<p>Add a GPT timer or delay loop to blink an LED</p>
</li>
<li>
<p>Build and flash the project</p>
</li>
</ol>
<hr>
<h2>FSP Configuration</h2>
<h3>Clock Configuration</h3>
<ul>
<li>
<p>Setup main clock source, PLL, and dividers</p>
</li>
<li>
<p>Check system clock matches your board specs</p>
</li>
</ul>
<h3>Pin Configuration</h3>
<ul>
<li>
<p>Assign LEDs, UART, etc. to physical pins</p>
</li>
<li>
<p>Use I/O ports module in FSP</p>
</li>
</ul>
<h3>Stack Configuration</h3>
<ul>
<li>
<p>Add drivers/middleware via "Stacks"</p>
</li>
<li>
<p>Adjust parameters from the configuration panel</p>
</li>
</ul>
<hr>
<h2>Board Support</h2>
<h3>Supported Boards</h3>
<ul>
<li>
<p>EK-RA8M1</p>
</li>
<li>
<p>EK-RA8D1</p>
</li>
<li>
<p>EK-RA6M5</p>
</li>
</ul>
<h3>Notes:</h3>
<ul>
<li>
<p>Differences in pinout and available peripherals are noted per board</p>
</li>
<li>
<p>LCD support (RA8D1), Audio support (RA6M5) mentioned in respective pages</p>
</li>
</ul>
<hr>
<h2>Peripheral Examples</h2>
<p>Provide code snippets and project files for:</p>
<ul>
<li>
<p>UART communication</p>
</li>
<li>
<p>PWM output</p>
</li>
<li>
<p>ADC sampling</p>
</li>
<li>
<p>I2C/SPI master</p>
</li>
</ul>
<p>Each example includes:</p>
<ul>
<li>
<p>.zip of e² studio project</p>
</li>
<li>
<p>Step-by-step setup in FSP</p>
</li>
<li>
<p>Expected output</p>
</li>
</ul>
<hr>
<h2>RTOS Integration</h2>
<h3>FreeRTOS Example</h3>
<ul>
<li>
<p>How to enable RTOS in FSP stack</p>
</li>
<li>
<p>Create tasks for blinking LED and UART</p>
</li>
</ul>
<h3>Azure RTOS ThreadX</h3>
<ul>
<li>
<p>Integration using FSP configurator</p>
</li>
<li>
<p>Memory and thread setup examples</p>
</li>
</ul>
<hr>
<h2>Debug &amp; Flash</h2>
<h3>Debugging with E2 Lite</h3>
<ul>
<li>
<p>Connect, set breakpoints, inspect variables</p>
</li>
</ul>
<h3>Flashing Code</h3>
<ul>
<li>
<p>Use the "Debug" button to write to flash</p>
</li>
<li>
<p>Monitor console for successful flashing</p>
</li>
</ul>
<hr>
<h2>Troubleshooting</h2>

Issue | Solution
-- | --
FSP config errors | Try cleaning the project and rebuilding
Build fails | Check that all stack modules are configured
No COM port | Confirm USB driver is installed
LED not blinking | Confirm pin and clock setup


<hr>
<h2>License &amp; Contact</h2>
<p>For feedback or contributions, please contact the Renesas RA team.</p>
<hr>
<p><em>This Wiki is maintained by the RA FSP community. Contributions are welcome!</em></p></body></html><!--EndFragment-->
</body>
</html># Renesas FSP Wiki (Proposal)

This is a proposal to create a Renesas FSP Wiki, inspired by the [[Renesas Arduino Wiki](https://github.com/renesas/Arduino/wiki)](https://github.com/renesas/Arduino/wiki), to support developers using RA family MCUs with FSP.

---

## Table of Contents

1. [[Welcome](https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#welcome)](#welcome)
2. [[Getting Started](https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#getting-started)](#getting-started)
3. [[Blinky Tutorial](https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#blinky-tutorial)](#blinky-tutorial)
4. [[FSP Configuration](https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#fsp-configuration)](#fsp-configuration)
5. [[Board Support](https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#board-support)](#board-support)
6. [[Peripheral Examples](https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#peripheral-examples)](#peripheral-examples)
7. [[RTOS Integration](https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#rtos-integration)](#rtos-integration)
8. [[Debug & Flash](https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#debug--flash)](#debug--flash)
9. [[Troubleshooting](https://chatgpt.com/c/688ffeb9-daf4-8004-aeee-b26fbf2b98d5#troubleshooting)](#troubleshooting)

---

## Welcome

Welcome to the Renesas FSP Wiki!

This Wiki provides step-by-step guidance to help you get started with FSP-based development on RA family MCUs. Whether you're new to embedded systems or just new to Renesas, you'll find useful information here.

---

## Getting Started

### What is FSP?

FSP (Flexible Software Package) is Renesas’ software framework that simplifies development on RA MCUs. It includes drivers, middleware, RTOS integration, and configuration tools.

### Step 1: Install e² studio

* Download e² studio from: [[Renesas Downloads](https://www.renesas.com/software-tool/e-studio)](https://www.renesas.com/software-tool/e-studio)
* Install the latest version and make sure FSP is included in the setup

### Step 2: Connect Your Board

* Plug your evaluation board into your PC via USB
* Confirm that the COM port appears in your device manager

---

## Blinky Tutorial

Create your first project from scratch with a simple LED blink demo.

### Step-by-step:

1. Open e² studio and create a new Renesas RA project
2. Select your target board (e.g. EK-RA8M1)
3. Configure clock and pins in the FSP configurator
4. Add a GPT timer or delay loop to blink an LED
5. Build and flash the project

---

## FSP Configuration

### Clock Configuration

* Setup main clock source, PLL, and dividers
* Check system clock matches your board specs

### Pin Configuration

* Assign LEDs, UART, etc. to physical pins
* Use I/O ports module in FSP

### Stack Configuration

* Add drivers/middleware via "Stacks"
* Adjust parameters from the configuration panel

---

## Board Support

### Supported Boards

* EK-RA8M1
* EK-RA8D1
* EK-RA6M5

### Notes:

* Differences in pinout and available peripherals are noted per board
* LCD support (RA8D1), Audio support (RA6M5) mentioned in respective pages

---

## Peripheral Examples

Provide code snippets and project files for:

* UART communication
* PWM output
* ADC sampling
* I2C/SPI master

Each example includes:

* .zip of e² studio project
* Step-by-step setup in FSP
* Expected output

---

## RTOS Integration

### FreeRTOS Example

* How to enable RTOS in FSP stack
* Create tasks for blinking LED and UART

### Azure RTOS ThreadX

* Integration using FSP configurator
* Memory and thread setup examples

---

## Debug & Flash

### Debugging with E2 Lite

* Connect, set breakpoints, inspect variables

### Flashing Code

* Use the "Debug" button to write to flash
* Monitor console for successful flashing

---

## Troubleshooting

| Issue             | Solution                                    |
| ----------------- | ------------------------------------------- |
| FSP config errors | Try cleaning the project and rebuilding     |
| Build fails       | Check that all stack modules are configured |
| No COM port       | Confirm USB driver is installed             |
| LED not blinking  | Confirm pin and clock setup                 |

---

## License & Contact

For feedback or contributions, please contact the Renesas RA team.

---

*This Wiki is maintained by the RA FSP community. Contributions are welcome!*