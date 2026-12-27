# Remote-Controlled-Switch
An implementation of a remotely controlled 230V appliance switch using the receiver circuit of an RC toy car

Demonstration : https://youtube.com/shorts/Sf2MNsizGm0?feature=share

In this project, we take the receiver circuit found inside a broken RC toy car , and re purpose it by building around it a circuit that controls a relay switch instead of a DC motor as shown in this schematic : ![The Schematic](Schematic.jpg)

The toy car receiver circuit has five attached wires : ![Receiver Board Connected To motor](R1.jpg)


![Receiver Disconnected](R2.jpg)

Yellow/Green = Positive/Negative terminals of the DC motor

White = antenna

Black/Red = Negative/Positive terminals of the 3X AAA batteries powering the car


When 1.5*3 = 4.5V are fed into the board, pressing on one button of the remote causes Green to become high impedence and Yellow to become connected to 4.5V, pressing on the second button of the remote , causes the opposite effect to happen.

The Prototype is shown in the figures : ![First angle](Switch_1.jpg) ![Second angle](Switch_2.jpg) ![Third angle](Switch_3.jpg)

By using an SN7476N JK flipflop IC in asynchronous mode , we can control the base of a transistor that would switch a relay on and off.
![JK flipflop IC](JK.jpg)

Momentarily pressing on one remote button, should pull the PRST pin LOW, causing the relay to close 
Pressing on the other button should pull the CLR pin high causing the relay to close 
