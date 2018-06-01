## Overview

In this lab, you will be collecting temperature data using your STM32 and then sending that data wirelessly over the lora network to the server. 

In this lab you will: 
* Utilize AT commands from the STM32 to control the xDot modem.
* Collect temperature and pressure data each hour for a day.
* Send the hourly data over lora to the MQTT server on pivot.iuiot.org.
* Utilize a python script running on silo to collect your hourly readings and store them to a file.
* Run your system over a period of 3 days in Luddy 4150 to collect data on the air pressure in this room. 

## Resources
* [Multitech Dot AT Command Reference](https://www.multitech.com/documents/publications/manuals/s000643.pdf)
* [xDot Developer's Guide](https://www.multitech.com/documents/publications/manuals/s000645.pdf)
* [Nucleo-L432 Pinout](https://os.mbed.com/platforms/ST-Nucleo-L432KC/)

## 1.0) Soldering Pins to your xDot

The xDot Developer's Kit does not come with pins to connect the xDot radio module to external electronics. In this section, you will be soldering pins onto your module. The following is relevant information regardings soldering pins onto the device. 

* **When complete, the radio module should face up and the pins will face down.**

* **Utilize a breadboard and pin jig to insure that the pins end up being an even multiple of 0.1" apart and vertical. This will make it possible to plug this board into a larger circuit board (such as your board:)**

* **Solder one pin on a connector, get the connector to the correct position on the xDot, and then solder the remaining pins.**

![xDot Pin Installation](images/xdot_pins.jpg)


## 2.0) USB Power for the xDot Developer's Kit 

There is an issue with the xDot Developer's Kit that requires 5V to be applied to the board. If 5V is not applied through the USB connector, the xDot will be held in reset preventing it from accepting any commands. 

To avoid this issue when the xDot is not directly connected to a USB port, power will be applied to the 5V pin on the USB connector. To accomplish this, a pin must be soldered to the USB connector that will allow a connection to be made to the 5V pin on the Nucleo board. 

![xDot 5V](images/xdot_5v_pin.jpg)
![usb power pin](images/usb_power.JPG)

**Note how the blue wire is soldered directly to the 5V pin on the USB connector.**

## 3.0) Disable MBED portion of the xDot Developer's Kit 

The xDot Developer's kit board can be operated in two modes. The board can only be in one of the modes at a time.

* Normal mbed/usb powered mode: This is what was used in the python/lora lab. 
* Externally powered xdot module mode: In this mode, the mbed related electronics are made inert. We will utilize this mode to allow the STM32L432 board to control the radio module.

To enable **externally powered mode**, remove jumper JP30 and connect it to JP5. Note that these jumpers are adjacent to the radio module. If you would like to go back to using the Developer's kit as was done in Lab 8, you will need to reverse this process. 

![xdot board view](images/xdot_views.jpg)

## 4.0) Connecting the xDot to the Nucleo 

Because the xDot Developer's Kit is designed to be used in both the mbed and isolated modes, powering the xDot correctly is critical. Most of the connections will be made on the pins that you soldered. There is one exception to these pins. **The 3V pin from the STM32 will be connected to pin 2 of jumper JP30 that you removed in Step 2 above.**  This is the pin in JP30 that is closest to the pins that you just soldered. 

![jp30_power](images/jp30_power.jpg)

Below is a complete listing of the 5 conenctions between the xDot board and the Nucleo board: 

| xDot | Nucleo L432KC Module | 
| :------------: | :------------------: | 
| USB Connector 5V |5V| 
| Pin 2 of Jumper J30 | 3V | 
| P2             | GND                  | 
| P11 | PA_9 | 
| P10 | PA_10 | 

![xdot_marked](images/xdot_marked.jpg)
![all of the wires installed](images/all_wires.JPG)

## 5.0) STM32 Terminal Pass-Thru

With the above wiring in place. The xDot is now connected to UART 1 on the nucleo board. The nucleo is connected to the workstation through UART2 on the nucleo (SERIAL_TX/SERIAL_RX). 

![Serial Blocks](images/serial_blocks.jpg)

To test the connections, an application for the nucleo can be developed that forwards characters received from the workstation on to the xDot. Similarly, characters from the xDot can be forwarded on to the workstation. This will allow AT commands to be typed on the console as was done when the xDot was connected directly to the workstation. 

This type of forwarding is called a **pass-thru**. The following is an example implemention. You should implement this on your nucleo to confirm that you can indeed type AT commands and get reasonable responses from the xDot. 

```cpp
#include "mbed.h"
Serial pc(SERIAL_TX, SERIAL_RX, 115200);
Serial device(PA_9, PA_10, 115200);  // tx, rx

DigitalOut myled(LED1);
 
int main() {    
    while(1) {
        if(pc.readable()) {
            device.putc(pc.getc());
            myled = !myled;
        }
        if(device.readable()) {
            pc.putc(device.getc());
            myled = !myled;
        }
    }
}
```

## 6.0) AT Commands

It will likely be easier to complete the remaining parts of this lab if you are able to process AT commands on the nucleo. You may want to use the following code for reference - [AT Parser](https://os.mbed.com/teams/components/code/ATParser/rev/91515b168c70/). I have not used this library so I cannot speak for it's correctness ... 

## 7.0) Transmit pressure/temperature readings based on console key. 

Create a python script and nucleo application to do the following: 

* Nucleo Waits for an 's' character on the console serial input.
* When an 's' is received by the nucleo from your python script, nucleo reads the pressure and temperature from the I2C pressure sensor.
* Nucleo causes the xDot to send the pressure and temperature to MQTT server on **pivot.iuiot**.
* Read and print pressure and temperature from the python script. 

## 8.0) Transmit pressure/temperature reading once per hour. 

Modify your software system from section 7 to take data once per hour. You will be running your system in the **4150 lab** to measure the pressure and temperature in this lab over to the course of 48 hours. 

The python script from section 7 should **not** send an 's' to cause a measurement to be taken. The nucleo should delay for one hour, take the data, and then send it. The python script should only be used to harvest the data from **pivot.iuiot.org**. Once the data is received, the python script should write it to a file. 

Because of the long running times of this program, you will need to run your python script on silo in a detached screen session. Rather than connecting to a serial port, screen will be used to get a shell prompt from within a shell prompt (yes - screen is a rather versatile tool:). 

```bash 
[bhimebau@silo:~] $ screen
```

You should immediately get a new bash prompt. You are now running in a screen session where you can start your long running program. 

```bash
[bhimebau@silo:~] $ python my_long_running_program.py 
```

Once you have started your program. Type **ctrl-a d** to detach from this session. This will allow you to close your ssh session with silo and leave your program running. As long as silo does not get rebooted (which is rare), your program will run indefinitely. 

To reattach to the screen session that was detached, you should do the following: 

```bash
[bhimebau@silo:~] $ screen -r 
There are several suitable screens on:
        19500.pts-224.silo      (Detached)
        139331.pts-241.silo     (Detached)
Type "screen [-d] -r [pid.]tty.host" to resume one of them.

```

This will give your the particular tty to connect to resume your connection (this allows you to select one from many that you may have detached). Note that I had two detached terminals when I was developing this lab. 

**While this general approach will theoretically work on any linux machine, you should not use it on machines other than silo at SICE. The reason is that your linux home directory is mounted using NFSv4 on SICE linux workstations. NFSv4 requires a security certificate that expires after about 24 hours. When the certificate expires, your application will lose the ability to read or write to your home directory. Silo is unique in that the mounting of your home directory uses NFSv3 and does not require a certificate.**

Once you have collected 48 hours of data, graph the data using a tool of your choosing. Include this graph with your code. 

## Scoring 

* **xDot Hardware Modifications [20]**
* **Transmit pressure/temperature readings based on console key [30]**
* **Transmit pressure/temperature reading once per hour [50]**
*  **TOTAL [100]:**