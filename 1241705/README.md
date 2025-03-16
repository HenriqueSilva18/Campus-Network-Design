# Building 1 #
## 1. Introduction
    This file documents the planning of the Building 2.

### 1.2. Subtitles
![Subtitles](subtitles.png)

## 2. Building Structure
### 2.1. Building Dimensions ### 
    Number of floors: 2
    Area: 40x20 (800 m^2)

### 2.2. Ground Floor ###

### 2.2.1. Floor Layout ###
![floor0.png](floors_layout/floor0.png)

### 2.2.2. Rooms ###

| Rooms  |     Size     |  Area | Outlets |
|:------:|:------------:|:-----:|:-------:|
| 2.0.1  | 8,30 x 3,30  | 27,39 |    6    |
| 2.0.2  | 8,30 x 3,30  | 27,39 |    6    |
| 2.0.3  | 5,80 x 3,30  | 19,14 |    4    |
| 2.0.4  | 5,80 x 3,30  | 19,14 |    4    |
| 2.0.5  | 10,00 x 5,00 | 50,00 |   10    |
| 2.0.6  | 8,50 x 11,00 | 93,50 |    5    |
| 2.0.7  | 8,50 x 11,00 | 93,50 |    5    |
| 2.0.8  | 8,60 x 3,30  | 28,38 |    6    |
| 2.0.9  | 8,60 x 3,30  | 28,38 |    6    |
| 2.0.10 | 4,70 x 3,30  | 15,51 |    4    |
| 2.0.11 | 3,50 x 3,30  | 11,55 |    0    |

### 2.2.3 Details of the floor ###

The only network outlets required in the rooms 2.0.6 and 2.0.7 are five, near each floor cable passageway.
Room 2.0.11 is a storage area, there are no outlets required.

### 2.3. First Floor ###
### 2.3.1. Floor Layout ###
![floor1.png](floors_layout/floor1.png)

### 2.3.2. Rooms ###

| Rooms  |     Size     |  Area  | Outlets |
|:------:|:------------:|:------:|:-------:|
| 2.1.1  | 7,00 x 3,80  |  26,60 |    6    |
| 2.1.2  | 7,00 x 3,60  |  25,20 |    6    |
| 2.1.3  | 7,00 x 3,60  |  25,20 |    6    |
| 2.1.4  | 7,00 x 3,60  |  25,20 |    6    |
| 2.1.5  | 7,00 x 3,60  |  25,20 |    6    |
| 2.1.6  | 2,50 x 6,90  |  17,25 |    4    |
| 2.1.7  | 4,40 x 6,90  |  30,36 |    6    |
| 2.1.8  | 4,40 x 6,90  |  30,36 |    6    |
| 2.1.9  | 4,40 x 6,90  |  30,36 |    6    |
| 2.1.10 | 4,40 x 6,90  |  30,36 |    6    |
| 2.1.11 | 4,40 x 6,90  |  30,36 |    6    |
| 2.1.12 | 1,60 x 6,90  |  11,04 |    0    |
| 2.1.13 | 2,50 x 6,90  |  17,25 |    4    |
| 2.1.14 | 4,40 x 6,90  |  30,36 |    6    |
| 2.1.15 | 6,60 x 6,90  |  45,54 |   10    |


### 2.3.3 Details of the floor ###

There are no required network outlets in rooms 2.1.12.

## 3. Outlets and  Acess Points ###
    We assumed that this building will be used by a large number of people, so we designed the network to support a large an equaly large number of devices simultaneously.
    The number of devices that the network support simultaneously can be increased by upgrading the model of the acess points or adding more acess points.
    In this project, we chose a model that supports up to 30 devices.
    Please note that adding more access points may change the layout and configuration of the rest.
### 3.1. Outlets ###
#### 3.1.1. Overview ####
| Floor  | Outlets |
|:------:|:-------:|
| Ground |   56    | 
| First  |   84    |
   
### 3.2. Acess Points ###
#### 3.2.1. Overview ####

| Floor  | Access Points |
|:------:|:-------------:|
| Ground |       2       |
| First  |       2       |

#### 3.2.2. Configuration ####
    All the acess points are placed in the cealing.
    The range of every access point is configured to be around 25-30 meters.

## 4. Cross-Connections ##

### 4.1. Location ###

#### 4.1.1. Intermediate Cross-Connect (ICC) #### 
    Only one ICC is needed for this building.
    The intermidiate cross-connect for this building is located in the room 2.0.11 (storage room in the ground floor).
    For this to be possible, the optical fiber comming from the outside the building is beeing conducted to this room via underground cable passageways.

#### 4.1.2. Horizontal Cross-Connects (HCCs) ####
    Only 2 HCCs are needed in this building, 1 per floor.
    In the ground floor it is located in the room 2.0.11 and in the first floor, it is right above in room 2.1.12.


### 4.2. Patch Panels ###

| Floor  | Outlets + APs | 24 ports Patch Panels | Switches |      Racks      |
|:------:|:-------:|:---------------------:|:--------:|:---------------:|
| Ground |   56    |           4           |    4     | (4+4) * 2 = 16U |
| First  |   84    |           4           |    4     | (4+4) * 2 = 16U |

## 5. Cables ##
### 5.1. Layout ###
    Each connection to a outlet ou a acess point is a distinct cable. 
    Each one of these cables come directly from the floor's respective HCC.
#### 5.1.1. Ground Floor ####
![floor0all.jpg](floors_final/floor0all.jpg)

#### 5.1.2. First Floor ####
![floor1all.png](floors_final/floor1all.png)

### 5.2. Types ###
    Optical fiber is only used to conduct the signal from outside to the ICC and from the ICC to each HCC.
    The rest of the cables are used to make the connection from the HCC to the outlets and the access points.
    The type of the cables was determined to be Monomode Optical Fiber and Cat7 Coper Cables.

## 6. Inventory ##
### 6.1. Overview ###
| Floor  | Outlets | Access Points |  CP | HCC | ICC | Copper Cable (m) | Optical Fiber Cable (m) |
|:------:|:-------:|:-------------:|:---:|:---:|:---:|:----------------:|:-----------------------:|
| Ground |   56    |       2       |  0  |  1  |  1  |     2105,30      |           7,00          |
| First  |   84    |       2       |  0  |  1  |  0  |     3403,20      |           1,50          |
| Total  |  140    |       4       |  0  |  2  |  1  |     5508,50      |           8,50          |