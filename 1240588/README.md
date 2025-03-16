# Building 3 #
## 1. Introduction
    This file documents the planning of the Building 3.

### 1.2. Subtitles
![Subtitles](images/subtitles.png)

## 2. Building Structure
### 2.1. Building Dimensions ### 
    Number of floors: 2
    Area: 30x30 (900 m^2)

### 2.2. Ground Floor ###

### 2.2.1. Floor Layout ###
![floor_ground-limpo.png](images/ground/floor_ground-limpo.png)

### 2.2.2. Rooms ###

| Rooms  |     Size     |  Area | Outlets |
|:------:|:------------:|:-----:|:-------:|
| 3.0.1  | 8,60 x 7,50  | 64,50 |    2    |
| 3.0.2  | 8,95 x 7,50  | 67,50 |    2    |
| 3.0.3  | 11,45 x 7,50 | 85,88 |    2    |
| 3.0.4  | 6,73 x 7,25  | 47,79 |   10    |
| 3.0.5  | 6,73 x 3,39  | 22,81 |    6    |
| 3.0.6  | 6,73 x 3,39  | 22,81 |    6    |
| 3.0.7  | 6,73 x 3,39  | 22,81 |    6    |
| 3.0.8  | 6,73 x 3,39  | 22,81 |    6    |
| 3.0.9  | 6,70 x 3,39  | 22,71 |    6    |
| 3.0.10 | 6,70 x 3,39  | 22,71 |    6    |
| 3.0.11 | 6,70 x 3,39  | 22,71 |    6    |
| 3.0.12 | 6,70 x 3,39  | 22,71 |    6    |
| 3.0.13 | 6,70 x 3,39  | 22,71 |    6    |
| 3.0.14 | 3,39 x 2,54  | 8,61  |    0    |
| 3.0.15 | 3,39 x 4,20  | 14,24 |    4    |

### 2.2.3 Details of the floor ###

The only network outlets required in the rooms 3.0.1, 3.0.2 and 3.0.3 are two, near each floor cable passageway.
Room 3.0.14 is a storage area, there are no outlets required.

### 2.3. First Floor ###
### 2.3.1. Floor Layout ###
![floor_first-limpo.png](images/first/floor_first-limpo.png)

### 2.3.2. Rooms ###

| Rooms  |     Size     |  Area  | Outlets |
|:------:|:------------:|:------:|:-------:|
| 3.1.1  | 29,50 x 7,52 | 221,84 |    0    |
| 3.1.2  | 5,30 x 3,63  |  19,24 |    4    |
| 3.1.3  | 5,30 x 3,41  |  18,07 |    4    |
| 3.1.4  | 5,30 x 3,41  |  18,07 |    4    |
| 3.1.5  | 5,30 x 3,42  |  18,13 |    4    |
| 3.1.6  | 5,30 x 3,42  |  18,13 |    4    |
| 3.1.7  | 5,30 x 3,42  |  18,13 |    4    |
| 3.1.8  | 2,00 x 7,05  |  14,10 |    0    |
| 3.1.9  | 5,30 x 3,63  |  19,24 |    4    |
| 3.1.10 | 5,30 x 3,63  |  19,24 |    4    |
| 3.1.11 | 5,30 x 3,42  |  18,13 |    4    |
| 3.1.12 | 5,30 x 3,42  |  18,13 |    4    |
| 3.1.13 | 5,30 x 3,37  |  17,86 |    4    |
| 3.1.14 | 5,30 x 3,37  |  17,86 |    4    |
| 3.1.15 | 5,30 x 3,42  |  18,13 |    4    |
| 3.1.16 | 5,30 x 3,42  |  18,13 |    4    |
| 3.1.17 | 5,30 x 3,38  |  17,91 |    4    |
| 3.1.18 | 5,30 x 3,38  |  17,91 |    4    |
| 3.1.19 | 5,30 x 3,42  |  18,13 |    4    |
| 3.1.20 | 5,30 x 3,42  |  18,13 |    4    |

### 2.3.3 Details of the floor ###

There are no required network outlets in rooms 3.1.1 and 3.1.8.

## 3. Outlets and  Acess Points ###
    We assumed that this building will be used by a large number of people, so we designed the network to support a large an equaly large number of devices simultaneously.
    The number of devices that the network support simultaneously can be increased by upgrading the model of the acess points or adding more acess points.
    In this project, we chose a model that supports up to 30 devices.
    Please note that adding more access points may change the layout and configuration of the rest.
### 3.1. Outlets ###
#### 3.1.1. Overview ####
| Floor  | Outlets |
|:------:|:-------:|
| Ground |   74    | 
| First  |   72    |
   
### 3.2. Acess Points ###
#### 3.2.1. Overview ####

| Floor  | Access Points |
|:------:|:-------------:|
| Ground |       1       |
| First  |       2       |

#### 3.2.2. Configuration ####
    All the acess points are placed in the cealing.
    The range of every access point is configured to be around 25-30 meters.
#### 3.2.3 Location ####
##### 3.2.1. Ground Floor #####
![floor_ground-aps.png](images/ground/floor_ground-aps.png)

##### 3.2.2. First Floor #####
![floor_first-aps.png](images/first/floor_first-aps.png)

## 4. Cross-Connections ##

### 4.1. Location ###

#### 4.1.1. Intermediate Cross-Connect (ICC) #### 
    Only one ICC is needed for this building.
    The intermidiate cross-connect for this building is located in the room 3.0.14 (storage room in the ground floor).
    For this to be possible, the optical fiber comming from the outside the building is beeing conducted to this room via underground cable passageways.

#### 4.1.2. Horizontal Cross-Connects (HCCs) ####
    Only 2 HCCs are needed in this building, 1 per floor.
    In the ground floor it is located in the room 3.0.14 and in the first floor, it is right above in room 3.1.8.

#### 4.1.3. Consolidation Point (CP) ####
    It was needed 1 CP in the first floor due to high density of outlets, it is located above ceiling.

#### 4.1.3.1 Ground Floor ####
![floor_ground-connectors%26optical.png](images/ground/floor_ground-connectors%26optical.png)

#### 4.1.3.2 First Floor ####
![floor_first-connectors%26optical.png](images/first/floor_first-connectors%26optical.png)

### 4.2. Patch Panels ###

| Floor  | Outlets + APs | 24 ports Patch Panels | Switches |      Racks      |
|:------:|:-------------:|:---------------------:|:--------:|:---------------:|
| Ground |      75       |           4           |    4     | (4+4) * 2 = 16U |
| First  |      74       |           4           |    4     | (4+4) * 2 = 16U |

## 5. Cables ##
### 5.1. Layout ###
    Each connection to a outlet ou a acess point is a distinct cable. 
    Each one of these cables come directly from the floor's respective HCC.
#### 5.1.1. Ground Floor ####
![floor_ground-cables&outlets&aps.png](images/ground/floor_ground-all.png)

#### 5.1.2. First Floor ####
![floor_first-cables&outlets&aps.png](images/first/floor_first-all.png)

### 5.2. Types ###
    Optical fiber is only used to conduct the signal from outside to the ICC and from the ICC to each HCC.
    The rest of the cables are used to make the connection from the HCC to the outlets and the access points.
    The type of the cables was determined to be Monomode Optical Fiber and Cat7 Coper Cables.

## 6. Inventory ##
### 6.1. Overview ###
| Floor  | Outlets | Access Points |  CP | HCC | ICC |  Copper Cable (m) | Optical Fiber Cable (m) |
|:------:|:-------:|:-------------:|:---:|:---:|:---:|:-----------------:|:-----------------------:|
| Ground |    74   |       1       |  0  |  1  |  1  |      2532,93      |          60,82          |
| First  |    72   |       2       |  1  |  1  |  0  |       949,62      |           0,56          |
| Total  |   146   |       3       |  1  |  2  |  1  |      3482,55      |          61,38          |