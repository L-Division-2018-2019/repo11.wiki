### Problem definition 

Design a robot which can collect the wastes like plastic, organic and wet materials on the surface of sand, which should 
be safe enough to use and  it should be portable. The robot should not exceed the cost of 5000 rupees, which can work for at least 3 hours when fully charged and it can be controlled by only one individual and the robot will be controlled by wireless means like Bluetooth .The device should destroy the litter collected,the wireless connection should have a wide range of 10 meters and it should create an even level surface of sand at the end of cleaning



### 1. Black Box representation




INPUT|OUTPUT
-|-
1)Electrical Energy|Mechanical work
2)Sending Bluetooth signals|Build wireless connection
3)Garbage|Destroyed and compressed Garbage




![](http://i64.tinypic.com/2lu9ds6.png)






### 2.List of main functions of a system



1) Build a wireless connection between robot and the controller.

2) Collection of the litter from the shore of the beach.

3) Destroy the waste collected in the robot.

4) Manually remove the garbage.

5) Make a even level surface of sand after collecting the garbage



### 3.Functional tree



![](http://i63.tinypic.com/efjwww.png)


### 4.User Interaction-System Behavior table


  
### 4.1 Building Wireless connection


Steps|User action|System Behavior
-|-|-
1).|Switch on the batteries of both mobile and robot|
2).|Send the Bluetooth signal|
3).|                         |Accept the Bluetooth signal
4).|                         |Confirm the Bluetooth signal
5).|                         |Wireless connection built



### 4.2 Collecting the Garbage


Steps|User action|System Behavior
-|-|-
1).|Send the signal to switch on the conveyor belt|
2).|                                              |Accept the signal sent
3).|                                              |Confirm the signal received
4).|                                              |Revolving of conveyor belt
5).|Send the signal for motion of the machine     |
6).|                                              |Accept the signal sent
7).|                                              |Confirm the signal received
8).|                                              |Collection of the garbage and sent to destruction box
9).|Send the signal to switch off the conveyor belt|
10).|                                              |Accept the signal sent
11).|                                              |Confirm the signal received




### 4.2 Destruction of the Garbage


Steps|User action|System Behavior
-|-|-
1).|Send the signal to switch on the blades for crushing|
2).|                                              |Accept the signal sent
3).|                                              |Confirm the signal received
4).|                                              |Revolving of blades
5).|                                              |Destruction of the garbage
9).|Send the signal to switch off the blades of crushing|
10).|                                              |Accept the signal sent
11).|                                              |Confirm the signal received
12).|Remove the Garbage manually



### 5.Glass box represntstion



![](http://i63.tinypic.com/2ytv09j.jpg)





### 6.Morphological chart


INPUT|Designs|Designs|Designs
-|-|-|-
1)Collection of waste|Using Conveyor belt![](http://www.beachcleaner.com/uploads/5/8/9/9/5899959/giphy-2_orig.gif)![](https://www.groupact.com/images/waste-management-industry.jpg)|Using mesh connecting it to machine![](https://banner2.kisspng.com/20180617/qsv/kisspng-combing-tool-sand-rake-irrigation-5b26eb4c756a57.797132891529277260481.jpg)![](https://i.ytimg.com/vi/5NMoOhiA9lk/maxresdefault.jpg)|
2)Controlling device|Bluetooth connection![](https://maker.pro/storage/xGHSPgr/xGHSPgrXjdGGHNqMCWlWXsEj4xZYhZdxlYnJ1ONB.jpeg)|R.F Control![](https://image.made-in-china.com/43f34j00QJMTGazImuqU/12V-Multi-Channel-RF-Remote-Control-RGB-LED-Controller.jpg)|   
3)Destroying Waste|Using blades![](http://www.intcorecycling.com/pics/crusher-blade-151027.jpg)|Using Crushers![](https://i.ytimg.com/vi/7aoc8tOvbwI/maxresdefault.jpg)|Using garbage compactor![](https://i.ytimg.com/vi/L-SHtNHkUk8/maxresdefault.jpg)



 ### 7.Concepts


Desgins|Wireless connections|Collection of garbage|Destruction of garbage
-|-|-|-
1)Design 1|Using bluetooth|Using Conveyor belt|Using Compressing machine
2)Design 2|Using R.F Control|Using Mesh|Using Sharp Blenders
3)Design 3|Using Bluetooth|Using Mesh|Using Compressing Machine
4)Design 4|Using R.F Control|Using Coneyor belt|Using  sharp Blades




### Desgin 1.


![](http://i63.tinypic.com/mineic.jpg)


### Design 2.

![](http://i65.tinypic.com/ve6bg9.jpg)



### Desgin 3.


![](http://i63.tinypic.com/oqetcl.jpg)


### Design 4.

![](http://i65.tinypic.com/2uq278x.jpg)