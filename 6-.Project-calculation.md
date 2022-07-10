##  Material Required
### 1. Acrylic sheet for the support :-  
 - Density &rho;=1.5-1.19 g/cm<sup>3
### 2. Material used to deshell : Steel:-
 - Crusher or pressure bars for deshelling of nut   
 - Number of pressure bar required=2  
 - Density of steel &rho;=7.85 g/cm<sup>3   
### 3. Actuator :-
 - DC Motor of 12 V with current of 300 mA     
 - Number of DC Motor required =2
## Power Calculation:-

|  For 5V    |  For 12V   |
|------------|------------|
|Arduino mega= 1|DC motor =2|
|200mA*1|60rmp*2|
|sensor/actuators/drivers*3|DC motor*2|
|200mA* 1 + 100mA* 3=500mA|2*300mA=600mA|
|Factory of safety=1.5|Factory of safety=1.5|
|500mA*1.5=750mA|600mA*1.5=900mA|
|750mA @ 5V= 1A @ 5V|900mA @ 12V =1A @ 12V|
## Selection of Adaptor
After performing the calculation we conclude that we require two DC motors of 60rmp of 12V each and for power requirements, we need one adaptor of 1A @ 12V and another adaptor of 1A @ 5V.
