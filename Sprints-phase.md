# Subsystem 1
## Loading and sensing
-------------------------------------------------------------------------------------
### Fabrication plan
Part|Custom made or hand Crafted part|Type of material Fabrication Process needed|FabricationProcess needed|Approx. time 
----|---------|------------|--------|---------
1.|‘U’ Shaped part for holding colour sensor And funnel.|Acrylic Sheet|Cutting and bending into ‘U’ shape.|2 hrs.
2.|Bulk to single input.|Acrylic Sheet|Circular cutting  and making holes of candy size.|1 day.

-------------------------------------------------------------------------------------
## Interaction aspect 
### Loading and sensing

   .      |Object movement|Segregate and sorting
----------|------------|-------------
Energy interaction|1 |0
Data interaction|1 |1         
Material interaction|1 |0            
Spatial interaction| 1|0  

Explanation--Subsystem 1 includes loading and sorting of object that has to be sorted .There is energy,data,material and spatial interaction between subsystem 1 and 2 because after loading and storing ,object will be moved to conveyor belt.
 
## Program   

![](https://user-images.githubusercontent.com/47111023/56473710-9769c080-648c-11e9-8e19-002420a55376.PNG)
![](https://user-images.githubusercontent.com/47111023/56474738-8aa09900-649b-11e9-8c97-c4e59b81ae22.JPG)

## Subsystem 2

## Object movement
--------------------------------------------------
### Fabrication Plan
Part|Custom made or hand Crafted part|Type of material Fabrication Process needed|FabricationProcess needed|Approx. time 
----|---------|------------|--------|---------
1.|Body of conveyer belt.|Aluminium sheet.|Cutting in proper shape with accurate dimensions and making holes.|1 day.

-------------------------------------------------------

## Interaction details
### Object movement
   .      |Loading and sensing|Segregate and sorting
----------|------------|-------------
Energy interaction|1 |0
Data interaction|1 |1         
Material interaction|1 |1            
Spatial interaction| 1|1
Explaination--Subsystem 2 includes the movement of candies,So it will be having material interaction with both subsystem 1 and 3.There will be also data interaction between subsystem 2 and subsystem 1 and 3.

### Program
![](https://user-images.githubusercontent.com/47111023/56474690-ba9b6c80-649a-11e9-8583-4c8555f52029.JPG)

## Subsystem 3
## Segregate and sorting 
### Fabrication plan
Part|Custom made or hand Crafted part|Type of material Fabrication Process needed|FabricationProcess needed|Approx. time 
----|---------|------------|--------|---------
1.|Storing Unit.|Foam sheet.|Making cuboidal shapes .|2 hrs

## Interaction details
### segregate and sorting
   .      |Loading and sensing|Object movement
----------|------------|-------------
Energy interaction|0 |0
Data interaction|1 |1         
Material interaction|0 |1            
Spatial interaction| 0|1
Explanation--AS the sensor will sense the candy color in subsystem 1 and according to the color sorting will take place so there will be a data interaction between subsystem1 and subsystem3.And there will also be material and spatial interaction between subsystem 2 and 3.
## Program
![](https://user-images.githubusercontent.com/47111023/56474754-d05d6180-649b-11e9-92fe-1e29a2f144b5.JPG)
![](https://user-images.githubusercontent.com/47111023/56474764-ff73d300-649b-11e9-9037-9748820794a7.JPG)



# 3D model of combined subsystems
![](https://user-images.githubusercontent.com/47111023/57294507-81433d80-70e5-11e9-8e83-a25a29b5851a.jpeg)
![](https://user-images.githubusercontent.com/47111023/57294509-843e2e00-70e5-11e9-9e26-18aa347c62ad.jpeg)
![](https://user-images.githubusercontent.com/47111023/57294510-86a08800-70e5-11e9-89d1-6dac031a6788.jpeg)

---------------------------------------------------------------------------------------------------------------
# Funtionality testing plan
## Sprint 1
Functions|Planned inputs for the function|Test procedure for checking function|Expected output|Actual output|Pass/Fail
---------|-------------------------------|------------------------------------|---------------|-------------|-----------
Loading|Manual input are candies and Data input is for servo motor for disc movement|Loading the candies and then running the servo motor program|candies will fall on conveyor belt and servo motor will stop and start again with proper given delay time|candies fell on conveyor belt and servo motor worked accordingly |Pass
Sensing|Fallen candies under the sensor|Candies will come under the sensor and will be sensed according to their color|Candy color will be data output by sensor|Sensor sensed the candy color and Data is correctly stored|Pass

## Sprint 2
Functions|Planned inputs for the function|Test procedure for checking function|Expected output|Actual output|Pass/Fail
---------|-------------------------------|------------------------------------|---------------|-------------|-----------
 Candy movement|Sensed candy|DC motor will control the conveyor and candy will moved furthur|Candy should reach to its respective servo motorand DC motor should stop for a given time moment near the servo|Candy reached the servo motor and DC motor stopped for a given time|PASS

## Sprint 3
Functions|Planned inputs for the function|Test procedure for checking function|Expected output|Actual output|Pass/Fail
---------|-------------------------------|------------------------------------|---------------|-------------|-----------
Sorting|Sensor Data for the working of correct servo motor|Candy will reach its servo motor and servo will push the candy in its compartment|Sensor will come to its original angle and candy will be slided to its compartment|Candy pushed in it compartment and servo came back to its original place|Pass


 







 
 

