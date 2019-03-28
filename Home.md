# Lab 8 - Transistors and Transistor Switches

## By: Greta Phillips and Alyssa Kelly

### Summary
The goal of this lab was to learn how to use transistors as switches or as current control devices. a TIP 31C transistor was used during lab to build various circuits, measure voltages along various points of the circuit, calculate voltage drop across various circuit elements, use Ohm's law to calculate current through various circuit elements and use these measurements and calculations to reflect on the transistor gain, which varies with load. Part 1 of the lab involved constructing five different circuits, each involving a transistor, a switch or a potentiometer, as well as an output source such as an LED or a fan, and measuring and calculating the aforementioned values. Part 2 of the lab involved utilizing the transistor properties and a circuit set up from part 1 to write an Arduino code to control the fan speed to ramp up to full speed over the course of 30 seconds, stay on full speed for 10 seconds, and then ramp down to minimum speed over the course of 30 seconds and repeat. 

 
### Materials
* Laptop
* Arduino Board
* Breadboard
* Wires
* LED
* Transistor
* Switch
* Resistors
* Transistor
* Potentiometer
* Fan
* Diode
* DC Power Supply


### Assembly Procedures

![resistor values](https://github.com/apke227/BAE-305-Lab-8/blob/master/Table_1.png)

Before beginning the lab, the actual resistor values used in circuit construction were measured and recorded.

_schematic 1_
![schematic 1](https://github.com/apke227/BAE-305-Lab-8/blob/master/Lab%208%20Circuit%201.png)

To construct circuit 1, a resistor, LED, and a switch were connected in series.

_schematic 2_
![schematic 2](https://github.com/apke227/BAE-305-Lab-8/blob/master/Lab%208%20Circuit%202.png)

To construct circuit 2 a switch, transistor, LED and resistors were connected.

_schematic 3_
![schematic 3](https://github.com/apke227/BAE-305-Lab-8/blob/master/Lab%208%20Circuit%203.png)

To construct circuit 3, the switch in circuit 2 was replaced with a potentiometer.

_schematic 4_
![schematic 4](https://github.com/apke227/BAE-305-Lab-8/blob/master/Lab%208%20Circuit%204.png)

To construct circuit 4, circuit 2 was reconstructed with a fan put in parallel with the LED.

_schematic 5_
![schematic 5](https://github.com/apke227/BAE-305-Lab-8/blob/master/Lab%208%20Circuit%205.png)

To construct circuit 5, circuit 4 was reconstructed with the push button switch replaced with a potentiometer.


### Test Equipment
* Fluke Multimeter
* Arduino Software


### Test Procedure

# Part 1:
For Part 1 of the lab, 5 circuits explained in the set up portion were constructed. Measurements of voltage along various points of each circuit were taken with the switch on and off, as well as with the potentiometer positioned along various points of resistance. These voltage measurements were used to compute the voltage across the circuit components in each of the five circuit configurations. Ohms law was then used to calculate the current through certain components of each circuit. From this, the gain could be calculated.

![code](https://github.com/apke227/BAE-305-Lab-8/blob/master/Lab%208%20Code.png)

Part 2 of the lab involved creating an Arduino code utilizing the circuit 5 configuration from Part 1. The code was responsible for keeping the fan off for 10 seconds, ramp the fan up to maximum speed over the course of 30 seconds, leave the fan on full speed for 10 seconds, ramp the fan down from maximum speed to off over the course of 30 seconds, and then repeat the loop. By adjusting the PWM based on the input voltages from the potentiometer, the entire 30 seconds could be used to ramp the fan speed up to maximum value and then back down.


### Test Results

![circuit 1 results](https://github.com/apke227/BAE-305-Lab-8/blob/master/Table_2.png)

Table 2 reports the values collected and measurements taken of circuit 1. 

![circuit 2 results](https://github.com/apke227/BAE-305-Lab-8/blob/master/Table_3.png)

Table 3 reports values collected and measurements taken from circuit 2.

![circuit 3 results](https://github.com/apke227/BAE-305-Lab-8/blob/master/Table_4.png)

![graph 3](https://github.com/apke227/BAE-305-Lab-8/blob/master/Circuit%203%20graph.png)

Table 4 reports values collected and measurements taken from circuit 3.

![circuit 4 results](https://github.com/apke227/BAE-305-Lab-8/blob/master/Table_5.png)

Table 5 reports values collected and measurements taken from circuit 4.

![circuit 5 results](https://github.com/apke227/BAE-305-Lab-8/blob/master/Table_6.png)

![graph 5](https://github.com/apke227/BAE-305-Lab-8/blob/master/circuit%205%20graph.png)

Table 6 reports values collected and measurements taken from circuit 5.

### Discussion

#### Circuit 2:
##### Discussion Question 1:
In circuit 1, because there is only one voltage source, the current through the button is dependent on whether or not the button is pressed or not at a value of 0.01A. However, in circuit 2 there are two voltage sources and the current through the switch is dependent on only the voltage source attached to the switch, with a value of 0.009A.

##### Discussion Question 2: 
The voltage drop across Q1 when the LED is on is 0.148 V. At this point the transistor is operating in the saturation region. This is much less than the maximum voltage drop of 1.2V expressed in the data sheet. 

#### Circuit 4: 
##### Discussion Question 3: 
The voltage drop across the transistor when the motor is on is 3.021V. This is a much greater value than the  circuit that switched the LED.

##### Discussion Question 4: 
The current through the motor when it is on is 0.000772A. This number is extremely small compared to the current through the LED. This is because the voltage drop across the fan motor is greater than that across the LED and therefore dissipates less current due to Ohm's law. Because the switch was only barely aboe to meet the current requirements of the LED, it could not support the motor directly. the transistor switch would be required.

#### Part 2:
##### Discussion Question 5: 
Gain was calculated for both circuits 3 and 5. The gain for circuit 3 ranges between approximately 32 and 51 with the the maximum values happening at the extreme values of the potentiometer (lowest resistance and highest resistance). The saturation voltage for circuit 3 was highest at the highest resistance of the potentiometer and lowest at the lowest resistance of the potentiometer. The gain for circuit 5 ranges between 0.17V and 0.02V with the ligh and low values occurring at the highest resistance and lowest resistance of the potentiometer respectively. The saturation voltage for circuit 5 varied between 0.73V and 0.26V with the high and low values occurring at the highest and lowest potentiometer resistances respectively. 

Saturation voltage was also measured for circuits involving a switch rather than a potentiometer. The saturation voltage for circuit 2 varied between 0.14V and 3.62V, whereas the saturation voltage of circuit 4 varied between 1.1V and 4.5V. 
 