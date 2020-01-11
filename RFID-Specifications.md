### RFID Specifications

The EEPROM memory of a 1 kByte RFID tag from the MIFARE product family is organized in 16 sectors (0 to 15). Each sector consists of 4 blocks of 16 bytes each (0 to 15), of which the block with the highest block number per sector is the so-called "sector trailer". Sector trailers are blocks 3, 7, 11, ... 59 and 63, they each contain 2 keys (KeyA and KeyB) and "Access Bits".  
With the exception of sector 0, 3 blocks in front of the sector trailer contain the data bytes. Block 0 in sector 0 contains manufacturer data. As can be seen in program 2 below, there is e.g. the UID number of the RFID tag is saved.

<p align="center">
  <img src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/images/rfid/rfid_picc_layout.jpg">
</p>
