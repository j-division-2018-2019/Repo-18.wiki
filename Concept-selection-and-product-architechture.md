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
2|Hygienic|18|Design is Covered from up so and pipe is used so less contact with surrounding air
.|Rugged|8|Design is properly packed with nuts and bolts and it is easy to handle
.|Accuracy|14|There are more than on chances for proper Sensing.More accurate than other design
.|Appearance|12|Design is tidy and has observable working environment for the user 
.|Portability|0|
3|Hygienic|9|Design is not so covering of objet from surrounding dust and hence less hygienic than design 1
.|Rugged|0|Design is difficult to handle as compared to design 2
.|Accuracy|7|There are more chances for proper sensing but less accurate than design 2
.|Appearance|0|Design has complex and untidy environment
.|Portability|-10|It is very difficult to carry this design 
4|Hygienic|18|Design is Covered from up so and pipe is used so less contact with surrounding air
.|Rugged|8|Design is properly packed with nuts and bolts and it is easy to handle
.|Accuracy|7|There are more chances for proper sensing but less accurate than design 2
.|Appearance|6|Design is tidy and has observable working environment for the user 
.|Portability|-5|It is very difficult to carry this design

### Glass box

![capture25](https://user-images.githubusercontent.com/47107871/53484566-20c2cf00-3aaa-11e9-8b30-a57418266546.PNG)


### Identified sub systems list 
sl.no|sub system name
-----|---------------
1|Activation/input
2|Taking candies for Sensing/Sorting
3|storing
4|Deactivation


### Interaction details
Material Interactions: Solids, Liquids and Gases that flow from one sub system to next.

Energy Interactions: Energies that must be transmitted or shielded between sub systems.

Data Interactions: Signals (tactile, acoustic, electrical, visual, etc.) that must be processed
from one sub system to the next.

Spatial Interactions: Geometrical dimensions, degrees of freedom, tolerances and
constraints that must be maintained between the sub systems.

## Sub system 1

   .      |Sub system 2| Sub system 3|Sub system 4|
----------|------------|-------------|------------|
Energy interaction|1 |0|0
Data interaction|1 |0|0          
Material interaction|1 |0|0            
Spatial interaction| 1|0|0  

Explanation-The purpose of the subsystem one is to activate the machine and input of object and after that taking for sensing to subsystem 2,Thus there is material,energy,data and spatial interaction between subsystem 1 and 2.
   
## Sub system 2

   .      |Sub system 1| Sub system 3|Sub system 4|
----------|------------|-------------|------------|
Energy interaction| 1|1|0
Data interaction| 1|0|0          
Material interaction| 1|1|0            
Spatial interaction| 1|1|0  

Explanation--After sensing the object for subsystem 2 will be passed to subsystem 3 for storing , thus there will be a energy and material interaction between subsystem 2 and 3.
## Sub system 3

   .      |Sub system 1| Sub system 2|Sub system 4|
----------|------------|-------------|------------|
Energy interaction| 0|1|1
Data interaction| 0|0|1            
Material interaction|0|1|0            
Spatial interaction| 0|1|0

Explanation--Subsystem 3 include storing of the sensed object to its respective compartment,Thus there is a energy interaction between subsystem 2 and 4 and material/Spatial interaction between subsystem 3 and 2.
  

## Sub system 4

   .      |Sub system 1| Sub system 2|Sub system 3|
----------|------------|-------------|------------|
Energy interaction|0 |0|1
Data interaction| 0|0|1          
Material interaction|0 |0|0            
Spatial interaction| 0|0|0

Explanation--After the sensing,sorting and storing of the object ,last subsystem refers to the deactivation of system.Thus subsystem 4 and subsystem 3 have energy and data interaction .       
