### Wiring  

The following pictures show the wiring diagram of the prototype.  
Because the wiring was relatively complex, the plan is divided into three separate diagrams.  

The assignment of engine to operation is:

Motor | Operation/Function
--- | --------
Motor 01   | adjusting the armrest height
Motor 02   | adjusting the backrest distance
Motor 03   | adjusting the seat angle
Motor 04   | adjusting the backrest angle
Motor 05   | adjusting the backrest height
Motor 06   | adjusting the seat height

Some of the cable colors are different from the cables actually used in the prototype.  
The reason for this was that in the real prototype the connections were made with plugs and for various reasons the pin assignment had to be changed several times.  

<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/wiring/Wiring_01_02.jpg">
</p>

<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/wiring/Wiring_03_04.jpg">
</p>

<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/wiring/Wiring_05_06.jpg">
</p>

The cable plans do not include 6 capacitors that had to be inserted between the middle potentiometer inputs and ground in order to filter the analog inputs.  
This installation was done within the bus module:

<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/wiring/capacitors.jpg">
</p>

The diagrams were (somewhat unprofessionally) made with PowerPoint because fritzing had too many restrictions.  
If someone is interested in the PowerPoint data, it can be found [here](https://github.com/IoT-Lab-Minden/smart-seat/tree/master/docs/wiring).