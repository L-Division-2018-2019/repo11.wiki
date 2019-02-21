### Problem definition 

Design a robot which can collect the wastes like plastic, organic and wet materials on the surface of sand, which should 
be safe enough to use and  it should be portable. The robot should not exceed the cost of 5000 rupees, which can work for at least 3 hours when fully charged, it can be controlled by an individual and the robot is controlled by wireless means like Bluetooth .The device should destroy the litter collected,the wireless connection should have a wide range of 10 meters and it should create an even level surface of sand at the end of cleaning.



### 1. Black Box representation




INPUT|OUTPUT
-|-
1)Electrical Energy|Mechanical work
2)Data|Build wireless connection
3)Garbage|Destroyed and compressed Garbage




![](http://i64.tinypic.com/2lu9ds6.png)






### 2.List of main functions of a system



1) Build a wireless connection between robot and the controller.

2) Collection of the litter from the shore of the beach.

3) Destroy the waste collected in the robot.

4) Make a even level surface of sand after collecting the garbage.

5)After the garbage collector is filled the machine will indicate the user by blinking an led light.



### 3.Functional tree



![](http://i63.tinypic.com/efjwww.png)


### 4.User Interaction-System Behavior table


  
### 4.1 Building Wireless connection


Steps|User action|System Behavior
-|-|-
1).|Switch on the batteries of both mobile and robot|
2).|Sending signal|
3).|                         |Accept the  signal
4).|                         |Confirm the signal
5).|                         |Wireless connection built



### 4.2 Collecting the Garbage


Steps|User action|System Behavior
-|-|-
1).|Send the signal to switch on the machine|
2).|                                              |Accept the signal sent
3).|                                              |Confirm the signal received
4).|                                              |Start collecting the trash
5).|Send the signal for motion of the machine     |
6).|                                              |Accept the signal sent
7).|                                              |Confirm the signal received
8).|                                              |Collection of the garbage and sent to destruction box
9).|Send the signal to switch off the trash cleaning machine|
10).|                                              |Accept the signal sent
11).|                                              |Confirm the signal received




### 4.2 Destruction of the Garbage


Steps|User action|System Behavior
-|-|-
1).|Send the signal to switch on the machine for crushing|
2).|                                              |Accept the signal sent
3).|                                              |Confirm the signal received
4).|                                              |Revolving of crushing 
5).|                                              |Destruction of the trash
9).|Send the signal to switch off the machine of crushing|
10).|                                              |Accept the signal sent
11).|                                              |Confirm the signal received
12).|                                              |Blink the light once the garbage bin is full
13).|Remove the Garbage manually



### 5.Glass box represntstion



![](http://i63.tinypic.com/2ytv09j.jpg)





### 6.Morphological chart


Functions|Means|Means|Means
-|-|-|-
1)Motion of the machine|Using conveyor belt mechanism ![](https://3dexport.com/items/2015/06/23/390680/102209/military_tank_tracks_and_wheels_3d_model_c4d_max_obj_fbx_ma_lwo_3ds_3dm_stl_1291988.jpg) |Triangle wheels ![](https://hips.hearstapps.com/hmg-prod.s3.amazonaws.com/images/three-wheel-1530020692.png?resize=480:*)|Wide tyres![](http://image.trucktrend.com/f/25981018+re0+ar0+st0/0911st_12_%2Bwide_wheels_and_tires_buyers_guide%2Bradial_tire.jpg)
2)Collection of trash|Using Conveyor belt![](http://www.beachcleaner.com/uploads/5/8/9/9/5899959/giphy-2_orig.gif)![](https://www.groupact.com/images/waste-management-industry.jpg)|Using mesh connecting it to machine![](https://banner2.kisspng.com/20180617/qsv/kisspng-combing-tool-sand-rake-irrigation-5b26eb4c756a57.797132891529277260481.jpg)![](https://i.ytimg.com/vi/5NMoOhiA9lk/maxresdefault.jpg)|Using vaccum cleanner ![](https://www.bigbrute.ie/thumbnail.ashx?w=225&p=files/woodworkers-ireland-big-brute-warehouseman-_3.jpg)
3)Wireless connection|Bluetooth connection![](https://maker.pro/storage/xGHSPgr/xGHSPgrXjdGGHNqMCWlWXsEj4xZYhZdxlYnJ1ONB.jpeg)|R.F Control![](https://image.made-in-china.com/43f34j00QJMTGazImuqU/12V-Multi-Channel-RF-Remote-Control-RGB-LED-Controller.jpg)| Hand jesture mechanism ![](https://i.ytimg.com/vi/rejZmqRrKMc/maxresdefault.jpg)  
4)Destroying Waste|Using blades![](http://www.intcorecycling.com/pics/crusher-blade-151027.jpg)|Using Crushers![](https://i.ytimg.com/vi/7aoc8tOvbwI/maxresdefault.jpg)|Using garbage compactor![](https://i.ytimg.com/vi/L-SHtNHkUk8/maxresdefault.jpg)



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

![](http://i63.tinypic.com/auxzs1.jpg)
