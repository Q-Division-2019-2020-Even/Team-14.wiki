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
