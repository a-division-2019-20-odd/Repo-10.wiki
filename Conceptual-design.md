Problem definition :Design a chocolate wrapping machine which tightly wraps the chocolate and is portable the design has to be easy to use , automatic , with single speed of production. Budget must cost under 5000 Rs.The size of the machine must be 2x2x2 ft  with wrapper size of 5x2x5 cm. The machine should work 4 hour on battery.it must detect the chocolate to be wrapped and have fast  production which alerts with a sound and light once the process is over.It should also be able to print on the wrapper as well as final packing of chocolate must be done by it.
***
Input process
|user input| machine output|
|1.supplying electricity|             |
|2.switching on machine|             |
|                     |3. machine starts|
|4.input the chocolate bar|5.accept the chocolate bar|
|               |detects chocolate bar|
|                |positioning: retain the bar in place using holder   |
***

Processing
|user input|machine output|
|    |holding wrapper in place without shaking|
|    |  the chocolate is sealed in foil, airtight|
|    |cuting of  the wrapper foil|
|    | indicate end to user|

despensing
|user input|machine output|
|  |carry the chocolate|
|  |transfer into small box|
|  |final wrapping of box containing chocolate bar|
|  |alert the user|

BLACK BOX MODEL
![](https://user-images.githubusercontent.com/54520539/65221741-4281b300-dadb-11e9-98ec-75371e8874a2.jpg)


***
2.2.1 FUNCTION TREE

https://user-images.githubusercontent.com/54520539/65224138-377d5180-dae0-11e9-94bb-b74b329ad4ca.png


***
2.3.2 GLASS BOX
![](https://user-images.githubusercontent.com/54679191/65226844-3c90cf80-dae5-11e9-8df5-40a14ace54a9.JPG)


*****
2.3.3 MORPHOLOGICAL CHART

|FUNCTION             | Mean 1            |Mean 2               | Mean 3  | Mean 4    |
|---------------------|-------------------|---------------------|---------|------------|
| 1.input of choco bar| robotic arm       |conveyor belt        | by hand |  rectangular box|
|2.sensor            |light sensor      |ir sensor            |touch sensor | colour sensor|
|3.air suction       |bellows            |  air vaccum pump    |  air vaccume motor|-------------|
|4. sealing          |  glue             |  current carrying copper wire to seal   | applying press at the ends|heat seal |
|5. cutting the wrap |    |cut by acrylic sheet with conducting wire during seal| vertical scissor| blade|
|6.transfer | ramp |conveyor belt |gravitaional force |line contact bearings | |
|7.indicators of start|yellow led|blue led|green led|orange led|   
|8.indicator stop| vibration|buzzer|yellow led| bluetooth module|      