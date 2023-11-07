## Finding your model name
The model name should be on the rear of the board. It will be labeled with Mk... then the version. The first number is the model, there is a new model for each large change (usually different component counts or types) then the version which denotes small changes like part numbers or sizes. 

If you are a beta test please reach out to me directly as there may be no label.

## Setting up for adjustment
Before you begin your adjustment, there are a couple things that you should do first. 
1. Remove any obstructions to the measurement points and potentiometers
2. Record your starting values, or reset the resistances to stock.
3. Attach a timing wheel and timing light if that is what you're going to use (HIGHLY RECOMMENED)
4. Understand what each adjustment does, adjusting things randomly can lead to very bad stuff.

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

Stock setting is 4.7uF + 0.47uF for about 5.17uF. Jumping each selector adds whatever value is listed, with 4.7u || 4.7u instead dividing the two when broken, giving 2.35uF instead. 