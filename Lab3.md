# Analog Filters and Oscilloscope

## Overview

**In this lab, you will:** 

* Create a sine wave generator that you will use as an input to a filter circuit. 
* Utilize an oscilloscope to measure the time varying voltage from your sine wave generator. 

## Preparation

In preparation for lab, please go through the following oscilloscope tutorial:
* [Sparkfun Oscilloscope Tutorial](https://learn.sparkfun.com/tutorials/how-to-use-an-oscilloscope)

## Building a Sine Wave Source

Similar to lab 2, you will be adapting code from the sine wave template project. You will be adding a command to your program from lab 1 and lab 2. This command will have the following specification:

* **SINE** *amplitude* *frequency* 
  * **Amplitude**: peak-peak voltage of the sine wave. It can range from 0.5V-3.00V.
  * **Frequency**: frequency of the sine wave. It can range from
    100-500 Hz with a resolution of 1 Hz.

## Testing a Low Pass Filter

On your breadboard, create a low pass filter that has a cutoff
frequency of 200 Hz using a resistor and a capacitor. The cutoff
frequency if a 1st order low pass filter can be computed using the
following equation:

**fcutoff = 1/(2*pi*R*C)**  

![Frequency plot](drawings/low-pass-frequency-response-curve.jpg)

Use your sine wave command to generate a sine wave of 100 Hz with an
amplitude of 1V. Measure the output voltage of your low pass
filter. Repeat this process stepping the frequency of the sine wave by
10 Hz for each sample. Create a plot of this data. This plot may be
created in any way that you see fit. Use a spreadsheet to plot this
data. Note how close your filter matched the ideal low pass filter.

## Scoring 

The submission deadline is before your lab on Friday. "Publish" your team's "Lab3" program to the CPS-Labs team.

* Lab Report (report.txt) **[Create one report for your team as a file in your Lab1 program]**
  * Results [5]
  * Difficulties [5]
  * How closely did your analysis match your measurements. What were the reasons for the differences? [30]
  * **SUB-TOTAL [40]:**

* Control Program
  * SINE Command [40]
  * **SUB-TOTAL [40]:**

* Resistor Networks
  * Filter Ideal Analysis [10]
  * Filter  Measurements [10]
  * **SUB-TOTAL [20]:**

*  **TOTAL [100]:**


