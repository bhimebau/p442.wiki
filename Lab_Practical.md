# Lab Practical

## 1. Overview

You will be making the following measurements using the multimeter and the oscilloscope. 

* Voltage and Current Measurements
    * Measure the voltages in a resistor divider. 
    * Measure the current in a resistor divider. 
* Analog Waveform
    * Trigger when the wavform crosses 1V (rising edge)
    * Measure the period
    * Measure the amplitude
* I2C
    * Trigger on the start of a waveform
    * Locate a specific value in the waveform 
* SPI
    * Trigger on the start of a waveform
    * Locate a specific value in the waveform

## 2. Setup 

The hardware and software that you will be measuring will be provided. However, you are encouraged to load this code on your board. It uses the pin setup from previous labs. 

### Code 

The software that will be used for the exam is located in the following [repository](https://os.mbed.com/users/bhimebau/code/lab_practical/). 

### Hardware

The first set of measurements will be made with the multimeter. Two resistors (R1 and R2) will be provided. You will be using the multimeter to measure:
* Resistance of R1 and R2
* Voltage at the center of the voltage divider. 
* Current through the divider. 

The other measurements will be made with the oscilloscope, STM32, and sensors. The connections from the devices to the STM32 are below. This is the pin chart for the [STM32L432](https://os.mbed.com/platforms/ST-Nucleo-L432KC/)
The pin setup for the devices is as follows: 

#### Sine Waveform Out


| Nucleo L432KC Module | Oscilloscope Connection | 
| :----------: | :------------------:    | 
| PA_4         | Analog Input 1 (yellow) | 

#### Accelerometer Sensor Connections

| ADXL362 Module | Nucleo L432KC Module | Oscilloscope Connection | 
| :------------: | :------------------: | :------------------:    | 
| SCK            | PA_1                 | D0                      |
| CS             | PA_0                 | D1                      |
| MOSI           | PA_7                 | D2                      | 
| MISO           | PA_6                 | D3                      |

#### Light Sensor Connections

| TSL2561 Module | Nucleo L432KC Module |  Oscilloscope Connection | 
| :------------: | :------------------: |  :------------------:    | 
| SDA            | PB_7                 |  D4                      |
| SCL            | PB_6                 |  D5                      |  

## 3. Measurements/Grading 

* Multimeter
    * **(10 pts)** Measure the actual resistance of R1 (1K nominal) and R2 (100K nominal)
    * **(10 pts)** Connect the resistors in a voltage divider (3v3->R1->R2->GND) and measure the voltage at the center of the divider. 
    * **(10 pts)** Measure the current through the resistor divider 

* Oscilloscope
    * **(10 pts)** Trigger on a positive edge from the the analog out pin (PA_4). Set the trigger level at 1V
    * **(10 pts)** Measure the period of the waveform. You may need to stop the scope and count the divisions to make this measurement. 
    * **(10 pts)** Measure the peak-to-peak amplitude of the waveform. You may need to stop the scope and count the divisions to make this measurement. 
    * **(20 pts)** Trigger on the falling edge of the CS pin to display the SPI communication between the accelerometer and the STM32. 
    * **(20 pts)** Trigger on the **data 0xAD** that occurs periodically on the **MISO** line from the accelerometer.  
