Welcome to the BAE305-SP25-Lab-4 wiki!

# Lab Report for Lab 4 of BAE305 Spring 2025

# Lab 4: Go Big - Operational Amplifiers
* By McKenzie Pickard and Philip Caldbeck
* 24 February 2025

# Summary

The goal of the lab was to explore the functionality and limitations of operational amplifiers (op amps) by building and analyzing different amplifier and signal conditioning circuits. The lab focused on using the LM741 op amp to build inverting amps, voltage followers, and integration and differentiation circuits, assessing their performance characteristics using the lab equipment. Throughout the exercises, circuits with different gain levels were constructed and tested using various lab equipment such as an oscilloscope, function generator, and a Digital Multimeter. 

In order to compare the theoretical and experimental results, we had to measure the gain and frequency responses. Based on the outcomes, they helped us get a better understanding of how different circuits modify the operation and practical constraints of an Op Amp and the performance limitations of the devices through the output voltage and frequency response behavior. In the lab, we got through the first three circuits, only completing part 1.

## Materials
* Resistors (1 kΩ, 4.7 kΩ, 8.2 kΩ, 22 kΩ, two 68 kΩ, 220 kΩ, 330 kΩ, 1.5 MΩ)
* Capacitors (1nF and 100 nF)
* An LM741 Op Amp
* A 10 kΩ trimmer potentiometer
* Bread Board
* Two DC Power Supplies

# Assembly Procedure

## Test Equipment
* Digital Multimeter 
* Function Generator 
* Oscilloscope

## Test Procedures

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

Image 1. Inverting Op Amp Circuit Graph

<img src="https://github.com/user-attachments/assets/b9f5d8b5-0886-46b5-9046-d98dcd21d53f" width="500" height="300">

Table 2. Values for the Figure 2 Graph

|Vi (V) | Vo (V) |
|:--:|:--:|
| -15 | 14.25 | 
| -14 | 14.07|
|-12|12.05|
|-5|5.047|
| 0 | 0 |
| 5 | -5.025 | 
| 12 | -12.02 | 
| 14 | -13.64 | 
| 15 | -13.64 |

Table 3. Gains in the Moderate and High Gain Op Amp Circuit
| Circuit Type | Gain | 
|:--:|:--:|
| Moderate Gain | 40 |
| High Gain | 1490 | 

# Discussion
## Part 1-Limits of Op Amps
### Discussion Question A
* Compare the performance of each amplifier circuit to its expected theoretical performance with
regard to gain.

Both the moderate gain and the high gain circuits were assembled in the format of a typical inverting amplifier circuit. Therefore, we can use the general equation to determine the gain by simply extracting the ratio of the resistors as the factor by which the input voltage is multiplied. This yields the following:

Gain = R2/R1 = Vout/Vin

For the moderate gain circuit:
### Discussion Question B
* Comment on the limits of op-amp circuits with respect to maximum output voltage.
### Discussion Question C
* Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the
negative voltage performance?

# Conclusion
