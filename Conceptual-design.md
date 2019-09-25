Problem definition :Design a chocolate wrapping machine which tightly wraps the chocolate and is portable the design has to be easy to use , automatic , with single speed of production. Budget must cost under 5000 Rs.The size of the machine must be 2x2x2 ft  with wrapper size of 5x2x5 cm. The machine should work 4 hour on battery.it must detect the chocolate to be wrapped and have fast  production which alerts with a sound and light once the process is over.It should also be able to print on the wrapper as well as final packing of chocolate must be done by it.
***


***

|machine on        |                  |
| USER INPUTS      |  SYSTEM OUTPUTS  |
|------------------|------------------|
|1.Switch on machine|          |
|2. mannualy place bar |  1. machine starts |   
|          |     2. accepts chocolate bar   | 
|            | 3.detects chocolate bar using sensor |

|           |   4.positioning of bar in wraping foil taken care of by a retaining holder |
|           |                           |
|            | 5. air is sucked out of the wrapping packet||
|           |6. sealing the wrapping packet |       |
| 3.switch off machine  |7.indicate end of process| 
|                       | 8.give out wrapped chocolate bar|   
***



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

|FUNCTION              | Mean 1            |Mean 2               | Mean 3  | Mean 4    |
|----------------------|-------------------|---------------------|---------|-----------|
| 1.input of choco bar | robotic arm       |conveyor belt        | by hand | by hand          |
| 2.air suction        | air vaccum mortor |  air vaccum mortor  |  air vaccume mortor      |    -----       |
| 3.  sealing          |  glue             |  current carrying copper wire to seal   | applying press at the ends  |------         |
| 4. wrapping of small box containing the  choco bars    |  foil packets used  |  vertical foil stand     |  Two horizontal foil stands        |  ------|             