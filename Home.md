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