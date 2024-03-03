## Finding your model name
The model name should be on the rear of the board. It will be labeled with Mk... then the version. The first number is the model, there is a new model for each large change (usually different component counts or types) then the version which denotes small changes like part numbers or sizes. 

If you are a beta test please reach out to me directly as there may be no label.

## Setting up for adjustment
Before you begin your adjustment, there are a couple things that you should do first. 
1. Read the theory page to understand how to tune properly
2. Remove any obstructions to the measurement points and potentiometers
3. Record your starting values, or reset the resistances to stock.
4. Attach a timing wheel and timing light if that is what you're going to use (HIGHLY RECOMMENED)
5. Understand what each adjustment does, adjusting things randomly can lead to very bad stuff.

## Making adjustments
Find the model and version you have on this wiki page, then follow the instructions for adjustments.

### Mk2.2M
There are 4 adjustment potentiometers. From left to right they are RV1, RV3, RV4, RV5. These are also labeled on the bottom of the PCB.

<img width="517" alt="AdjustmentGuide" src="https://github.com/MBI-Ignitions/MBI_Ignition_Systems/assets/150179052/00777da5-4b34-47b9-9bcf-40d53d15a727">

There are 3 test points on the right. They correspond to the first 3 potentiometers. You will need a multimeter to measure them, flip the probes both ways and take the higher of the two resistances. The final potentiometer will need to be measured from the bottom of the board from the two leads that are closest to the edge. 

The stock resistances are as follows: RV1 - 16 Ohms, RV3 - 760 Ohms, RV4 - 390 Ohms, RV5 - 33 Ohms.

RV1, 3, and 4 increase resistance when turned clockwise and decrease when turned counterclockwise. RV5 is the opposite. 

There is also a bank of selectable capacitors. They are selected using solder jumpers on the back: 

![image](https://github.com/MBI-Ignitions/MBI_Ignition_Systems/assets/150179052/c7382dac-8168-40ab-b201-cb9fe95f12e4)

Stock setting is 4.7uF + 0.47uF for about 5.17uF. Jumping each selector adds whatever value is listed, with 4.7u || 4.7u instead dividing the two when connected, giving 2.35uF instead. 

## Schematic

![image](https://github.com/MBI-Ignitions/MBI_Ignition_Systems/assets/89292508/77509bd5-cb1e-4595-8fc9-e3b14d12806c)

To tune the CDI correctly, there is a certain series of steps you will need to do:
1. Take a measurement of each timing advance/retard at 1000 RPM increments. This will give you a baseline to work off of. 
2. Begin by adjusting RV1, this will adjust your overall curve and most importantly the peak. Adjust it until the timing light reads the peak timing you want. It will follow work similar to the image below: 

![jumpersA1](https://github.com/MBI-Ignitions/MBI_Ignition_Systems/assets/150179052/e6d560e5-b920-4165-b359-24e45b080fad)


3. After getting the peak advance you want, begin adding or removing capacitance from the jumpers on the back. Stop the engine before adjusting. Adding more capacitance will make the timing drop faster, like the picture below: 

![jumpersB3](https://github.com/MBI-Ignitions/MBI_Ignition_Systems/assets/150179052/38328bed-d6ad-4854-8e3b-a63da717acbe)

4. The last three potentiometers, RV3, RV4, and RV5 are currently unknown. RV3 effects the charging of the capacitor bank, and theoretically will change how the tail end of the curve behaves. RV4 is the part of a voltage divider that connects to the SCR's gate. RV5 is the drain to this divider from the capacitor bank. 

Please use caution when changing these values and always double check for high temps or knocking!!

## Sharing Data
Since this is a community project, we'd love to add data you've collected! 
To submit we need a couple of things:
* Basic Engine Description
* Base Timing on Magnet
* Potentiometer Values
* Capacitor Bank Values

For a more complete description if you are willing we would also like:

* Carb size and intake type (Reed, Piston Port, Case Reed, etc)
* Head Squish and Volume
* Piston Type
* Crank Type and Length
* Magnet Type
* Stator Type
* Exhaust Type
* Expected Power Band RPM Range
* Peak RPM

Please Email your data to MBIIgnitions@protonmail.com