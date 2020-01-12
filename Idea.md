### The idea behind 'SmartSeat'

The task in the course 'Embedded Software' at FH Bielefeld in the winter semester 2019/2020 was to develop an embedded system in the context of 'Smart Office'.  
The given platform was the ESP32 development system [M5Stack](https://m5stack.com/).  

These preconditions gave rise to the idea of engineering an 'intelligent' office chair.  
This chair should have the ability to recognize its user's preferred settings and adjust its moving parts accordingly.  
In the first stage of expansion the chair should be able to adjust:
* the height of the seat
* the angle of the seat
* the distance of the backrest
* the angle of the backrest
* the height of the backrest
* the height of the armrests 
  
<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/idea/idea_adjustable_elements.jpg">
</p>

The user of the chair should be recognized by a RFID sensor.  
The user's personal [PICC](https://en.wikipedia.org/wiki/Proximity_card) (Proximity Integrated Circuit Card) should also contain the user's preferred seat adjustment data.  
The armrest of the chair was chosen as the location for the RFID sensor.  
The device for manually operating the seat should be the M5Stack itself with its integrated display and operating switches.  
Because the device must not interfere with daily use, it had to be arranged in a retractable position.  
The first sketches on this problem looked like this:  

location of RFID sensor and M5Stack:  
![armrest_01](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/idea/idea_armrest_01.jpg)  

extended position:  
![armrest_02](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/idea/idea_armrest_02.jpg)  

retracted position:  
![armrest_03](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/idea/idea_armrest_03.jpg)  

You can find the pdf version of the PowerPoint slides that were used to present the idea [here](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/presentations/idea/SmartSeat.pdf).
