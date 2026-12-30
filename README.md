# Remote-Controlled-Switch
An implementation of a remotely controlled 230V appliance switch using the receiver circuit of an RC toy car

Demonstration : https://youtube.com/shorts/Sf2MNsizGm0?feature=share

In this project, we take the receiver circuit found inside a broken RC toy car , and re purpose it by building around it a circuit that controls a relay switch instead of a DC motor as shown in this schematic : ![The Schematic](Schematic.jpg)

The toy car receiver circuit has five attached wires : ![Receiver Board Connected To motor](R1.jpg)


![Receiver Disconnected](R2.jpg)

Yellow/Green = Positive/Negative terminals of the DC motor

White = antenna

Black/Red = Negative/Positive terminals of the 3X AAA batteries powering the car


When 1.5*3 = 4.5V are fed into the board, pressing on one button of the remote causes Yellow to become connected to 4.3V and Green to drop to about 0V .pressing on the second button of the remote , causes the opposite effect to happen. Here instead of using batteries , we use a 5V phone charging brick with a silicon diode in series to drop the voltage input of the board to around 4.3V

The relay is powered directly by the 5V rail through a BJT 

The Prototype is shown in the figures : ![First angle](Switch_1.jpg) ![Second angle](Switch_2.jpg) ![Third angle](Switch_3.jpg)

By using an SN7476N JK flipflop IC in asynchronous mode (active low async inputs), we can control the base of a transistor that would Latch a relay in the on or off states.

![JK flipflop IC](JK.jpeg)

Momentarily pressing on one remote button, should pull the PRST pin LOW , causing the relay to close 

Pressing on the other button should pull the CLR pin high causing the relay to open 

It was noticed that touching the PRST or CLR pins bare handed caused the output to switch erratically with no control signal from the remote, the capacitors were added to insure that the PRST/CLR pins stay High even with noise from external sources , such as the electromagnetic interference created by the ignition of the high voltage plasma in the Plasma speaker project (demonstrating both projects on the table caused the switch to turn on and off randomly when the plasma speaker was running)

Contributors : 
@AdemDjellabi : 
                 - Assembling the breadboard prototype.
                 - Trouble shooting the connections.
                 

