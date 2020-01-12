### Environment and Toolchain

The [Espressif IoT Development Framework](https://github.com/espressif/esp-idf) was used to compile the C code and flash the result onto the M5 stack.  
In addition, the [M5Stack-IDF](https://github.com/m5stack/M5Stack-IDF) template was used.  
The installation was carried out according to the [instruction](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/environment/install_instruction.pdf) of our tutor.  
Because the image array of the status images used required a lot of memory, a separate partition table had to be used, which can be viewed [here](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/environment/partitions_singleapp_custom.csv).   
This table was entered for use within the toolchain configuration.

<p align="center">
  <img width="120" src="https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/environment/menuconfig.jpg">
</p>  


