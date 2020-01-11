### Hardware

The first decisions regarding the hardware used had to be made relatively early due to the long ordering process.  

The first BOM (electrical components) looked like this:

No. | Quantity | Name | Description | Distributor | Pricing | Image
--- | -------- | ---- | ----------- | ----------- | ------- | -----
1   | 1 | M5Stack BASIC Controller | ESP32 Development Device | [M5Stack.com](https://m5stack.com/collections/m5-core/products/basic-core-iot-development-kit) | 27,95$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/m5stack.jpg)
2   | 2 | M5Stack DC-MOTOR Module  | 4 Channels DC Encoder Motor driver module | [M5Stack.com](https://m5stack.com/collections/m5-module/products/lego-module) | 11,39$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/motor_module.jpg)
3   | 1 | M5Stack Mini RFID Unit (MFRC522)  | RFID-Transponder Reader/Writer | [M5Stack.com](https://m5stack.com/collections/m5-unit/products/rfid-sensor-unit) | 9,95$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/rfid.jpg)
4   | 6 | M5Stack Mini Angle Unit with Potentiometer  |  | [M5Stack.com](https://m5stack.com/collections/m5-unit/products/angle-unit) | 9,95$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/angle.jpg)
5   | 3 | M5Stack 1 to 3 HUB Unit  |  | [M5Stack.com](https://m5stack.com/collections/m5-unit/products/mini-hub-module) | 1,59$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/hub.jpg)
6   | 1 | M5STACK 13.56MHz RFID Card F08 Chip （5pcs） | | [M5Stack.com](https://m5stack.com/collections/m5-accessory/products/13-56mhz-rfid-card-f08-chip-5pcs) | 2,00$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/card.jpg)
7   | 6 | 6V DC Mini-Gearmotor 30 RPM |  | [Pololu](https://www.pololu.com/product/4790) | 15.95$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/motor.jpg)
8   | 1 | Universal PlugIn Power Supply 18W/24W  | 3V/4,5V/5V/6V/7,5V/9V/12V | [amazon](https://www.amazon.de/Universal-Switching-Selectable-Household-Electronics/dp/B07DB9K2C2/ref=sr_1_3_sspa?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=netzteil+6v&qid=1572220460&sr=8-3-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFHSUNNTzNaMkxBMDkmZW5jcnlwdGVkSWQ9QTAyMzIxOTIzTzNXUVZTSlhORVQzJmVuY3J5cHRlZEFkSWQ9QTA1OTIyNTNBTTdZSjkyV0NFMzQmd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl) | 16,59$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/power_supply.jpg)  

As the project progressed, the hardware requirements changed several times.
* the development platform was provided, it was an M5GO
* the M5GO does not provide any GPIO outputs, an alternative bottom does not provide enough GPIO outputs, so an M5Stack bus module was ultimately used
* the delivery time for the motor modules was 2 months, so it was decided to use L298N motor drivers instead
* the angle units were too large to fit into the prototype and were therefore replaced by normal potentiometers
* without the angular units, the hubs were no longer necessary
* instead of the RFID cards, RFID key fobs were procured
* because of the high price, the motors were purchased through amazon
* during assembly it turned out that the selected motor was too weak for 3 of the 6 functions
* it turned out to be necessary to use capacitors to shield the analog inputs against interference


The final BOM (electrical components):  

No. | Quantity | Name | Description | Distributor | Pricing | Image
--- | -------- | ---- | ----------- | ----------- | ------- | -----
1   | 1 | M5GO | ESP32 Development Device | [Conrad](https://www.conrad.de/de/p/makerfactory-m5stack-m5go-iot-starter-kit-1888213.html) | 114,99$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/m5go.jpg)
2   | 3 | L298N Motor Driver  | H-Bridge Module | [amazon](https://www.amazon.de/gp/product/B07GFGS6BN/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1) | 2,10€ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/L298N.jpg)
3   | 1 | M5Stack Mini RFID Unit (MFRC522)  | RFID-Transponder Reader/Writer | included in M5GO | 0,00€ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/rfid.jpg)
4   | 6 | Mini Potentiometer 10kOhm  |  | [amazon](https://www.amazon.de/gp/product/B07WRWHCMC/ref=ppx_yo_dt_b_asin_title_o01_s01?ie=UTF8&psc=1) | 0,10$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/trimmer10k.jpg)
5   | 2 | RFID Chip 13.56MHz | | [amazon](https://www.amazon.de/EM4100-RFID-Transponder-Schl%C3%BCsselring-125-KHz-blau-St%C3%BCck/dp/B00REFQ1ZM/ref=sr_1_5?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=rfid+tag&qid=1578764042&s=industrial&sr=1-5) | 0,30€ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/rfidtag.jpg)
7   | 3 | 6V DC Mini-Gearmotor 30 RPM |  | [amazon](https://www.amazon.de/gp/product/B07SRYW542/ref=ppx_yo_dt_b_asin_title_o09_s00?ie=UTF8&psc=1) | 6,83€ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/motor.jpg)
8   | 3 | 6V DC Mini-Gearmotor 10 RPM |  | [amazon](https://www.amazon.de/gp/product/B072FNYYP9/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1) | 9,69€ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/motor2.jpg)
9   | 1 | Universal PlugIn Power Supply 18W/24W  | 3V/4,5V/5V/6V/7,5V/9V/12V | [amazon](https://www.amazon.de/Universal-Switching-Selectable-Household-Electronics/dp/B07DB9K2C2/ref=sr_1_3_sspa?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=netzteil+6v&qid=1572220460&sr=8-3-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFHSUNNTzNaMkxBMDkmZW5jcnlwdGVkSWQ9QTAyMzIxOTIzTzNXUVZTSlhORVQzJmVuY3J5cHRlZEFkSWQ9QTA1OTIyNTNBTTdZSjkyV0NFMzQmd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl) | 16,59$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/power_supply.jpg)  
10  | 1 | M5Stack Bus Module | | [M5Stack](https://m5stack.com/collections/m5-module/products/bus-module) | 3,95$ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/busmodul.jpg)
11  | 6 | Ceramic Capacitor 100nF | | [amazon](https://www.amazon.de/Generic-St%C3%BCck-100nF-0-1uF-Keramikkondensator/dp/B01LWWKAIB/ref=sr_1_10?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=ceramic+capacitor+100nf&qid=1578764854&s=industrial&sr=1-10) | 0,03€ | ![](https://github.com/IoT-Lab-Minden/smart-seat/blob/master/docs/boms/images/capacitor.jpg)

Not listed:
* several meters of cable 0,14 mm²
* several dupont plugs 
