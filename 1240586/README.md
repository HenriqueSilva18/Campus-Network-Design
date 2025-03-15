# Building 1 #
## 1. Introduction
    This file documents the planning of the Building 1.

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

![Floor_Ground](./Ground Floor/ground-floor-empty.png)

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

![Floor_1](./Floor 1/floor1-empty.png)

### 3.3.2. Rooms ###

| Rooms  |   Size     | Area | Outlets |
|:------:|:---------: |:----:|:-------:|
| 1.1.1  |  3,9 x 7,8 | 30,5 |    8    |
| 1.1.2  |  3,9 x 7,8 | 30,5 |    8    |
| 1.1.3  | 12,7 x 7,8 | 99,1 |    20   |
| 1.1.4  |  6,4 x 4,9 | 31,4 |    8    |
| 1.1.5  |  6,4 x 7,6 | 48,7 |    10   |
