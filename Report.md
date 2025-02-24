# Lab 4, Go Big: Op Amps
***

By: Zachary Lloyd & Z Uruakpa

***
## Summary
***
The intention of this lab is to learn how to use, construct, and discover performance limitations on op amp circuits/devices.

We didn't complete the lab in the time allotted. However, from what of the lab we did complete, we verified the general equation of **V<sub>out</sub> = -V<sub>in</sub> × (R<sub>5</sub> / R<sub>6</sub>)** for inverting op amp circuits by testing 3 of such circuits; a zero gain, moderate gain, and a high gain inverting op amp circuit. Finally, we also determined the frequency limit for the LM741 Op Amp to be ≈99 kHz.

***
## Materials
***


• A Bread Board

• Resistors: *See Table 1*

• Capacitors: *See Table 1*

• An LM741 Op Amp

• A 10 kΩ trimmer potentiometer

***
## Assembly Procedures
***
### Part 1
***

Circuits 1, 2, and 3 were constructed according to the diagram and including a potentiometer to test voltage inputs and outputs.

<img src=https://github.com/user-attachments/assets/2c122206-72d2-49e5-bea4-a34b438d679a width=50%>

*Image 1.* POV for Circuit 1, which is the style of Circuit 2 and 3 as well.

***

<img src=https://github.com/user-attachments/assets/cb9ef8dc-80c7-4df5-9971-9c16d9222afd width=50%>

*Image 2.* Top view for Circuit 1.

***
### Part 2
***

<img src=https://github.com/user-attachments/assets/bddcbde6-40eb-483b-8023-51e0ae052d29 width=50%>

*Image 3.* Setup for testing Circuit 4, overhead view


***
## Test Equipment
***

1.) Fluke 87 V DMM

2.) 2 Power Supplies

3.) Function Generator

4.) Oscilloscope

***
## Test Procedure and Results
***
### Setup
***

*Table 1.* The expected and measured values of the resistors and capacitors that we've set aside for the lab.

| Label | Expected (k&Omega;) | Measured (k&Omega;) |
|-|-|-|
| R<sub>1</sub> | 1 | 0.982 |
| R<sub>2</sub> | 4.7 | 4.623 |
| R<sub>3</sub> | 8.2 | 8.11 |
| R<sub>4</sub> | 22 | 21.66 |
| R<sub>5</sub> | 68 | 66.7 |
| R<sub>6</sub> | 68 | 66.8 |
| R<sub>7</sub> | 220 | 217.6 |
| R<sub>8</sub> | 330 | 326.4 |
| R<sub>9</sub> | 1500 | 1499 |
| - | Expected (nF) | Measured (nF) |
| C<sub>1</sub> | 1 | 10.5 |
| C<sub>2</sub> | 100 | 109 |


***
### Part 1, Circuit 1
***

<img  src=https://github.com/user-attachments/assets/7fe3547e-9679-4350-a5e4-68bfe2579d72 width=25%>

*Figure 1*. Circuit 1, inverting op amp.

**V<sub>out</sub> = -V<sub>in</sub> × (R<sub>5</sub> / R<sub>6</sub>)**

*Equation 1*. Expected Voltage Output according to the equation for inverting amplifiers

*Table 2.* The Voltage Values in and out of Circuit 1, compared to the expected value based on the equation for an Inverting Amplifier Op-Amp

| V<sub>in</sub> (V) | V<sub>out</sub> (V) | Expected (V) |
|-|-|-|
| -15 | 14.98 | 14.98 |
| -13.71 | 13.75 | 13.69 |
| -10.67 | 11.34 | 10.65 |
| -6.05 | 6.11 | 6.04 |
| 0.002 | 0.014 | -0.002 |
| 6.42 | -6.4 | -6.41 |
| 12.55 | -12.52 | -12.53 |
| 14.05 | -12.9 | -14.03 |
| 14.99 | -12.9 | -14.97 |
|-|Avg Gain| 1.02|

<img src=https://github.com/user-attachments/assets/80448583-aa14-42fd-9c66-61de269f6ede width=75%>

*Graph 1*. Expected vs. Measured Voltage Output (V)

***
### Part 1, Circuit 2
***
<img src=https://github.com/user-attachments/assets/a16a6556-9575-47fb-8ce7-89192040f5a1 width=25%>

*Figure 2.* Moderate gain op amp circuit

<img src=https://github.com/user-attachments/assets/70e7d96d-f8f1-489d-b369-cdfc7c962d35 width=50%>

*Image 4.* Medium Gain visualized on the Oscilloscope, prior to final adjustments that lead to the measurement

*Table 3.* The measured and calculated gain on Circuit 2.

|-| Calculation | Gain |
|-|-|-|
| Measured Gain (V<sub>out</sub>/V<sub>in</sub>) | 1.542V/0.0395V | 39.987 |
| Expected Gain (R<sub>8</sub>/R<sub>3</sub>) | 330k&Omega;/8.2k&Omega; | 40.244 |

***
### Part 1, Circuit 3
***
<img src= https://github.com/user-attachments/assets/6d1dc9fb-00be-4cfc-a516-29a40d0b468a width=25%>

*Figure 3.* High gain op amp circuit

<img src= https://github.com/user-attachments/assets/8030a6a5-c0c8-476c-b717-ab7d6b6ec5f2 width = 50%>

*Image 5.* High Gain visualized on the Oscilloscope

*Table 4.* The measured and calculated gain on Circuit 3.

|-| Calculation | Gain |
|-|-|-|
| Measured Gain (V<sub>out</sub>/V<sub>in</sub>) |  50.0V/0.02V | 2500 |
| Expected Gain (R<sub>9</sub>/R<sub>1</sub>) | 1.5M&Omega;/1k&Omega; | 1500 |

***
### Part 2, Circuit 1
***
<img src=https://github.com/user-attachments/assets/d28079ed-4146-47ef-9879-d332611628a0 width=25%>

*Figure 4.* Part 2, Circuit 1 schematic, a voltage follower op-amp

<img src=https://github.com/user-attachments/assets/dd817af0-49ff-4256-85bd-83c826d8b914 width=50%>

*Image 6.* The frequency limit demonstrated on the oscilloscope.

*Table 5.* Part 2 Circuit 1 Results
| V<sub>in</sub> (V) | V<sub>out</sub> (V) | Gain |
| - | - | - |
| 1.18 | 1.16 | 1.02 |

**Freq Limit** ≈ 99 kHz


***
## Discussion
***

In Circuit 1, we don't expect any gain on the op amp because the resistors are equal to each other. Based on *Graph 1*, Circuit 1 maintains a linear relationship and a 1:1 ratio, with the exception of the 3 lowest points in the negatives. In Circuit 2, the calculation expects a gain of ≈40, which is close to the measurement of the V<sub>out</sub>/V<sub>in</sub> ratio (the measured gain), at ≈39. In Circuit 3, there is a large difference between the expected gain, 1500, to the measured gain, 2500. In Circuit 4, the gain is practically identical to what would be expected, 1.

The maximum output voltage is dependent on the limits of the power supply and the difference between the resistors that determine the gain.

According to the data found on testing Circuit 1, the LM741 Op-Amps aren't symmetric in positive and negative voltage output. Due to potential for experimental error, it's possible that they are symmetric, contrary to the data.


***
## Conclusion
***
We verified the general equation of **V<sub>out</sub> = -V<sub>in</sub> × (R<sub>5</sub> / R<sub>6</sub>)** for inverting op amp circuits by evaluating 3 of such circuits. Circuit 1 was meant to have voltage output that was the same as the input, which means a gain of 1; on average it had a gain of 1.02. Circuit 2 simulated moderate gain, with an intended voltage output of 40, and we discovered 39. The high gain inverting op amp circuit that we intended to have a gain of 1500 that came out to 2500. Using a voltage follower Op Amp on Circuit 4, we also determined the frequency limit for the LM741 Op Amp to be ≈99 kHz, while the gain was 1.02.