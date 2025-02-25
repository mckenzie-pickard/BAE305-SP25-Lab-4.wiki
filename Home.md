Welcome to the BAE305-SP25-Lab-4 wiki!

# Lab Report for Lab 4 of BAE305 Spring 2025

# Lab 4: Go Big - Operational Amplifiers
* By McKenzie Pickard and Philip Caldbeck
* 24 February 2025

# Summary

The goal of the lab was to explore the functionality and limitations of operational amplifiers (op amps) by building and analyzing different amplifier and signal conditioning circuits. The lab focused on using the LM741 op amp to build inverting amps, voltage followers, and integration and differentiation circuits, assessing their performance characteristics using the lab equipment. Throughout the exercises, circuits with different gain levels were constructed and tested using various lab equipment such as an oscilloscope, function generator, and a Digital Multimeter. 

In order to compare the theoretical and experimental results, we had to measure the gain and frequency responses. Based on the outcomes, they helped us get a better understanding of how different circuits modify the operation and practical constraints of an Op Amp and the performance limitations of the devices through the output voltage and frequency response behavior. 

In the lab, we got through the first three circuits, only completing part 1. Unfortunately, we did not have enough time to investigate the characteristics of the circuits of Part 2.

## Materials
* Resistors (1 kΩ, 4.7 kΩ, 8.2 kΩ, 22 kΩ, two 68 kΩ, 220 kΩ, 330 kΩ, 1.5 MΩ)
* Capacitors (1nF and 100 nF)
* An LM741 Op Amp
* A 10 kΩ trimmer potentiometer
* Breadboard
* Two DC Power Supplies

# Assembly Procedure
* Before building the circuit shown in Figure 1, measure the resistor and capacitor values needed in the lab (Table 1).

Figure 1. Inverting op amp circuit

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab-4/blob/main/IMG_3578.jpg?raw=true" width="500" height="340">

* Build the circuit as shown in Figure 1. 
* When placing the amplifier, make sure that the semicircle on the top is facing upwards. When reading it, the pins are read 1-4 from the top left pin to the bottom left pin, and then the pins 5-8 are read from the bottom right to the top right pin. 
* When attaching the two DC power supplies, make sure that one of the power supplies uses +15V and ground while the other power supply utilizes the -15V and ground.
* Collect data points for the Vi vs Vo graph using at least 9 Vi values as the independent variable (Table 2). The Vi values should cover the full range from negative to positive saturation. 
* Create a graph using the data points as scatter points around a line for the expected gain (Figure 4). 

Figure 2. Moderate gain inverting op amp circuit

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab-4/blob/main/IMG_3582.jpg?raw=true" width="500" height="325">

* To build the next circuit (Figure 2), take out the potentiometer and replace the 68 kΩ resistor that's in series with the amplifier with 8.2 kΩ. Replace the other 68 kΩ resistor that's parallel with the amplifier with 330 kΩ.
* Set up the FG to 100 mV and 2 kHz and connect it to the Vi. Use the oscilloscope to plot Vi in channel 1 and Vo in channel 2. 
* Calculate the gain of the circuit (Table 3).  

Figure 3. High-gain inverting op amp circuit

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab-4/blob/main/IMG_3580.jpg?raw=true" width="500" height="340">

* Build Figure 3. When building, just replace the 8.2 kΩ and 330 kΩ resistors with 1kΩ and 1.5 MΩ resistors, respectively. 
* Set the FG to 10 mV and 2 kHz and connect it to the Vi. Use the oscilloscope to plot Vi in channel 1 and Vo in channel 2. 
* Calculate the gain of the circuit and record the data (Table 3).


## Test Equipment
* Digital Multimeter 
* Function Generator 
* Oscilloscope

## Test Procedures
### Part 1-Limits of Op Amps
* Use the DMM to measure the actual values for the resistors and capacitors. 
* Before turning on the DC Power supplies, make sure the circuits are built correctly. If built incorrectly, you could potentially short-circuit or burn out the amplifier. In Figure 1, when measuring the output voltage (Vo), if you are getting the same value for the input and output, then you need to replace the operational amplifier with a new one as you might have burned it out. 
* Connect the voltage divider to the power supplies and adjust the potentiometer to change the input voltage (Vi).
* The potentiometer will need to be adjusted with a small screwdriver.
* Figure 2, when using the oscilloscope, you might need to change the values on the function generator to see the sine waves properly. When you stabilize both Vo and Vi waves, then you can measure for gain = Vo/Vi. 


# Results

Table 1. Resistor and Capacitor Values
| Type of Resistors and Capacitors | Assumed Values | Measured Values | 
| :--: | :--: | :--: |
| Brown, Black, Red, Gold | 1 kΩ | 0.984 kΩ |
| Yellow, Purple, Red, Gold | 4.7 kΩ | 4.634 kΩ |
| Gray, Red, Red, Gold | 8.2 kΩ | 8.17 kΩ |
| Blue, Gray, Orange, Gold | 68 kΩ | 66.7 kΩ |
| Blue, Gray, Orange, Gold | 68 kΩ | 67 kΩ | 
| Brown, Green, Yellow, Gold | 150 kΩ | 147.8 kΩ |
| Red, Purple, Yellow, Gold | 270 kΩ | 268 kΩ | 
| Orange, Orange, Yellow, Gold | 330 kΩ | 328.6 kΩ |
| Brown, Green, Green, Gold | 1.5 MΩ | 1.508 MΩ |
| 22J | 1 nF | 1 nF |
| 102 KCL | 100 nF | 101 nF |

Figure 4. Actual and Expected Gain for the Inverting Op Amp Circuit

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab-4/blob/main/Gain%20vs%20Input%20Voltage.png" width="500" height="340">

Table 2. Values for the graph in Figure 4

|Vi (V) | Vo (V) | Actual Gain | Expected Gain |
|:--:|:--:|:--:|:--:|
| -15 | 14.25 |-1.0526|-0.9895| 
| -14 | 14.07|-0.9950|-0.9895|
|-12|12.05|-0.9959|-0.9895|
|-5|5.047|-0.9907|-0.9895|
| 0 | 0 |N/A|-0.9895|
| 5 | -5.025 |-0.9950|-0.9895|
| 12 | -12.02 |-0.9983|-0.9895|
| 14 | -13.64 |-1.0264|-0.9895|
| 15 | -13.64 |-1.0997|-0.9895|
* _In the above table, the value listed as N/A corresponds to the undefined case of dividing by zero._

Table 3. Gains in the Moderate and High Gain Op Amp Circuit
| Circuit Type | Gain | 
|:--:|:--:|
| Moderate Gain | 40 |
| High Gain | 1490 | 

# Discussion
## Part 1-Limits of Op Amps
### Discussion Question A: Compare the performance of each amplifier circuit to its expected theoretical performance with
regard to gain.

All values for the following calculations are taken from Table 1 and Table 3:

Both the moderate gain and the high gain circuits were assembled in the format of a typical inverting amplifier circuit. Therefore, we can use the general equation to determine the gain by simply extracting the ratio of the resistors as the factor by which the input voltage is multiplied. This yields the following:

Gain = R2/R1 = Vout/Vin

For the moderate gain circuit, the values of R2 and R1 (when measured with the Fluke DMM) were 328.6kΩ and 8.17kΩ, respectively. This yields a theoretical gain of 40.22. When we compare that to the voltage values measured by the oscilloscope, we get a similar result. The input and output voltage peaks measured by the oscilloscope were 2V and 0.05V respectively. This yields a gain of 40, which is within about 0.5% of the theoretical gain.

Furthermore, when we calculate the theoretical gain of the high gain op amp circuit, using the same procedure from above with R2 = 1.508MΩ and R1 = 0.984kΩ, we get a gain of 1524.29. However, when we measured the input voltage (9.9mV) and output voltage (14.8V) from the oscilloscope, we got an actual gain of approximately 1490. This is within about 2.25% of the theoretical gain.

### Discussion Question B: Comment on the limits of op-amp circuits with respect to maximum output voltage.
As we can see from the above calculations, our output voltage is very much limited by the applied voltage across the power supply rails of the op amp. In our case, this was ±15V. We can see that while the theoretical gain for the high gain op amp circuit was 1524.29, yielding a theoretical output voltage of approximately 15.1V, our actual measured output voltage was only 14.8V.

This clearly illustrates the limits of op amps and how exceeding their saturation range essentially cuts the theoretical voltage back to at or within the closest voltage applied to the power rails (in this case approximately +15V).

### Discussion Question C: Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?

No, as shown in the graph in Figure 4, or as seen by examination of the data points found in Table 2, the LM741 was not symmetric for the positive and negative performance. If we compare the magnitudes of a gain for voltages of the same magnitude (for example, we compare the gain for ±15V), we see that the positive performance had a gain of approximately 4.47% more than the negative performance (1.0997 vs 1.0526 respectively).

# Conclusion
In this lab, we gain exposure to the key operating characteristics of operational amplifiers (op amps). We specifically examined the LM741, an extremely commmon and reliable op amp that has been in use for decades. In the lab, we tested the performance of low, moderate, and high gain configurations and created performance graphs that allowed us to visualize the behavior of the op amps across a range of applied voltages.

Key takeaways from the lab include the following:

* Theoretical vs. Experimental Gain: The actual performance of the op amps was very close to the expected performance, which highlights the reliability of op amps in practical circuits. Our calculations revealed the actual to expected performance to be within a couple of percent difference, as shown in the discussion section above. We can use these newly understood tools with confidence as we begin to build the circuits in our class's semester-long project.

* Output Voltage Limits: As seen in the discussion and analysis of our lab data, we were able to show that the maximum magnitude of voltage output is limited to the magnitude of the voltage across the power rails of the LM741 op amp. In our case, this was ±15V. Even though our theoretical calculations for the gain, which are based on the recorded values of the resistors used, would theoretically allow for an output voltage magnitude higher than 15V, we saw that this value was "cut-off" and limited to the approximately 15V level (we measured about 14.8V).

* Performance Symmetry: Another interesting and useful takeaway was the lack of symmetry that the LM741 provided when the applied voltage varied from positive 15V to negative 15V. This highlights another limitation of op amps in practical circuits. There was a noticeable deviation from the "symmetrical" values, which would be important for the functionality of the overall circuit system. Although our deviation was only about 4.47%, it would be interesting to see how this deviation might change if we increased the voltage range to ±30V or even more (assuming the LM741 could handle such voltage levels).

In summary, this lab provided practical insights into the real and theoretical characteristics of op amps. These principles are very important to use these tools effectively in practical circuits and signal processing applications. The key takeways from this lab will certainly prove useful as we begin the process of designing and building our circuits in the projects we take on during this course's project.

Unfortunately, we were unable to complete the second part of this lab. Therefore, we only included the assembly procedure for what we accomplished so that anyone can replicate and verify our results. With more time, we would have liked to complete this second part and see if the principles taken from Part 1 applied in the op amp configurations found in Part 2.
