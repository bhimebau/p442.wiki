## Overview

Power is typically a key design constrain of battery operated systems.

In this lab you will: 
* Measure the power consumed by each module in the system. 
* Develop a strategy to minimize the power consumed which still making the daily light measurements specified in lab 10.  

## Resources
* [Multitech Dot AT Command Reference](https://www.multitech.com/documents/publications/manuals/s000643.pdf)
* [Nucleo-L432 Pinout](https://os.mbed.com/platforms/ST-Nucleo-L432KC/)
* [Low Power Ticker](https://os.mbed.com/docs/v5.8/reference/lowpowerticker.html)

## 1.0) Computing the expected battery run time 

The battery that you have been provided is a [350mA/hr lipo battery](https://cdn-shop.adafruit.com/product-files/2750/LP552035_350MAH_3.7V_20150906.pdf). Note the specifications for high and low temperature operation (capacity is reduced). Compute the daily average power budget for the system to last 6 months between charge cycles. 

## 2.0) Measuring System Current

Utilize a multimeter to get a baseline measurement of current for the system. 

* Measure the entire system current
* Measure each module and confirm that the sum of the components is equal to the full system current. 

## 3.0) Processor Sleep Mode 

Utilize the [mbed low power ticker](https://os.mbed.com/docs/v5.8/reference/lowpowerticker.html) and sleep(). 

## 4.0) Lora Module

Utilize the low power mode and wakeup pin on the lora module to reduce the power consumption of this module. 

## 5.0) Reduce sensors down to only the light sensor 

Put the light sensor into low power mode and measure the power consumption. 

## 6.0) Estimated Run Time 

Compute the actual estimated run time nominally, at hot temperatures, and at cold temperatures. Compute the difference between your system with and without power management. 

## 7.0 Report

Create a report that documents the power performance of your system. If you system does not meet the 6 month requirement, discuss potential approaches to enable your system to meet the power targets.  

## Scoring 

* ** Report [100]:** Your report will contain all of your current measurements and analysis. 
*  **TOTAL [100]:**