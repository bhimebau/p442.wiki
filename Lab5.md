## Overview

**In this lab, you will:** 
* Create library components for the following devices: 
    * Nucleo-L432KC
    * MPL3115A2 Pressure Sensor Breakout Board
    * Light Sensor 
    * Lipo Battery Charger
    * LORA Radio Module 
* Create an initial schematic with your components 
* Create a board outline from the mechanical module of the enclosure.
* Create an initial placement on the board of your components.  

## Resources

* Nucleo
  * [Nucleo-L432KC Mechanical Drawings](http://www.st.com/content/ccc/resource/technical/document/user_manual/e3/0e/88/05/e8/74/43/a0/DM00231744.pdf/files/DM00231744.pdf/jcr:content/translations/en.DM00231744.pdf)
  * [Nucleo-L432KC Mbed Pins](https://os.mbed.com/platforms/ST-Nucleo-L432KC/)
* Pressure Sensor
  * [Pressure Sensor Breakout Board](MPL3115A2 Altitude Breakout Board)
* Light Sensor
  * [Taos TSL237](http://ams.com/eng/content/download/250250/975933/142302)
* Lipo Charger
  * [Sparkfun Adjustable LiPo Charger](https://www.sparkfun.com/products/14380)
* LORA Radio
  * [Multitech MTDOT-xxx-X1P-SMA Mechanical Drawings - pg 12](http://www.multitech.com/documents/publications/manuals/s000612.pdf)
* Mechanical Enclosure
  * [Polycase Water Tight enclosure](https://www.polycase.com/wc-34)
* [Autodesk Eagle Manual Document](documents\manual_en.pdf)


## 1.0) Eagle Component Creation

Create eagle library components for the following devices: 
  * Nucleo-L432KC
  * MPL3115A2 Pressure Sensor Breakout Board
  * Light Sensor 
  * Lipo Battery Charger
  * LORA Radio Module 

The components should be added the cps-labs.lbr that was created in the last lab.

## 2.0) Eagle Schematic

* Create an eagle schematic called **cpsmon**. 
* Add one of all of the components from the cps-labs.lbr file to your schematic. Over the next few weeks, we will work on designing the interconnects between these parts. For now, it is sufficient that we could connect them if we so desired. 

## 3.0) Creating a circuit board outline from the mechanical enclosure model 

In this step you will be creating a board outline from a mechanical model of the water tight enclosure that we will be using. 

* Download the model for the Polycase WC-34 enclosure from the reference above. 
* Set up your Fusion 360 account to work with Eagle: [Autodesk Note](https://www.autodesk.com/products/eagle/blog/fusion-360-integration-eagle/)
* Create a board outline that fits the enclosure and import this drawing in Eagle. 

## 4.0) Place Components

* Create an initial placement of components on the board. 
* This placement will change over time but an initial fit check is an important first step. 

## Scoring 

The submission deadline is before your lab on Friday. Zip your eagle and fusion files and submit them to canvas. 

* Eagle Components
  * Nucleo-L432KC [20]
  * LORA Radio Module [20]
  * MPL3115A2 Pressure Sensor Breakout Board [10]
  * Light Sensor [10]
  * Lipo Battery Charger [10]
* **SUB-TOTAL [70]:**

* Eagle Schematic
  * Schematic with all above library parts included [10]
* **SUB-TOTAL [10]:**

* Board Outline
  * Create a board outline from the Fusion 360 mechanical model for the enclosure [10]
* **SUB-TOTAL [10]:**

* Place Components
  * Board file with the components placed [10]
* **SUB-TOTAL [10]:**

*  **TOTAL [100]:**