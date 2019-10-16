Problem definition :Design a chocolate wrapping machine which tightly wraps the chocolate and is portable the design has to be easy to use , automatic , with single speed of production. Budget must cost under 5000 Rs.The size of the machine must be 2x2x2 ft  with wrapper size of 5x2x5 cm. The machine should work 4 hour on battery.it must detect the chocolate to be wrapped and have fast  production which alerts with a sound and light once the process is over.It should also be able to print on the wrapper as well as final packing of chocolate must be done by it.
***
Input process 

|user input               | machine output                                    |
|-------------------------|---------------------------------------------------|
|1.supplying electricity  |      --------------------                         |
|2.switching on machine   |      --------------------                         |
|          ---------------|3. machine starts                                  |
|4.input the chocolate bar|5.accept the chocolate bar                         |
|     ------------------- |6.detects chocolate bar                            |
|     --------------------|7.positioning retain the bar in place using holder |
***

Processing

|user input       |machine output|
|-----------------|--------------|
|-------------    |holding wrapper in place without shaking|
|-------------    |  the chocolate is sealed in foil, airtight|
|-------------    |cuting of  the wrapper foil|
|-------------    | indicate end to user|

despensing

***
|user input|machine output|
|----------|--------------|
|------    |carry the chocolate|
|------    |transfer into small box|
|------    |final wrapping of box containing chocolate bar|
|------    |alert the user|
|machine off|-------------|

***
BLACK BOX MODEL

![](https://user-images.githubusercontent.com/54520539/65660639-f1c70880-e04c-11e9-88c9-20ebd5d07583.png)

***
2.2.1 FUNCTION TREE
![](https://user-images.githubusercontent.com/54520539/65660717-2e92ff80-e04d-11e9-9b3e-d6c6ab52c8c2.png)


***
2.3.2 GLASS BOX
![](https://user-images.githubusercontent.com/54520539/65660795-7023aa80-e04d-11e9-9cf2-2bc4aae8ccfe.png)


*****
2.3.3 MORPHOLOGICAL CHART

|FUNCTION             | Mean 1            |Mean 2               | Mean 3  | Mean 4    |
|---------------------|-------------------|---------------------|---------|------------|
| 1.input of choco bar|![](https://image.made-in-china.com/43f34j00GBwQdTuWYARt/Lewansoul-2018-Technology-Invention-High-Quality-Robot-Arm-6-Axis-Arduino-Kit-Robotic-Arm-Arduino.jpg) robotic arm       |![](https://5.imimg.com/data5/FN/KA/MY-4139755/conveyor-belt-250x250.jpg)conveyor belt        |![](https://upload.wikimedia.org/wikipedia/commons/3/32/Human-Hands-Front-Back.jpg) by hand | ![](https://ae01.alicdn.com/kf/HTB1tbKwbO6guuRjy1Xdq6yAwpXah/Transparent-Cuboid-Acrylic-Desk-Office-Business-Card-Holder-Organizer-Base-Box.jpg) rectangular box|
|2.sensor            |![](https://robokits.co.in/bmz_cache/d/d4fcc02338cde5c93bf0eb37c144b768.image.1066x800.jpg)light sensor      |![](https://5.imimg.com/data5/QH/MZ/FF/SELLER-43948449/ir-infrared-obstacle-avoidance-sensor-module-for-arduino-500x500.jpg)ir sensor            |![](https://5.imimg.com/data5/GF/YM/GLADMIN-30209870/ttp-223b-touch-sensor-500x500.png)touch sensor |![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTVmFaRTbyywesjJrzSJhif7yl46drL_da9GiP0LFAGkeHAfCar) colour sensor|
|3.air suction       |![](https://images.homedepot-static.com/productImages/104e8ee8-864c-460f-9646-2680a2964e67/svn/pleasant-hearth-fireplace-tools-sets-fa040z-64_1000.jpg)bellows            | ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRKLpcEH4iX02xFM39061L1P9Bl6g5bRSa3kF5hhL9COdViDNGfbQ) air vaccum motor    | foil wraped by hand and put into a zip lock |![](https://cdn.shopify.com/s/files/1/2691/5070/products/AIRMAC_DB15_Air_Pump_1024x.jpg?v=1522824839)suction |
|4. sealing         |![](https://images-na.ssl-images-amazon.com/images/I/81TIhGaSDQL._SX425_.jpg)edible glue             |  ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTc0s16ikLSjWdWHjYjs5YgGxINP4W1MPlLoh6pc5mQWR6Zev9g)heat seal   |![](https://5.imimg.com/data5/DC/JI/MY-2459695/pp-ziplock-bags-500x500.png) zip lock sealer|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTc0s16ikLSjWdWHjYjs5YgGxINP4W1MPlLoh6pc5mQWR6Zev9g)heat seal |
|5. cutting the wrap |no cutter used as the wrap is glued by outward folding  |![](https://images-na.ssl-images-amazon.com/images/I/61rxZkht6RL._SL1200_.jpg)cut by acrylic sheet with conducting wire during seal|![](http://kodiaddons.me/wp-content/uploads/2019/03/lawn-scissors-vertical-cutting-action-edging-shears-best.jpg) vertical scissor|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS085sfFoXJ8KGS89N-XZG8cxjXnQrRO6Nkth9_DvEUYxK7thA1) blade|
|6.transfer |![](https://5.imimg.com/data5/FN/KA/MY-4139755/conveyor-belt-250x250.jpg)conveyor belt | ![]( https://images-na.ssl-images-amazon.com/images/I/51A3BlijGiL._SL1024_.jpg)ramp  |gravitaional force |![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ3UYUFhMr-t_PhNwc6keOZpFCl-2yi_D3Sq5NJ7F1kEHgoKWxT)line contact bearings |by hand |
|7.indicators of start|![](https://www.electronicscomp.com/image/cache/catalog/yellow-led-5mm-500x500.jpg)yellow led|![](https://i.ytimg.com/vi/Yo6JI_bzUzo/maxresdefault.jpg)white led|![](https://cdn.shopify.com/s/files/1/1490/5112/products/02760022_00.jpg?v=1478047975)green led|![](https://cdn-shop.adafruit.com/1200x900/297-00.jpg)red led|   
|8.indicator stop| vibration|![](https://images-na.ssl-images-amazon.com/images/I/411Aop-PPjL._SX342_.jpg)buzzer|![](https://www.electronicscomp.com/image/cache/catalog/yellow-led-5mm-500x500.jpg)yellow led|![](https://5.imimg.com/data5/WE/LC/MY-12329929/hc-05-bluetooth-module-breakout-500x500.jpg)bluetooth module|    











additional material used  is  1.wrapping foil  
                          2.screw tighted clamp
                          3.vertical screw mechanism (tinkering lab)


DESIGNS
![](https://user-images.githubusercontent.com/54520539/66894712-bcd82100-f00e-11e9-91f5-148aa72eec48.JPG)
![](https://user-images.githubusercontent.com/54520539/66894739-d37e7800-f00e-11e9-8d32-bc663ae5b2ba.JPG)
![](https://user-images.githubusercontent.com/54520539/66894776-e5f8b180-f00e-11e9-9ebd-e8ddf70c26ec.JPG)
![](https://user-images.githubusercontent.com/54520539/66894821-fc9f0880-f00e-11e9-842c-473782a5ad87.JPG)