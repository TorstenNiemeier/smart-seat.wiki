### Getting Started 

After switching on, the Smartseat boots into waiting mode.  
This mode is represented by the following on-screen display:  


<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/image_rfident.jpg">
</p>

In this mode, the SmartSeat waits for a user to approach the sensor in the armrest with his RFID card.  
If a card is recognized, the SmartSeat reads the content and classifies the card into a category:  
* identified - this card is a SmartSeat-card and may contain seat adjustment information  
* unknown - this card is not intended for use with the SmartSeat
* empty - the blocks used by the smartseat are free on this card, it can be used

Depending on the recognized card status, the 'card is nearby'-symbol appears on the display.  
Green for an identified card, red for an unknown card and blue for an empty card.

<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/rfid_sign.jpg">
</p>

