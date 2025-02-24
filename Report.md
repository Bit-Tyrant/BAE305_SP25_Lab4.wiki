# Lab 4, Go Big: Op Amps
***

By: Zachary Lloyd & Z Uruakpa

***
## Summary
***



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

*Image 4.* High Gain visualized on the Oscilloscope

*Table 4.* The measured and calculated gain on Circuit 3.

|-| Calculation | Gain |
|-|-|-|
| Measured Gain (V<sub>out</sub>/V<sub>in</sub>) |  50.0V/0.02V | 2500 |
| Expected Gain (R<sub>8</sub>/R<sub>3</sub>) | 1.5M&Omega;/1k&Omega; | 1500 |

![20250213_164821](https://github.com/user-attachments/assets/45d0c12b-dbd2-466f-b368-f25ec8a3e2c1)
![20250213_165814](https://github.com/user-attachments/assets/dd817af0-49ff-4256-85bd-83c826d8b914)


***
## Discussion
***

Discussion Questions:

a.	Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.

b.	Comment on the limits of op-amp circuits with respect to maximum output voltage.

c.	Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?


***
## Conclusion
***
