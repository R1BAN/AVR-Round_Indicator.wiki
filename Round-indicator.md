This is a dual-scale LED indicator based on ATMega48 MCU.
* Each scale can show from 0 to 10 LED
* Bar and point modes are available (configurable before compilation)
* Lowest and highest LED blinking available when measured value is below lowest or above highest value allowed

## Board design
Directory [BOARD](https://github.com/R1BAN/AVR-Round_Indicator/tree/master/board) contains:
* Sprint Layout file
* Drawings of board

## Source code
Now values to be displayed can only be taken from ADC. Source codes are in [code-ADC](https://github.com/R1BAN/AVR-Round_Indicator/tree/master/code-ADC) directory.
Program is based on a task-queue dispatcher architecture.
### INC files
* **CONFIG.INC** Most of features available are configured in this file (see comments)
* **DESCRIPT.INC** Before executable code a preambula goes to determine options set in program compiled (see comments)
* **PORTS.INC** Describes usage of port pins
* **MARCO.INC** Macros used in firmware project
* **TASK_TABLE.INC** Part of task dispatcher - addresses of routines serving tasks
### ASM files
* **SCALEMETER.ASM** This is **the main file**. It contains power-on routine and a task queue processor in main loop
* **SYSTEM_TASK_HANDLERS.ASM** This file contains system routines to put new tasks into a queue and to set/update a timer
* **SYSTEM_TIMER_SERVICE.ASM** This file contains system routines for timers service. Those a timer interruption handler (running very fast, pushes a system task into main queue) and a routine for serving system timers which decreases timeout and pushes tasks into main queue when necessary
* **METERING.ASM** This file contains routines related to ADC usage. Those are interruption handler (puts value measured into a shared variable and changes ADC channel, after a subprogram is called to convert value from ADC to value being shown on display), a subprogram for conversion and two subroutines decreasing peak values for each channel
* **LED_LIGHTING.ASM** This file contains routine for lighting up a scale A or B, changing each time the routine is called. Also a pair of routines to serve led blinking is in this file.
* **MATH.ASM** This file contains division routine (8-bit by 8-bit and 16-bit by 8-bit)