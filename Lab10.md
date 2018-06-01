## Overview

In this lab, you will be collecting light data with your sensor and sending it wirelessly over the lora network to the server. 

In this lab you will: 
* Utilize the system that you created for lab 9 to collect light data. 
* Collect a light sample each hour for 24 hours. Send the 24 samples 1 time per day. 
* Run your system over a period of 2 days in Luddy 4150 to collect light data on this room. 

## Resources
* [Multitech Dot AT Command Reference](https://www.multitech.com/documents/publications/manuals/s000643.pdf)
* [Nucleo-L432 Pinout](https://os.mbed.com/platforms/ST-Nucleo-L432KC/)
* [TSL2561 Light Sensor mbed Library](https://os.mbed.com/users/kenjiArai/code/TSL2561/)
* [TSL2561 Adafruit Technical Overview](https://www.adafruit.com/product/439?gclid=EAIaIQobChMIuZ30xKi32gIVhYbACh1XTgEHEAAYASAAEgIfnPD_BwE)

## 1.0) Soldering the pins on your light sensor. 

The sensor has 7 pin. You should solder the pins such that the sensor faces up when inserted into the breadboard:) 

## 2.0) Connecting your Light Sensor 

You will be connecting your light sensor module to I2C. This module has a 3V regulator. We will not be connecting or using this pin. You will be powering the board by connecting the 5V pin on the nucleo board to the Vin pin of sensor. 

| TSL2561 Module | Nucleo L432KC Module | 
| :------------: | :------------------: | 
| VIN            | 5V           | 
| GND            | GND          | 
| 3V             | No Connect                | 
| Addr           | GND                | 
| Int            | No Connect             |
| SDA            | PB_7              |
| SCL            | PB_6              |

## 3.0) Light Sensing Application

In this code, you will be utilizing your solution from lab 9 that enabled you to send pressure/temp readings. However, there are two key differences for this week. 
* The only data that will be sent is lux readings from the light sensor (float). 
* You will collect data each hour. However, you will only send the data one time per day.

Below is an example of reading the light sensor using the [TSL2561 Light Sensor mbed Library](https://os.mbed.com/users/kenjiArai/code/TSL2561/). 

```cpp
#include "mbed.h"
#include "TSL2561.h"

Serial pc(SERIAL_TX, SERIAL_RX, 115200);
TSL2561 lightsensor(PB_7,PB_6);
 
int main() {    
    int i=0;
    pc.printf("Alive\n\r");
    while (1) {
        pc.printf("%d %f\n\r",i++,lightsensor.lux());
        wait(1);
    }
}
```

## 4.0) Collect Data 

Collect data for 48 hours in Luddy 4010. This should involve only 2 transmissions of data. One for each 24 hour period. You may break the transmission into multiple xdot "send" commands if necessary. However, "sends" should be minimized ... You can adjust the size of the payload at the expense of range. To adjust the payload size, utilize the **AT+TXDR** command. The default data rate is DR0 (11 bytes per message payload). However, you can increase the payload per message by increasing the DR (for example DR1=53 bytes, DR2=129 bytes, and DR3=242 bytes). You should experiment with each of these data rates to see if packets are able to get through at the higher data rates. 

Graph the data that you collected over the 48 hour period and submit the graph. 

## Scoring 

* **Light Sensor Setup [20]**
* **Transmit light sensor readings taken every hour once per day [80]**
*  **TOTAL [100]:**