### Getting Started 

After switching on, the Smartseat boots into waiting mode.  
This mode is represented by the following on-screen display:  

<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/image_rfident.jpg">
</p>

In this mode, the SmartSeat waits for a user to approach the sensor in the armrest with his RFID tag.  
If a tag is recognized, the SmartSeat reads the content and classifies the tag into a category:  
* identified - this tag is a SmartSeat-tag and may contain seat adjustment information  
* unknown - this tag is not intended for use with the SmartSeat
* empty - the blocks used by the smartseat are free on this tag, it can be used

Depending on the recognized tag status, the 'tag is nearby'-symbol appears on the display.  
Green for an identified tag, red for an unknown tag and blue for an empty tag.

<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/mockup/rfid_sign.jpg">
</p>

If the tag has 'identified' status, the included seat settings are read out, a check is carried out to determine whether the functions are feasible, and the SmartSeat takes the saved positions if possible.  
In this state, with an identified tag, the user can delete the stored data from the tag by pressing the 'Del'-key.  
The block on the tag that contains the identification is not deleted.  
The tag can still be identified after that.
