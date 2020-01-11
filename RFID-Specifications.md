### RFID Specifications

Because the SmartSeat reads data from and stores data on the user's personal RFID tag, it is necessary to define a type of protocol for how this data is organized on the tag.  

The EEPROM memory of a 1 kByte RFID tag from the MIFARE product family is organized in 16 sectors (0 to 15). Each sector consists of 4 blocks of 16 bytes each (0 to 15), of which the block with the highest block number per sector is the so-called "sector trailer". Sector trailers are blocks 3, 7, 11, ... 59 and 63, they each contain 2 keys (KeyA and KeyB) and "Access Bits".  
With the exception of sector 0, 3 blocks in front of the sector trailer contain the data bytes. Block 0 in sector 0 contains manufacturer data. As can be seen in program 2 below, there is e.g. the UID number of the RFID tag is saved.

<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/rfid/rfid_picc_layout.jpg">
</p>

Block number 4 of the tag is used to identify an RFID tag that contains 'SmartSeat'-data.  
The string "SmartSeat" must appear here, expressed in bytes, so that the 'SmartSeat' classifies this tag as identified.  
The blocks 8, 12, 16, 20, 24, 28, 32, 36, 40 and 44 are used to store names of 'SmartSeat'-functions.  
Here in this example block 8 with the function 'seat_height'.  
The next block, here number 9, is used to save a percentage that corresponds to the percentage target of the function.  
In this case, the setting is 53.7%.  
In this way, an RFID tag can store the data of 10 functions.  
Since the prototype, the first stage of expansion, only has 6 functions, that should be enough at first.


