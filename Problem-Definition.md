# PROBLEM DEFINITION
## Need Statement:
Cutting the cellophane tape or band aid tape is the most cumbersome activity if needed to be done for many times. The gift wrapping or band aid wrapping becomes considerably easier if we have an automatic tape dispensing machine.  
  
### 1.1 Question and answer
 
|Question|          Answer         |Objective/Function/Constraint|
|-----------------------|-------------------------|---------------|
|1. machine should be fixed or portable?|The machine should be portable|Objective|
|2. machine should  work automatically or manually ?|Machine must be semiautomatic|Objective|
|3. what about Machine handling and maintenance ?|Machine should be user friendly and easy maintenance|Objective|
|4. what should be the size of the dispenser?|Should not exceed the size of A3 paper|Constarint 
|5. what should be the  maximum weight of the machine|Less than 2Kg|Constraint|
|6. Platform where the machine is used?|daily purpose packing|Objective|
|7. Budget of the dispenser?|Budget range RS3000-4000|Constraints|
|8. Any expected features| (a)The machine should have indicator to indicate dispense completion.                                                                                                           (b)The machine should sense that the dispensed tape is taken or not To avoid tape jam|Function|
|9. how much time you want machine to work?|Dispenser should work at least for one hour | Constraint |



### 1.2 Basic Survey and requirements

|Observation from Surveys|Requirements|
|------------------------|------------|
|1. Weight of the machine | Light weight as much as possible and Should be portable|
|2. No of operations| The machine should work for at least one hour|
|3. Cost|Budget range RS 3000-4000|
|4. Length of tape to be dispensed |of required length specified by user |
|5. Materials to be used| Materials used should protect the equipment , should be light weight|

### 1.3 Identifying Client's Objects 
|Sl.no|Objects|
|-|---------------------------------|
|1|Dispenser should be semiautomatic|
|2|Dispenser should be of standard materials|
|3|dispenser should be portable|
|4|Dispenser should be user friendly|
|5|Dispenser should be of high efficiency| 

**_Problem definition version 1.1:-_** Design a semi-automatic tape dispenser  machine made up of standard materials, which is also portable, user friendly and of high efficiency. 

### 1.4 Identifying the constraints
|Sl.no|Constraints|
|---|-----|
|1|weight of the  Dispenser should not be more than 2Kg|
|2|Machine should work for at least for one hour|
|3|Cost of machine should be between RS 3000-4000|
|4|The machine size should not exceed the size of A3 sheet|

**_Problem definition version 1.2_**:-Design a semi-automatic tape dispenser  machine made up of standard materials, which is also portable, user friendly and of high efficiency. Machine should not exceed the size of A3 sheet, weight should be less than 2Kg. The budget to build the machine should be with in Rs. 4000 and it should work continuously atleast for one hour. 


### 1.5 Establish Functions

List of design functions

|SL. No|Functions|
|-|---------|
|1|Hold the tape|
|2|Rotattion of  the tape|
|3|cut the tape|
|4|Sense the availability of tape|
|5|housing|
|6|Control system|
|7|indication|

**_Problem definition version 1.3:-_** Design a semi-automatic tape dispenser  machine made up of standard materials, which is also portable, user friendly and of high efficiency. Machine should not exceed the size of A3 sheet, weight should be less than 2Kg. The budget to build the machine should be with in Rs. 4000 and it should work continuously atleast for one hour. 
Machine should indicate the user that the dispension is completed and it should not dispense another tape if the tape dispensed earlier isn't taken by the user.


### 2.Conceptual Design and Product Architecture
2.1 Establishing Functions

|SL.NO|Functions|
|-----|---------|
|1|Sense the Tape|
|2|Hold the Tape|
|3|rotate the Tape|
|4|cut the Tape|
|5|Process complete Indication|
|6|Return to original position(blade)|
|7|sense the dispensed tape|
|8|indicate tape availability|

### 2.2 Function Tree 

![function tree](https://github.com/H-Division-2019-2020-Even/Repo-14/blob/master/Screenshot%20(19).png)

### 2.3 Function Clustering

![clustering](https://github.com/H-Division-2019-2020-Even/Repo-14/blob/master/Screenshot%20(20).png)

### 2.3.1 Sub Systems Identified

1.  Tape Handling Unit.

2.  Tape Dispensing Unit.

3.  Cutting mechanism.

4.  Control system.

5.  Casing.
 



|Handle the tape| Cutting mechanism| Control system|Indication|Housing|
|---------------|------------------|---------------|--------------|-------------|
|Hold the tape| Cut the tape|Digital input|System on and off|
|sense the tape| Retain the original position| Rotation of tape| Task completion beep|
|Dispense the tape|Proper grip| Dispense the tape|------------|
|Retain the same|-------------------|--------------------|--------------|
|Configuration|---------------------|--------------------|--------------|



### MORPHOLOGICAL CHART

![MC](https://github.com/H-Division-2019-2020-Even/Repo-14/blob/master/WhatsApp%20Image%202020-02-02%20at%2010.40.51%20PM.jpeg?raw=true)

### 2.5 Concept Generation

2.5.1 Concept 1

![C1](https://github.com/H-Division-2019-2020-Even/Repo-14/blob/master/WhatsApp%20Image%202020-02-02%20at%208.23.34%20PM.jpeg?raw=true)

2.5.2 Concept 2

![C2](https://github.com/H-Division-2019-2020-Even/Repo-14/blob/master/WhatsApp%20Image%202020-02-02%20at%208.24.23%20PM.jpeg?raw=true)

2.5.3 Concept 3

![concept 3](https://github.com/H-Division-2019-2020-Even/Repo-14/blob/master/WhatsApp%20Image%202020-02-02%20at%2010.43.07%20PM.jpeg)

2.5.4 Concept 4
![design 4](https://github.com/H-Division-2019-2020-Even/Repo-14/blob/master/f4e3bef7-a166-470b-8848-14968f605ce4%20(3).jfif)

## 2.6  Concept selection
### weightage to objective

|Sl.No|Objectives|Weightage|
|-----------|------------------|----------------|
|1.|semi-automatic|9|
|2.|User friendly|8 |
|3.|Portability|7|
|4.|Efficiency|6|
|5.|Use of standard materials|5|

### 2.6.2 Pugh Chart
|Objectives|Weightage| Concept 1| Concept 2| Concept 3| Concept 4|
|----------|----------|--------|---------|---------|----------|
|Semi-automatic|9|--|Datum|-|0|
|User friendly|8|0|Datum|-|0|
|Portability|7|+|Datum|+|0|
|Efficiency|6|-|Datum|0|-|
|Use of standard material|5|++|Datum|+|+|
|+Score||17|0|12|5|
|-Score||24|0|17|6|
|Total||-7|0|-5|-1|

### The design selected  is:- concept 2

### 2.6.3 Justification
|Concepts|Objectives|Score given|Justification|
|------------|-------------|----------------|-----------------|
|Concept 1||||
||Semi-automatic|- -|No electrical component is used|
||User friendly|0|As it's basic model, it is available at low prize|
||portability|+|Much components are not used, it is light weight|
||Efficiency|-|If taping process is required for long time then manual work is cumbersome|
||Use of standard materials|++|Less standard materials used|
|Concept 2||||
||Semi-automatic|Datum|It meets the need statement|
||User friendly|Datum|Can dispense the tape efficiently and process completion indication is present|
||portability|Datum|It is portable as single unit|
||Efficiency|Datum|Can be used for long time|
||Use of standard materials|Datum|Limited components are used|
|Concept 3||||
||Semi-automatic|-|Not completely semiautomatic|
||User friendly|-|Absence of indication/indicator|
||portability|+|Less components, less weight;portable|
||Efficiency|0|Can be used for long time|
||Use of standard materials|+|Can be used for long time|
|Concept 4||||
||Semi-automatic|0|It meets the need statement|
||User friendly|0|Can dispense the tape efficiently and process completion indication is present|
||portability|0|It is portable|
||Efficiency|-|Input is more which is reducible|
||Use of standard materials|+|Can be used for long time|

### 2.6.4 Selected Design 
![selected](https://github.com/H-Division-2019-2020-Even/Repo-14/blob/master/WhatsApp%20Image%202020-02-02%20at%208.24.23%20PM.jpeg)