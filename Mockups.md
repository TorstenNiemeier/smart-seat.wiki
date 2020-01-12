### Mockups

The only options for the user to interact with the SmartSeat are the three buttons on the M5Stack and the RFID sensor.  
And the information that the SmartSeat has to represent to the user via the display is also not particularly extensive.  
For these reasons, the design of the GUI is not really exciting.  

The Smartseat has 7 operational states:
* Wait state - in this state the SmartSeat waits for a new user's RFID card
* Manual adjustment of the seat height
* Manual adjustment of the seat angle
* Manual adjustment of the backrest distance
* Manual adjustment of the backrest angle
* Manual adjustment of the backrest height
* Manual adjustment of the armrest height

It was decided to display these seven states by means of corresponding pictures on the display, so that the user can easily recognize the state of the SmartSeat.

State             | Image 
----------------- | --------
wait              | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/image_rfident.jpg)
seat height       | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/image_seat_height.jpg)
seat angle        | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/image_seat_angle.jpg)
backrest distance | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/image_backrest_distance.jpg)
backrest angle    | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/image_backrest_angle.jpg)
backrest height   | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/image_backrest_height.jpg)
armrest height    | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/image_armrest_height.jpg)

The rectangles at the bottom of the images are the button indicators.  
They are located directly above the buttons of the M5Stack and represent the function that this switch has in the respective status.  
The left switch, that is 'Button A' of the M5Stack, is always used to get to the next status.  
In the adjustment modes, the other two switches each serve to move the seat element in one direction.  
The arrows in the image and the color of the button indicator show the direction in which the movement will take place.
In the waiting status, a recognized RFID card can be deleted with the right switch in order to remove unwanted data.  

#### What does the user want to know?
Information that the user may want to have during operation is:
* Has my RFID tag been recognized?
* In which (percentage) position is the current seating element at the moment?  

For this reason, the SmartSeat should display this information in every state.  

A simple symbol was chosen to indicate the RFID status, which can be easily drawn on the LCD display.  
The final result shows the following picture:

<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/rfid_sign.jpg">
</p>

The symbol appears as soon as a card is recognized by the RFID sensor and remains visible as long as the card is in range.  
The color of the symbol represents what type of card it is.  
* A green symbol stands for a recognized SmartSeat card.  
* A red symbol stands for an unknown, differently used card.  
* A blue symbol indicates a card that is empty regarding the SmartSeat data.

In order to represent the current value to the user when manually adjusting the seating position, a simple text output was selected at the top right of the display:  

<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/percentage.jpg">
</p>

To set up the system, a textual output of the voltage value on the potentiometer is also required, but this output is commented out in the final code. However, it can be reactivated relatively easily for service or maintenance purposes.  

