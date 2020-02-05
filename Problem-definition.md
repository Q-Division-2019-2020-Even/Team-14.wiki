# 1.Problem definition
### Need statement: 
A Gaming machine industry wants to create a game that could entertain children which is completely based on the theme of catching the ball.
### 1.1 Question and answer
|Questions|Answer|Objective/Function/Constraint|
|-|-|-|
|1.Should the machine be automatic or manual?|The machine should be semi automatic|Objective|
|2.Machine should be fixed or portable?|The machine should be portable|Objective|
|3.What should be the maximum weight of machine?|Less than 3 kgs|Constraint|
|4.How many balls should be dropped per minute?|At least 20 balls per minute|Constraint|
|5.Should the machine be user friendly?|Yes|Objective|
|6.What are the features are expected?|Machine should have the indicator if the game is completed                               . It should have sensor to sense the ball|Function|
 |7.How much machine can cost?|try to make it within 2000|Constraint|
 |8.What should be the maximum weight of the container?|Less than 2 kgs|Constraints|
|09.What should be the maximum dimension of the ball?|dimension or size is 1.5 inch|Constraints|
|10.Which kind of ball is used?|The plastic ball which is extremely light in weight|Constraints|
|11.How many missed attempts are allowed in the game?|Three|Constraints|
|12.Should the machine be entertaining?|Yes|Objective|
|13.How should the machine interact with the user?|According to the user commands the machine should operate|Function|
|14.What entertainment is expected for the users?|It should be relaxing and less stressful to play|Objective|

### 1.2 Basic Survey and requirements
|Observation from surveys|Requirements |
|-|-|
|1.Weight of the machine|It should be easy to carry and transportable|
|2.Number of operations|Machine should work fine for at least 8 to 10 attempts|
|3.Cost|Machine should be built with a minimum budget|
|4.Number of balls to be dropped|The machine should drop 20 balls per minute|
|5.Materials to be used| Materials used to build must be light weight|
 
### 1.3 Identifying client's objectives
_Step 1:Prepare a list of design objectives .

|sl.no|Objectives|
|-|-|
|01|Machine should be semi automatic|
|02|Machine should be portable|
|03|Machine should be user friendly|
|04|Machine should be operated easily without any complexity|
|05|Machine should be entertaining|
|06|It should be relaxing and less stressful to play|
|07|Stand of the machine should be correct|
****
**Problem definition version 1.1**:-  Design a semi automatic gaming machine ,which is able to drop and catch the ball accurately.It should be portable and user friendly .It should be relaxing and less stressful to play.
***
### 1.4 Identify Constraints
_Step 1_:Prepare a design constraints.


|sl no|Constraints|
|-|-|
|01|Machine should be less weighted|
|02|Dimensions of machine should be less the 450 cubic cm|
|03|Machine should drop at least 20 balls per minute|
|04|Dimension of ball|
|05|Maximum three failed attempts are allowed to continue the game|
|06|Machine should hold one ball at a time|
|07|Machine should be durable for 8 to 10 uses|
|08|Cost of the machine should be within 2000 Rs|

***
**_Problem definition version 1.2_**:-Design a semi automatic gaming machine ,which should be entertaining and which is able to drop and catch the ball accurately,it should be portable and user friendly.Machine must not exceed the size of 400 cubic cm,should be able to catch one ball at a  time,should be able to drop 20 balls per minute,game should continue up to 3 missed attempts,budget to build should not exceed Rs.2000 and it should work accurately and should be light in weight.


***

**_1.5 Establish the functions_**


_Step 1:_Prepare a list of design functions.

|Sl no|Functions|
|-|-|
|1|Holding the container and the ball|
|2|Power supply |
|3|Dropping of ball|
|4|Catching of ball|
|5|Sensing the ball|
|6|Displaying number of attempts|
|07|Storing the ball|
|08|Restoring the ball|
***
**_Problem definition version 1.3:-_ **Design a semi automatic gaming machine ,which is able to drop and catch the ball accurately,it should be portable and user friendly.It should be relaxing and less stressful to play .Machine must not exceed the size of 400 cubic cm,should be able to catch one ball at a  time,should be able to drop 20 balls per minute,game should continue up to 3 missed attempts,budget to build should not exceed Rs.2000 and it should work accurately and should be lighter in weight.Machine should display no of attempts and should sense the ball and display successful and failed number of attempts.



***

## 2.Conceptual Design And Product Architecture
### 2.1 Establishing Functions
     Table 6:List of all identified functions

|Sl no|Functions|
|-|-|
|1|Holding the container and the ball|
|2|Power supply |
|3|Dropping of ball|
|4|Catching of ball|
|5|Sensing the ball|
|6|Displaying number of attempts|
|7|Displaying number of successful and failed attempts|
|8|Move container in the direction of the ball|
|09|Storing the ball|
|10|Restoring the ball|
|11|Game should stop after 3 failed attempts|


### 2.2 Function Tree

![](https://github.com/Q-Division-2019-2020-Even/Team-14/blob/master/Screenshot%20(5).png)


Fig 1:Function tree of catching of ball


### 2.3 Functional Clustering

![](https://github.com/Q-Division-2019-2020-Even/Team-14/blob/master/Screenshot%20(7).png)



### 2.3.1 Sub Systems Identified

1.Ball handling Unit

2.Container Hanldling Unit

3.Interphase unit.

4.Restoring Unit

### 2.4 Establishing Means-Morphological Chart


|sl no|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|-|-|-|-|-|-|
|1|Sensing the ball|Proximity Sensor  ![](https://4.imimg.com/data4/DS/EW/MY-8084665/1-250x250.jpg)      |IR sensor    ![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcRqB9q6BFMwtfl7jnWE9z4BXZ0uBMQogimtKa-i9xbec2g88lkT)|Ultra sonic sensors  ![](https://tse4.mm.bing.net/th?id=OIP.nYtdIn7mDRiAnU_q3ENxSgHaHa&pid=Api&P=0&w=300&h=300)    |Inductive Sensors    ![](http://media.rs-online.com/t_large/F7033739-01.jpg)|
|2|Movement of Container|Conveyer Belt  ![](https://tse1.mm.bing.net/th?id=OIP.kYgzCYjOb8UlrIf_4bXNPAHaHa&pid=Api&P=0&w=300&h=300)|Slide Cranker  ![](https://tse1.mm.bing.net/th?id=OIP.lC1X4vK8M1lmSBIGdELKXQAAAA&pid=Api&P=0&w=229&h=176) |Rope conveyer  ![](https://tse4.mm.bing.net/th?id=OIP.f_mzSAqSZeFgy6Hxy3qElQHaFj&pid=Api&P=0&w=214&h=161)|Servo  motor  ![](https://tse2.mm.bing.net/th?id=OIP.XGSdjc8lNlWC1tXU-1PJqQHaHa&pid=Api&P=0&w=300&h=300)|
|3|Dropping of ball|Slots ![](https://www.oddsonpromotions.com/application/assets/images/contest_img/SP_golf-ball-drop.png)|Holes and sukkers  ![](https://www.picclickimg.com/images/g/XwwAAOSwRUhY9tXq/s-l1600.jpg)|Plunger   ![](https://tse4.mm.bing.net/th?id=OIP.f2t1QeV6QgoKgfVJi6WLZwAAAA&pid=Api&P=0&w=300&h=300)|flippers ![](https://tse1.mm.bing.net/th?id=OIP.0ZS8f_k6AlDkwv0s47IPUwHaGE&pid=Api&P=0&w=193&h=159)|
|4|Storing of ball|Metallic box ![](https://tse1.mm.bing.net/th?id=OIP.9bZOGvPjd6AXACJ7jwjEMwHaHZ&pid=Api&P=0&w=300&h=300)|Slide  ![](https://tse1.mm.bing.net/th?id=OIP.n0dwyP5E2ExzQD69IcsMwAHaEK&pid=Api&P=0&w=284&h=161)|Direct fall  ![](https://tse1.mm.bing.net/th?id=OIP.BXVpl2fkCdj4MBfpPcSYgAAAAA&pid=Api&P=0&w=300&h=300)|Servo motor ![](https://tse4.mm.bing.net/th?id=OIP.lXLClZoF9ePPNkJ3swcoBQHaEv&pid=Api&P=0&w=238&h=153)|
|5|Restoring of ball|Belt/pulley conveyer  ![](https://tse2.mm.bing.net/th?id=OIP.le-1HS6Ukjn4jn1gg2QUPAHaFj&pid=Api&P=0&w=209&h=158)|Motors ![](https://tse2.mm.bing.net/th?id=OIP.XGSdjc8lNlWC1tXU-1PJqQHaHa&pid=Api&P=0&w=300&h=300)|High power Fans ![](https://github.com/Q-Division-2019-2020-Even/Team-14/blob/master/Screenshot%20(17).png)|Slide Cranker Mechanism  ![](https://tse1.mm.bing.net/th?id=OIP.lC1X4vK8M1lmSBIGdELKXQAAAA&pid=Api&P=0&w=229&h=176)|
|6|Process Completion indicator|LCD screen display    ![](https://tse3.mm.bing.net/th?id=OIP.cdb_iajSyHBrgWVmCpEgkwHaHa&pid=Api&P=0&w=300&h=300)|LED indicator  ![](https://tse4.mm.bing.net/th?id=OIP.ukw-P0wNP5pdDhHXWBbVhgHaKA&pid=Api&P=0&w=300&h=300)|Speaker  ![](https://tse3.mm.bing.net/th?id=OIP.4k-Z8Mlodce9g524RIXwjgHaHa&pid=Api&P=0&w=300&h=300)|Buzzer  ![](https://tse4.mm.bing.net/th?id=OIP.An4ZUgY1IpyBOC3MdACAVAHaEv&pid=Api&P=0&w=240&h=155)|



 
***


## 2.5.1 Concept generation

### 2.5.1 Concept 1:


![](https://github.com/Q-Division-2019-2020-Even/Team-14/blob/master/Screenshot%20(10).png)

                                 fig 4:Conceptual Design 1


### 2.5.2 Concept 2


![](https://github.com/Q-Division-2019-2020-Even/Team-14/blob/master/Screenshot%20(18).png)

                               fig 5:Conceptual Design 2

### 2.5.3 Concept 3


![](https://github.com/Q-Division-2019-2020-Even/Team-14/blob/master/Screenshot%20(12).png)

                              fig 6:Conceptual design 3


### 2.5.4 Concept 4

![](https://github.com/Q-Division-2019-2020-Even/Team-14/blob/master/Screenshot%20(21).png)

                         fig 7:Conceptual design 4

## 2.6 Concept Solution
### 2.6.1 Weightage to objective
          Table 7:Assigned weights to objectives

|Sl no|Objectives|Weightages|
|-|-|-|
|1.|Portable|5|
|2.|User friendly|6|
|3.|Entertaining|9|
|4.|Semi automatic|3|
|5.|Easily operated|4|
|6.|Cost|5|


### 2.6.2 Pugh Chart

    Table 8 :Pugh chart

|Objectives|Weightage|Concept 1|Concept 2|Concept 3|concept 4|
|-|-|-|-|-|-|
|User friendly|6|++|+|Datum|-|
|Semi automatic|3|+|+|Datum|++|
|Entertaining|9|+|+|Datum|-|
|Portable|5|0|-|Datum|--|
|Easily operated|4|-|+|Datum|-|
|Cost|5|++|+|Datum|-|
|+Score|-|34|27|0|6|
|-score|-|4|5|0|34|
|Total|-|30|22|0|-28|


###2.6.3 Justification


|Concepts|Objectives|Score Given|Justification|
|-|-|-|-|
|Concept 1|Portable|0|It is portable same like datum|
||User Friendly|++|It can drop and hold the ball efficiently  |
||Entertaining|+|Holding the ball in a container by moving it and restoring the ball is entertaining|
||Semi automatic|+|It works fine with lesser user input|
||Easily operated|-|It requires more force to operate|
||Cost|++|Cost is less|  
|Concept 2|Portable|-|It is not easily portable|
||User Friendly|+|It can drop and hold the ball efficiently,fast and accurate|
||Entertaining|+|Holding the ball in a container by moving it and restoring the ball is entertaining|
||Semi automatic|+|It works fine with lesser user input|
||Easily operated|+|It is easy to operate|
||Cost|+|Cost is comparatively less| 
|Concept 3|Portable|Datum|It is portable |
||User Friendly|Datum|It can drop and hold the ball fast|
||Entertaining|Datum|Holding the ball in a container by moving it and restoring the ball is entertaining|
||Semi automatic|Datum|It works fine with lesser user input|
||Easily operated|Datum|It requires  power to operate|
||Cost|Datum|Cost is comparatively moderate|  
|Concept 4|Portable|-|It is not easily portable |
||User Friendly|-|Restoring the ball is complicated|
||Entertaining|+|Holding the ball in a container by moving it and restoring the ball is entertaining|
||Semi automatic|++|It works fine with very less user input|
||Easily operated|-|It requires  much more force to operate|
||Cost|-|Cost is comparatively more|  

 



                             


### 2.6.4 Selected design


![](https://github.com/Q-Division-2019-2020-Even/Team-14/blob/master/Screenshot%20(10).png)
