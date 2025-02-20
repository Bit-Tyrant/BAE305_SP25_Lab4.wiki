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
![20250213_145604](https://github.com/user-attachments/assets/094d24f5-8617-4fdc-8f60-79b65fe6851b)
![20250213_150009](https://github.com/user-attachments/assets/b9790d19-8f8f-4397-acc7-8a93fa3f2fe2)
![20250213_160658](https://github.com/user-attachments/assets/d0585fb3-669e-40af-ba0b-e133bfb66f1a)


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



![20250213_160655](https://github.com/user-attachments/assets/213ae13a-8676-40b4-8fde-aa53775ac2c1)
![20250213_163954](https://github.com/user-attachments/assets/4864182a-6894-4a69-a256-32185dcfe334)
![20250213_164821](https://github.com/user-attachments/assets/fd61d5f8-a8dc-46ff-b714-45e48f87b89d)
![20250213_165814](https://github.com/user-attachments/assets/2cca79c2-3ed8-44f3-9cf6-bcc6c74ea1de)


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
