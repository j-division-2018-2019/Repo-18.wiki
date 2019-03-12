# Objectives and weightage

## Prioritize and identified objectives
1.Hygienic
2.Rugged
3.Accuracy
4.Appearance 
5.Portability


## Weightage for stated objectives
 Objectives|Weightage
-----------|-----------
Hygienic|9
Rugged|8
Accuracy|7
Appearance|6
portability|5

## PUGH Chart
 Objectives|Weightage|Design 1|Design 2|Design 3|Desgin 4
-----------|---------|--------|--------|--------|---------
 Hygienic|9|Datum|++|+|++
 Rugged|8|Datum|+|0|+
 Accuracy|7|Datum|++|+|+
 Appearance|6|Datum|++|0|+
 Portability|5|Datum|0|--|-
+Score|.|_|52|16|32
-Score|.|_|0|-10|-5
Total|.|_|52|6|27


Selected design-2nd

Design table|Objective|Score given|Justification
------------|---------|-----------|---------------
1|Hygienic|0|datum
.|Rugged|0|datum
.|Accuracy|0|datum
.|Appearance|0|datum
.|Portability|0|datum
2|Hygienic|18|Design is Covered from the top and a pipe is used so that there is less air contact with the candies
.|Rugged|8|Design is properly fixed with nuts and bolts and it is easy to handle
.|Accuracy|14|There are more  chances for proper Sensing and More accurate than other design
.|Appearance|12|Design looks tidy and has a attractive working environment for the user .
.|Portability|0|
3|Hygienic|9|Design doesn't cover the objet from surrounding dust and hence less hygienic than design 1
.|Rugged|0|Design is difficult to handle as compared to design 2.
.|Accuracy|7|There are more chances for proper sensing but less accuracy than design 2.
.|Appearance|0|Design has more complexity and is untidy as compared to design 2.
.|Portability|-10|It is very difficult to maintain this design. 
4|Hygienic|18|Design is Covered from top so and a pipe is used so that there is less air contact with the candies.
.|Rugged|8|Design is properly fixed with nuts and bolts and it is easy to handle.
.|Accuracy|7|There are more chances for proper sensing but less accurate than design 2
.|Appearance|6|Design looks tidy and has a attractive working environment for the user.
.|Portability|-5|It is very difficult to manage this design.

### Glass box

![capture26](https://user-images.githubusercontent.com/47107871/53494992-05b18880-3ac5-11e9-8362-fc5590290835.PNG)


### Identified sub systems list 
sl.no|sub system name
-----|---------------
1|Loading and sensing-Karthik
2|Object movement-Moin
3|Segregate and sorting-Koustav,Nikhil


### Interaction details
Material Interactions: Solids, Liquids and Gases that flow from one sub system to next.

Energy Interactions: Energies that must be transmitted or shielded between sub systems.

Data Interactions: Signals (tactile, acoustic, electrical, visual, etc.) that must be processed
from one sub system to the next.

Spatial Interactions: Geometrical dimensions, degrees of freedom, tolerances and
constraints that must be maintained between the sub systems.

## Loading and sensing

   .      |Object movement|Segregate and sorting
----------|------------|-------------
Energy interaction|1 |0
Data interaction|1 |0          
Material interaction|1 |0            
Spatial interaction| 1|0  

Explanation--Subsystem 1 includes loading and sorting of object that has to be sorted .There is energy,data,material and spatial interaction between subsystem 1 and 2 because after loading and storing ,object will be moved to conveyor belt. 
   
## Object movement

   .      |Loading and sensing| Segregate and sorting
----------|------------|-------------
Energy interaction| 1|1
Data interaction| 1|0          
Material interaction| 1|1            
Spatial interaction| 1|1  

Explanation--After the object is loaded and stored,it will be moved to conveyor belt for sorting and segregation.Thus there is a energy,material and spatial interaction between subsystem 2 and 3 because the object from conveyor belt will go further for segregation and sorting.
## Segregate and sorting

   .      |Loading and sensing| Object movement
----------|------------|-------------
Energy interaction| 0|1
Data interaction| 0|0            
Material interaction|0|1            
Spatial interaction| 0|1

Explanation--Subsystem include segregation and sorting of object .There is energy,material and spatial interaction between subsystem 2 and 3 because after object movement through conveyor belt ,it will be sorted and segregated to its respective compartment.
  
     
