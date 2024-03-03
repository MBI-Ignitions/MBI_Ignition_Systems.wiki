# Motorized Bike Ignition System Theory
I am writing this using most of my knowledge of the electrical system of a motorized bike. I am hoping this will help shed some light on the tuning aspects of the MBI Analog CDIs.

## The Magneto
![Magneto Image](https://motorbicycling.com/attachments/img_20130729_125824-jpg.61713/)
The magneto on our bikes is a single winding stator with a dual pole rotor, having a positive and negative end. This generates (without a load) a positive and negative pulse in an inverse sine wave. 

Here is a screenshot of that waveform when it is disconnected from a CDI:
![Scope Screenshot from Magneto](https://github.com/MBI-Ignitions/MBI_Ignition_Systems/blob/main/Wiki/Images/DS1Z_QuickPrint1%20(1).png)

The magneto is a variable voltage device, it increases voltage as rpm increases, due to the speed it is "cutting". This is dictated by Faraday's laws of induction, and it used to our advantage as it allows both variable spark timing and increase spark power at high rpms. 

![Real Capture](https://github.com/MBI-Ignitions/MBI_Ignition_Systems/blob/main/Wiki/Images/20240126_165215.png)

The CDI uses the positive and negative pulses from the magneto for two different purposes. The positive pulse is used solely to charge the main capacitor for spark ignition. The negative pulse is solely used for timing. When the CDI is connected, the positive pulse appears "capped" and the negative pulse appears "snubbed". We will talk about this later. 

## The CDI
To help explain how the CDI works I will be using LTspice. 

To make it easier to understand, we will be splitting the CDI into two parts: The charging section and the timing section.

### The Charging Section
![CDI No Timing](https://github.com/MBI-Ignitions/MBI_Ignition_Systems/blob/main/Wiki/Images/CDINoTiming.PNG)

The charging sections only job is to take the positive pulses and apply them to the charge capacitor using a half bridge rectifier, which is effectively just some diodes. They act as a one way valve to only allow electricity to flow into the capacitor, but not out. 

The SCR, labelled C106D here, acts as a diode when no voltage or a negative voltage below it's threshold is applied to the gate. When a sufficient charge is applied to the gate, the SCR becomes open and discharges all the voltage until the current goes below the threshold and it latches again. An SCR will discharge completely before it latches, and will do so without any other input. 

The capacitor also had a diode on the opposite side. This helps it to more quickly charge directly through ground instead of through the coil. This aids in performance, although is technically not needed. 

That's it for the charging section! It's very simple and lends to a robust design. 

### The Timing Section
The timing section is where all of the complexity lives. It takes the negative voltage through the diodes, through the resistors, then into the capacitor bank that is used for timing. 

![Current path](https://github.com/MBI-Ignitions/MBI_Ignition_Systems/blob/main/Wiki/Images/CDITimingPath.PNG)

The resistors and capacitors have a time constant that plays into when the curve peaks. This can be calculated with just t=RC. The complication lies in that the voltage is constantly changing with RPM, and the voltage of this capacitor bank is found with v(t)=V0 * e^(-t/RC). V0 is our peak charge voltage, determined by the peak negative voltage, resistance of the magneto, resistance into our charge bank, etc. 

**The hard part is what values change which part of the curve, which is why there needs to be understanding of the theory.**

When the RPM is greater than the time constant, the timing curve begins to advance. This is because the capacitor cannot discharge completely. We can change this by changing the resistor or capacitor in the timing network to change the time constant, the resistor that feeds into this network, or the pulldown resistor which will change the peak voltage. 

Tuning one value **WILL EFFECT THE OTHERS**, this can be akin to tuning a carburetor where changing the pilot jet _will change more_ than the idle circuit. 

## Basics Of Tuning
Since ALL CDIs use a combination of the same components with different values, we can relate them to each other in the same way. I will add specifics of tuning for each model to their respective tuning section of this wiki.

For ease of explanation, I've cut down on the schematic down to the core resistance and capacitance values: 

![CDI simplified](https://github.com/MBI-Ignitions/MBI_Ignition_Systems/blob/main/Wiki/Images/CDITiming.PNG)

So let's now talk about each component and what it does.

R1, mentioned before as the "pulldown resistor" creates a voltage divider for our timing network. This changes the entire timing curve, so it is similar to setting base timing. The key difference is that _the peak voltage also changes_, so it can mess with our timing **nonlinearly**. This will need to be tested further, but you can see this on Jaguar's graphs where they taper towards each other at higher rpm. 

R2 influences the peak charge voltage as seen drawn above in conjunction with R5 so it would ideally effect both the trigger voltage threshold at the timing capacitors and the peak charge voltage. 

R4 influences the current and thus the voltage to the gate of the SCR. Reducing it's value will advance the ignition timing since the SCR will trigger soon since the voltage will hit its threshold soon from the capacitor bank. 

R5 influences peak charge voltage mostly, and effects where the "peak" timing location will be along with the capacitance value as well as the value of R6.

R6 influences the amount of time it takes for the capacitor to drain, which will effect the peak ignition timing, as well as the entire curve. This should be changed to "fine tune" after changing the capacitor value

C2, influences the speed at which the ignition retards as the RPM increases, and can be seen in Jaguars graphs where he changes capacitance. More capacitance steepens the curve as it can hold more charge and thus wait longer until firing the spark.

Hopefully this will get you started on understanding how to tune. It is not easy, but it can be done I promise!