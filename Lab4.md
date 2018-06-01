# Eagle Schematic

## Overview

**In this lab, you will:** 

* Create an autodesk eagle schematic

## Resources

* [Autodesk Eagle Tutorial Document](documents\tutorial_en.pdf)
* [Autodesk Eagle Manual Document](documents\manual_en.pdf)

## Installation

### Step 1: Create an Account at Autodesk

The full version of Eagle is free for educational use. However, you must first create an account. You will then use this account to authenticate in the Eagle software and unlock the full set of features. 

* [Eagle Account Creation](https://www.autodesk.com/education/free-software/eagle)

### Step 2: Running Eagle on class computers

Eagle is installed on the linux machines within SICE. 

```bash
[bhimebau@batman:~] $ eagle
``` 

### Step 3 (Optional): Installing Eagle on your personal machine

Eagle will run on Windows, OSX, and Linux.  [Eagle Download Page](https://www.autodesk.com/products/eagle/free-download). 

## Assignment Part 1: Complete the Schematic Capture Tutorial 
Follow the tutorial posted here: 

* [Tutorial Video](https://www.youtube.com/watch?v=Jo61sGGtlKg)

You should create the 555 based timer circuit. Additionally, you should place an A (8.5"x11) sized frame on the sheet. Review the autodesk eagle tutorial or eagle manual to figure out how to add a frame.

## Assignment Part 2: Create a library for your parts

### Step 1: 
One of the important workflows in PCB development is relate to to component creation.  Follow the following tutorial to learn how to create a pcb component: [Component Creation Tutorial](https://www.youtube.com/watch?v=59uyjLsk6iw). 

### Step 2: 
In our development, we are going to be using the following assembly: [Sparkfun ADXL362 Breakout Board](https://www.sparkfun.com/products/11446). This type of breakout converts a surface mount chip into a 0.1" spaced (same as breadboard) thru-hole pins. We are going to utilize this assembly by plugging the assembly into our PCB. In this section, you need to create a schematic symbol for the entire assembly. 

The eagle design files for this assembly are located at the following [github site](https://github.com/sparkfun/ADXL362_Breakout/tree/v01). Note that we want to abstract this entire assembly into a single schematic component. It is just helpful to use the schematic of the assembly to ensure that the pins on your new symbol are correct. 

Create a library component for the ADXL_Breakout board. Note that this is note the same as a schematic symbol for the ADXL362 chip. You should add this to a library named **cps-labs.lbr**. 

## Scoring 

The submission deadline is before your lab on Friday. Add your eagle schematic file and cps-labs.lbr file to a folder named Lab4 in your CPS-Labs team.

* 555 Timer Schematic [50]
* **SUB-TOTAL [50]:**

* ADXL362 Breakout Component in the cps-labs.lbr file[50]
* **SUB-TOTAL [50]:**

*  **TOTAL [100]:**



