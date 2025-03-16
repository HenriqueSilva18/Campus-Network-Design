# Building 1 #
## 1. Introduction
    This file documents the planning of the Building 1.

### 1.2. Subtitles ###
![Subtitles](./subtitles.png)

## 2. Campus Backbone ##

### 2.1. Layout ###
![Campus_Backbone](./campus backbone/campus-backbone-empty.png)

### 2.2. Cabling ###
![Campus_Backbone_Cabling](./campus backbone/campus-backbone-cables.png)

    The total length of cabling required for the campus backbone is 1,530.36 meters of single-mode optical fiber.
    To ensure redundancy in the backbone connections, two separate cables were installed, each following a different route between the MCC and the        ICCs of the three buildings.
    This setup guarantees network continuity even if one of the paths experiences interference.
    The table below outlines the cable length needed for each connection between the buildings.
    As we are just 3 colaborators we didn't consider building 4.


| Building | Path 1 (m) | Path 2 (m) | Optical Fiber Cable (m) |
|:--------:|:----------:|:----------:|:-----------------------:|
|  1 -> 2  |    95,45   |    669,73  |           765,18        |
|  1 -> 3  |    412,9   |    352,28  |           765,18        |


## 3. Building Structure ##
### 3.1. Building Information ###
    This building holds the datacentre (room 1.1.3), it will also house the main cross-connect for the 
    structured cabling system. Both floors have wireless LAN coverage (Wi-Fi).

    Number of floors: 2
    Area: 20x20 (400 m^2)

### 3.2. Ground Floor ###
    The ground floor has an underfloor cable raceway connected to the external technical ditch. 
    Access to the underfloor cable raceway is available at points marked over the plan at the image below. Also, cable
    passageways to the above floor are available.
    The ceiling height on this floor is 4 meters

### 3.2.1. Floor Layout ###

![Floor_Ground](./ground floor/ground-floor-empty.png)

### 3.2.2. Rooms ###

| Rooms  |  Size     | Area | Outlets |
|:------:|:---------:|:----:|:-------:|
| 1.0.1  | 3,3 x 5,3 | 17,5 |    4    |
| 1.0.2  | 3,3 x 5,3 | 17,5 |    4    |
| 1.0.3  | 3,3 x 5,3 | 17,5 |    4    |
| 1.0.4  | 3,6 x 5,3 | 19,1 |    4    |
| 1.0.5  | 6,3 x 7,8 | 49,1 |   10    |
| 1.0.6  | 6,3 x 4,8 | 30,2 |    8    |
| 1.0.7  | 6,3 x 7,8 | 49,1 |   10    |


### 3.3. First Floor ###
    The ceiling height on this floor is 3 meters, however there’s a removable dropped ceiling, placed 2.5
    meters from the ground, covering the entire floor.
    This floor has no underfloor cable raceways.

### 3.3.1. Floor Layout ###

![Floor_1](./floor1/floor1-empty.png)

### 3.3.2. Rooms ###

| Rooms  |   Size     | Area | Outlets |
|:------:|:---------: |:----:|:-------:|
| 1.1.1  |  3,9 x 7,8 | 30,5 |    8    |
| 1.1.2  |  3,9 x 7,8 | 30,5 |    8    |
| 1.1.3  | 12,7 x 7,8 | 99,1 |    0    |
| 1.1.4  |  6,4 x 4,9 | 31,4 |    8    |
| 1.1.5  |  6,4 x 7,6 | 48,7 |    10   |


    Room 1.1.3 (Data Centre requires 0 network outlets)


## 4. Network Outlets and Access Points ###

As the access point range is 30 meters, I decided to use only one on each floor of the building, considering that it is 20 x 20, with 1 on each floor being more than enough to meet the building's needs.


### 4.1. Network Outlets ###
#### 4.1.1. Overview ####

| Floor  | Outlets |
|:------:|:-------:|
| Ground |   44    |
| First  |   34    |


#### 4.1.2. Configuration ####
    For each 10 squared meters there should be installed 2 network outlets.
    No outlets are necessary in common areas neither in Data Centre (floor 1).


### 4.2. Access Points ###
#### 4.2.1. Overview ####

| Floor  | Access Points |
|:------:|:-------------:|
| Ground |       1       |       
| First  |       1       |  

#### 4.2.2. Configuration ####

    Both access points are placed in the ceiling, in the ground floor the access point is visible in the ceilor of room 1.0.6 and in the floor 1, the access point is not visible because it is in the removable dropped ceiling, placed 2.5 meters from the ground.
    The radius of every access point is configured to be around 30 meters.

## 5. Cross-Connections ##

    The project considers optimized pathways to avoid excessively long cables.
    The fiber optic lengths are compatible with the infrastructure, ensuring efficient distribution.

### 5.1. Location ###

#### 5.1.1. Intermediate Cross-Connect (ICC) #### 
    Only one ICC is needed for this building.
    The intermediate cross-connect for this building is located in the room 1.1.3.
    For this to be possible, the optical fiber coming from the outside the building is being conducted to this room via underground cable passageways.

#### 5.1.2. Horizontal Cross-Connects (HCCs) ####
    Only 2 HCCs are needed in this building, 1 per floor.
    In the ground floor it's located in the room 1.0.5 and in the first floor, it's right above, in room 1.1.3.

#### 5.1.3. Main Cross-Connect (MCC) ####
    The MCC was installed on floor 1, in the datacentre.
    All fiber optic cables coming from other buildings connect to the MCC.


## 6. Cables ##
### 6.1. Layout ###
#### 6.1.1. Ground Floor ####

![Cables_Ground_Floor](./ground floor/ground-floor-cables-outlets-aps.png)

#### 6.1.2. First Floor ####

![Cables_Floor1](./floor1/floor1-cables-outlets-aps.png)


### 6.2. Types ###
    Optical fiber cables were used on the backbone cabling system.
    The copper cables are used to make the connection from the HCC to the outlets and access points.
    The type of the cables was determined to be Monomode Optical Fiber and Cat7 Coper Cables.


### 6.3. Length ###
#### 6.3.1. Ground Floor ####
    Overall in the ground floor we used 355,8 meters of Cooper Cable

    
    | Room  | Copper Cable | Optical Fiber Cable |
    |:-----:|:------------:|:-------------------:|
    | 1.0.1 |     21,13    |          0          |
    | 1.0.2 |     7,59     |          0          |
    | 1.0.3 |     58,8     |          0          |  
    | 1.0.4 |     43,91    |          0          |
    | 1.0.5 |     63,83    |          2          |
    | 1.0.6 |     63,13    |          0          |
    | 1.0.7 |     97,36    |          0          |
    | TOTAL |     355,8    |          2          |

#### 6.3.2. Floor 1 ####

    Overall in the floor 1 we used 367,94 meters of Cooper Cable 

    | Room  | Copper Cable | Optical Fiber Cable |
    |:-----:|:------------:|:-------------------:|
    | 1.0.1 |     62,74    |          0          |
    | 1.0.2 |     167,66   |          0          |
    | 1.0.3 |       0      |          2          |  
    | 1.0.4 |     71,23    |          0          |
    | 1.0.5 |     66,22    |          0          |
    | TOTAL |     367,94   |          2          |


## 7. Consolidation Point ##
    We used 2 consolidation points for each floor
    In the first floor , i used one to attend 1.1.4 & 1.1.5 rooms and one to attend 1.1.1 & 1-1.2
    In the ground floor, i used one to attend 1.0.2 & 1.0.3 rooms and one to attend 1.0.5 & 1.0.6
    I used it because of the big density of outlets in that areas

## 8. Patch Panels ##
    
| Floor  | Outlets | 24 ports Patch Panels | 48 ports Patch Panels | Switches 48p |        Total         |
|:------:|:-------:|:---------------------:|:---------------------:|:------------:|:--------------------:|
| Ground |   44    |          2            |           0           |     1        |          8U          |
| First  |   34    |          0            |           1           |     1        |          8U          |

(Number of U for Patch Panels+Number of U for Switches) × 2

Ground Floor:

Patch Panels: 2U (two 24-port patch panels, each occupying 1U)
Switches: 2U (one 48-port switch, occupying 2U)
Total Required Space:
(2U+2U)×2=8U

First Floor:
Patch Panels: 2U (one 48-port patch panel, occupying 2U)
Switches: 2U (one 48-port switch, occupying 2U)
Total Required Space:

(2U+2U)×2=8U

Since commercially available rack sizes start at 6U, and the calculated requirement is 8U, we must select the next available size, typically 12U, to allow for future expansion. This ensures that the structured cabling infrastructure remains scalable and adaptable for additional network equipment in the future.



## 9. Inventory ##

| Floor  | Outlets | Access Points | MCC | HCC | ICC | Copper Cable (m) | Optical Fiber Cable (m) | CP |
|:------:|:-------:|:-------------:|:---:|:---:|:---:|:----------------:|:-----------------------:|:--:|
|Backbone|    -    |       -       |  -  |  -  |  -  |        -         |         1,530.36        |  - |
| Ground |   44    |       1       |  0  |  1  |  0  |      355,8       |            2            |  2 |
| First  |   34    |       1       |  1  |  1  |  1  |      367,94      |            2            |  2 |
