## Overview

In this lab you will: 
* Create a knock detector using an accelerometer. 
* Learn how to use the protocol analyzer for the SPI protocol 

## Resources
* [Nucleo L432KC pinout](https://os.mbed.com/platforms/ST-Nucleo-L432KC/)
* [Sparkfun ADXL362 Module](https://www.sparkfun.com/products/11446)
* [Analog Devices ADXL362 Datasheet](http://www.analog.com/en/products/mems/accelerometers/adxl362.html)
* [Serial Triggering Scope Module](documents/mdo3emb.pdf)

## 1.0) Soldering pins onto accelerometer module 

In this step, you will solder pins on the bottom side of your accelerometer module. **The module should be mounted on the breadboard such that the accelerometer chip is facing up and away from the breadboard.**  The pins will enable you to connect the sparkfun accelerometer module to a breadboard. **Make sure to use the breadboard as a guide to ensure that the pins are vertical such that the module can be inserted.** 

## 2.0) Mbed Setup

You will be using the Nucleo STM32L432KC mbed for this lab. Create a new project based on the "Blinky LED test for the ST nucleo boards". Make sure that this project actually runs on your board. 

## 3.0) ADXL362 Library

Import the [ADXL362 library](https://os.mbed.com/teams/AnalogDevices/code/ADXL362/) into your project. 

## 4.0) Accelerometer Connection

In this portion of tha lab, you will be connecting the accelerometer module to the Nucleo board. The following are general guidelines for avoiding the early demise of the modules:) 

* Pull power from the nucleo board prior to changing any wiring (remove the USB cable).
* **The modules that we use in this class need to be powered with +3.3V.** 5V is available on the nucleo - **don't connect it! It will damage the modules.** Measure the voltage on the nucleo power pin that you are considering connecting prior to connecting a module. You should bring the +3.3V and GND signals to the vertical runs on the board. This will allow you to easily connect modules (by convention +3.3V should be red and GND should be blue). 
* Double check your wiring prior to applying power to the modules. A few minutes of effort here can prevent component damage or more likely a bug that is difficult to track down. 
* Keep a notebook of what you are doing and why. This will allow your future self to back track to understand what was done. This will become more and more important as our system becomes more complex.

The following are the connections that you should make between the accelerometer module pins. Because the labels are on the back side of the board, you may have to remove the accelerometer one or more times to confirm the labels. **Alternatively, a detailed sketch in your notebook can be very helpful here ...**

| ADXL362 Module | Nucleo L432KC Module | 
| :------------: | :------------------: | 
| +V             | 3V3                  | 
| GND            | GND                  | 
| INT1           | PA_8                 | 
| INT2           | No Connect           | 
| SCK            | PA_1                 |
| MOSI           | PA_7                 |
| MISO           | PA_6                 |
| CS             | PA_0                 |

## 5.0) Basic Functionality Test

The following is an example of a program that reads from the accelerometer and prints the accelerations in each axis. 

```cpp
#include "mbed.h"
#include "ADXL362.h"
 
// Interface pulled from ADXL362.cpp
// ADXL362::ADXL362(PinName CS, PinName MOSI, PinName MISO, PinName SCK) :
ADXL362 adxl362(PA_0,PA_7,PA_6,PA_1);

int main() {
    adxl362.reset();
    wait_ms(600); // we need to wait at least 500ms after ADXL362 reset
    adxl362.set_mode(ADXL362::MEASUREMENT);
    int8_t x,y,z; 
    
    while(1) {
        x=adxl362.scanx_u8();
        y=adxl362.scany_u8();
        z=adxl362.scanz_u8();
        printf("x = %d y = %d z = %d\r\n",x,y,z);
        wait_ms(100);
    }
}
```
## 6.0) ADXL362 Register Print Function 

Create a function that will read and print a specified range of registers the ADXL362. The prototype for the function should be the following: 

**int adxl362_reg_print(int start, int length);**

Test for the following error conditions and return a -1 if one or more is detected.

* Confirm that start is within the range 0x00-0x2E. 
* Confirm that length is positive (including 0). If the function is passed 0 for the length, the registers from the passed start value to the end of the registers should be printed. 
* Confirm that the DEVID_AD register has a value of **0xAD**. This register is a constant to confirm that valid communication has been established with the device. 

Once communication and the inputs have been verified, each of the specified registers should be read and printed to the screen. The format should be as follows: 

```
Reg Address (hex): Register Name = value(hex)
``` 

Example: 

```c
return_val = adxl362_reg_print(0,3);
```

```
0x00: DEVID_AD=0xAD
0x01: DEVID_MST=0x1D
0x02: PARTID=0xF2
```
The return value should be 0 if the function does not identify an error condition specified above. 

## 7.0) Using the protocol analyzer in the oscilloscope 

* Connect the logic probes to the SPI pins on the nucleo board. 
* Repeatedly call the **adxl362_reg_print** with 0,0 as the arguments. This should cause the function to print out all of the registers.  
* Trigger on a read to the REVID register. 
* Demonstrate that you have triggered on this value to a course instructor or AI. 

## 8.0) Create a vibration detector

Set up the accelerometer to detect a knock on the workbench. Once a knock is detected, your code should light and led for 2 seconds. During the led lighting period, the code should ignore the acceleromter. Additionally, the code should print the number of knocks since reset on the console. 

You algorithm should allow the board to work even if it is not laying flat on the workbench. For example, it should still work if the breadboard is resting on an edge rather than on the typical flat orientation.  

Adjust the trigger threshold to limit the sensitivity of your algorithm to extraneous vibration that would be falsely detected as a knock. 

You should create a document that explains your approach to the solution of this problem. 

## 9.0) Eagle Schematic Update

Update your schematic to include the connections between the accelerometer and the nucleo board. Create a prelinary placement and route traces between the components. 

## 9.0) Challenge Extension to 8.0 - Extra Credit

Create an algorithm to automatically determine and adjust the threshold. Document your solution. 

## Scoring 

* Accelerometer wired properly and operational [10]
* Accelerometer register printing function [30]
* Demo of SPI protocol analysis of the REVID register [10]
* Vibration Detector 
    * Detector Code [30]
    * Documentation explaining the functionality of your solution [10]
* Eagle Schmatic and Preliminary Component Routing [10]
* **Extra Credit:** Challenge Assignment
    * Automatic Threshold Detection Code [15]
    * Documentation [5]

*  **TOTAL [100 + 20 points extra credit]:**

