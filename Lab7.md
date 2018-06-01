## Overview

In this lab you will: 
* Create an altimeter using a pressure sensor module. 

## Resources
* [Nucleo L432KC pinout](https://os.mbed.com/platforms/ST-Nucleo-L432KC/)
* [Sparkfun MPL3115A2 Module](https://www.sparkfun.com/products/11084)
* [NXP MPL3115 Pressure Sensor Datasheet](https://www.nxp.com/docs/en/data-sheet/MPL3115A2.pdf)
* [Serial Triggering Scope Module](documents/mdo3emb.pdf)

## 1.0) Soldering pins onto pressure sensor module 

**Make sure that the pressure sensor is facing up on the breadboard as the hole into the device needs to remain uncovered.**

## 2.0) MPL3115 Library

Import the [MPL3115 library](https://os.mbed.com/teams/NXP/code/MPL3115A2/) into your project. 
**Alternative library that has more functionality - [MPL Library](https://os.mbed.com/teams/MSS/code/MPL3115A2/)**

Example Code that utilizes the library
```c 
#include "mbed.h"
#include "MPL3115A2.h"

Serial pc(SERIAL_TX, SERIAL_RX);
DigitalOut myled(LED1);

// Selects SDA as I2C1_SDA on pin PB_7
// Selects SCL on I2C1_SCL on pin PB_6
// The I2C address of the pressure sensor is fixed at 0x60. 
MPL3115A2 pressure_sensor(PB_7,PB_6,0x60);

int main() {
    uint8_t id;
    pc.printf("\n\r*** MPL3115A2 Pressure/Temperature Sensor Test *** \n\r");
    while ((id=pressure_sensor.getID())!=0xC4) {
        pc.printf("Status read unsuccessful: Value = 0x%02x\n\r",id);
        pc.printf("Check wiring to the pressure sensor\n\r",id);
        pc.printf("Retesting for correct ID in 1 second...\n\r");
        wait(1);
    }
    pc.printf("Status read successfully: Value = 0x%02x\n\r",id);
    pc.printf("***1hz readings from the pressure sensor***\n\r");
    while(1) {
        pc.printf("%f hPA; %f m\n\r",pressure_sensor.getPressure(),pressure_sensor.getAltitude());
        myled = !myled;
        wait(1);
    }
}
```

## 3.0) Pressure Sensor Module Connections 

You should add the pressure sensor to your system from Lab 6. **Do not unwire the accelerometer.** Eventually, we need to have a breadboard with the capabilities of each sensor that we add. 

| MPL3115 Module | Nucleo L432KC Module | 
| :------------: | :------------------: | 
| INT2           | No Connect           | 
| INT1           | No Connect           | 
| SDA            | PB_7                 | 
| SCL            | PB_6                 | 
| VCC            | +3.3V                |
| GND            | GND                  |


## 4.0) MPL3115 Register Print Function 

Create a function that will read and print a specified range of registers the MPL3115. The prototype for the function should be the following: 

**int mpl3115_reg_print(int start, int length);**

Test for the following error conditions and return a -1 if one or more is detected.

* Confirm that start is within the range 0x00-0x2D. 
* Confirm that length is positive (including 0). If the function is passed 0 for the length, the registers from the passed start value to the end of the registers should be printed. 
* Confirm that the WHO_AM_I register has a value of **0xC4**. This register is a constant to confirm that valid communication has been established with the device. 

Once communication and the inputs have been verified, each of the specified registers should be read and printed to the screen. The format should be as follows: 

```
Reg Address (hex): Register Name = value(hex)
``` 

Example: 

```c
return_val = mpl3115_reg_print(0,3);
```

```
0x00: STATUS=0x00
0x01: OUT_P_MSB=0x00
0x02: OUT_P_CSB=0x00
```
The return value should be 0 if the function does not identify an error condition specified above. 

## 5.0) Using the protocol analyzer in the oscilloscope 

* Connect the logic probes to the I2C pins on the nucleo board. 
* Repeatedly call the **mpl3115_reg_print** with 0,0 as the arguments. This should cause the function to print out all of the registers.  
* Trigger on a read to the WHO_AM_I register. 
* Demonstrate that you have triggered on this value to a course instructor or AI. 

## 6.0) Bread board battery power

In lab, you will be given a charger board/battery. This will allow you to power your board from a battery along with charging the battery from USB.

The board is a lipo charger module that is available from Sparkfun. It allows the user to set the amount of current that will be used to charge the battery through onboard switches. 

* [Top Level Charger Page](https://www.robotshop.com/en/sparkfun-adjustable-lipo-charger.html?gclid=EAIaIQobChMI3abqvb7J2QIVRLXACh1JFwSlEAQYAyABEgILCPD_BwE)
* [Charger Schematic with switch settings table](https://www.robotshop.com/media/files/pdf/sparkfun-adjustable-lipo-charger-schematic.pdf)

Do the following to install your charger
* **Remove the power from your breadboard.**
* Pull the transparent yellow tape from the dip switches that control the current. 
* Look at the schematic linked above and set the current output of the charger to 100mA. 
* The charger has 4 pins. Because of the width of the charger, you will need to run the wires under the charger board. It will work best to use cut wires for this portion to allow the wires to run flat against the breadboard. 
* Wire the charger as follows: 

| Lipo Charger | Nucleo L432KC Module | 
| :------------: | :------------------: | 
| Batt+          | VIN           | 
| Batt-          | GND          | 
| INPUT          | 5V                 | 
| GND            | GND                 | 

* Double (and triple) check your wiring prior to applying power to the board. Seriously, getting these wires swapped can cause damage to the system components. 
* Attach a 400mah lipo battery to the white, 2 pin connector on the board. The charger, red light will come on and the STM32 board should power on. The red led indicates that the board has power (coming from the battery in this case) 
* Attach a USB cable to the STM32 board. Operationally, you can power the charger from either the USB on the charger or from the USB on the STM32 board. However, you will likely want to use the STM32 usb connection as it provides the download/tty functionality. 
* You should notice that a blue light is on. This light indicates that the battery is charging. When it goes out, the battery has been fully charged.
* **Only connect the battery when you are testing or you want to charge the battery. Leaving the battery attached and allowing the STM32 board to completely deplete the battery will damage it.**

## 6.0) Elevator Altimeter 

Utilize your system to measure the maximum vertical velocity of two elevators - one at Luddy Hall and the Geology elevator. Go from the bottom to the top and back. It is ok if your runs are interrupted by stops at floors. 

Your data logger should have the following properties:

* Pressure/Temperature Sampling Rate: 10 Hz 
* Utilize a GPIO pin to indicate that sampling should begin. You can move a GPIO pin's connection from ground to +3.3V to start the sampling. Grounding the pin should stop collection. 
* The user LED on the Nucleo Board should flash at 1Hz when data is being collected. 
* When a 'p' is detected, your program should print the data that was collected on the run to the terminal. This data should be in the format:

```c 
temp_0 pressure_0
temp_1 pressure_1
temp_2 pressure_2
...
temp_n pressure_n
``` 

Create a graph if the speed of the elevator over time. You may use any technique that you would like for creating this graph. Python, Excel, Matlab, etc... You should incorporate this graph in a document that explains your approach to the solution of this problem. 

## 7.0) Eagle Schematic Update

Update your schematic to include the connections between the pressure sensor module and the nucleo board. Create a prelinary placement and route traces between the components. 

## Scoring 

* Pressure sensor module wired properly and operational [10]
* Pressure sensor register printing function [30]
* Demo of I2C protocol analysis of the WHO_AM_I register [10]
* Elevator Altimeter 
    * Altimeter Code [30]
    * Documentation explaining the functionality of your solution [10]
* Eagle Schmatic and Preliminary Component Routing [10]

*  **TOTAL [100]:**

