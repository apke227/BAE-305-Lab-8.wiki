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

![circuit 2 results](https://github.com/apke227/BAE-305-Lab-8/blob/master/Table_3.png)

![circuit 3 results](https://github.com/apke227/BAE-305-Lab-8/blob/master/Table_4.png)

![circuit 4 results](https://github.com/apke227/BAE-305-Lab-8/blob/master/Table_5.png)

![circuit 5 results](https://github.com/apke227/BAE-305-Lab-8/blob/master/Table_6.png)

### Discussion

 