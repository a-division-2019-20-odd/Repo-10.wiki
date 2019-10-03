Below are the identified and prioritised Objectives
****
    1. Safety
    2. wrapping chocolate tightly
    3. automatic
    4. portable
    5. easy to use
    
***

 Assign Weightage for the stated objectives
****

| s.no|objectives                   |weightage|
|-----|-----------------------------|---------|
| 1.  |   safety                    |    10   |
| 2.  | Tightly wrapping chocolate  |  9      |
| 3.  |   automatic                 |  7      |
| 4.  |   potability                |  7      |
| 5.  |  easy to use                |    6    |
****
| Objectives | Design idea 1| Design idea 2| Design idea 3 | Design idea 4 |
|------------|--------------|--------------|---------------|---------------|
| safety     |    -           |   +         |  DATUM             |    -         |
| tight wrap  |   --         |    ++          |  DATUM             |     ++          |
|  automatic |    -          |    +          |   DATUM             |    +           |
| portability|    +          |    +         |    DATUM            |    +        |
| easy yo use|    -          |    +         |    DATUM            |     -          |
|+Score      |  +17          |   42           |     DATUM           |  42             |
|-Score      |   -35           |   0           |   DATUM             |  -16             |
|Total       |   -18           |  42            |    DATUM            |  26             |

The best concept selected is : DESIGN IDEA 2
![](https://user-images.githubusercontent.com/54520539/66091822-ede43a80-e5a6-11e9-80b0-fda5018bee2d.JPG)

**Justifications**:
****
|  Design idea No      | Objective   |  Score given    |       justification          |
|----------------------|-------------|-----------------|------------------------------|
|            1         |  safety      |   -10           |  there is a robotic arm involved in the process, can malfunction           and risk safety             |
|                      |   tight wrap          |-18            | Bellows used in making wrap air tight , which is ; opening is glued(edible glue) and not heat sealed                              |
|                      | automatic            |   -7              |the process of air sucktion and sealing is done by hand                             |
|                      | portability           |  +7               | the size is compact compared to datum                             |
|                      | easy to use           |-6                 | as the key sub process are not automated , the skill has to be learned by user                            |
|             2        |   safety       |  +10              | All the potentially hazardous parts are covered by acrylic sheets,  unlike the vertical scissor in model 3                                 |
|                      |   tightwrap    |     +18            | the sealing is air tight and heat sealed                                  |
|                      |   automatic    |     +7            |    the main process (wiz wrapping) is completely automated                          |
|                      |    portability   |  +7                |   the size of machine is compact relative to model 3                           |
|                      |   easytouse      | +6            | needs only input, rest of the process is aurtomated                              |
|             3        |     safety       |   datum              |         NIL                          |
|                      |  tightwrap       |   datum              |         NIL                       |
|                      |  automatic       |  datum         |                NIL              |
|                      |      portability     | datum                 |      NIL                      |
|                      |      easytouse   |   datum               |          NIL                     |
|             4        |   safety         |   -10            |   the blades in the machine are uncovered                           |
|                      |   tightwrap      |  +18               |  the sealing is airtight as well as heat sealed                            |
|                      |  automatic       |    +7             |  the main process of wrapping  is automated                        |
|                      |   portability      |  +7               |   the size is compact reative to model 3                          |
|                      |   easytouse        |  -6                |   there exist to many components which have to be throughly understood by the user                       |   

***
CLUSTERING OF SUBSYSTEMS
![](https://user-images.githubusercontent.com/54520539/66097449-0f035600-e5bc-11e9-9239-f9e92561b8f7.png)



***

## SUBSYSTEMS IDENTIFIED

***
 |    |             |
 |----|-------------|
 | 1  | input       |
 | 2  | processing  |
 | 3  | dispencing  |

***

COMPONENTS HIERARCHY

***
|                     |                  |                       |
|---------------------|------------------|-----------------------|
|input system         |processing system |dispensing system      |
|a parallelopiped box | ir sensor        | ramp                  |
|white led light      | conveyor belt    | small box             |
|switches             | heat seals       | buzzer(indication end)|
|-------------------- | acryl cutter     |-----------------------|
|-------- ------------| wrapping foil    |---------------------- |
|-------              | dc motors        |-----------------------|

***

#SYSTEM INTERACTION TABLE :-

***

TYPES OF INTERACTION
1.material interaction
2.energy interaction
3.data interaction

***

SUB SYSTEM 1 : input

***
|              |            |            |
|--------------|------------|------------|
| interaction  | processing | dispensing |
| material     |        yes |        yes |
| data         |       yes  |      no    | 
| energy       |yes         | no         |

justification:
Material interaction takes place as bar chocolate is transferred THROUGH 1st ,2nd and 3rd subsystem respectively.
The LED signal, Buzzer sound is the data interaction sent to 3rd subsystem to alert the user but no interaction with 2nd subsystem.
The electrical energy is sent to both 2nd subsystem for work to be done. 3 subsystem makes use of ramp

***

SUB SYSTEM 2 : processing

***

|             |         |                  |
|-------------|---------|------------------|
|interaction  | input   |   dispensing     |
|material     |yes      | yes              |
|data         |     no  | no               |
|energy       |      no |              yes |

***

justification:
Material interaction takes place when bar chocolate from subsystem 2 is interacted with 1st and 3rd subsystem.
No data interaction with other subsystems.
rotatory motion is transferred linear motion in conveyor belts by the dc motors.

***

SUB SYSTEM 3: dispensing

***
|           |           |      | 
|-----------|-----------|------|
|interaction|processing |input |
| material  | yes       | yes  |
| data      |      no   | yes  |
| energy    |       yes |  yes |

***

justification:
Material interactions takes place as chocolate is transferred through all the sub systems.
Light, alerting the user is the data interaction with subsystem 1 and no interaction with subsystem 2.
