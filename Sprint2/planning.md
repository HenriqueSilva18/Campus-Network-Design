# Project 1 - Sprint 2 planning #

### 1. Scrum Master: ###
**Henrique Silva(1240588).**

### 2. Backlog: ###
#### 2.1 Class and team ####

Class 2DH and team 5.
As the team only has 3 members, there are not implementations for Building 4 in this project.

| Task  |                                                                                             Task description                                                                                             |          Assignee          |
|:-----:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:--------------------------:|
| T.2.1 | Development of a layer two and layer three Packet Tracer simulation for building 1 , encompassing the campus backbone.  Integration of every member’s Packet Tracer simulation into a single simulation. |  Duarte Machado (1240586)  |
| T.2.2 |                                          Development of a layer two and layer three Packet Tracer simulation for building 2, encompassing the campus backbone.                                           |   Luís Cruz (1241705)    |
| T.2.3 |                                          Development of a layer two and layer three Packet Tracer simulation for building 3, encompassing the campus backbone.                                           | Henrique Silva (1240588) |

### 3. Technical decisions ###
#### 3.1. Packet Tracer Version ####

8.2.2.0400

#### 3.2. IP's and VLAN's ####

- **IPv4 address space:** 10.24.80.0/20


- **ISP router’s IPv4 node address:** 87.5.127.218/30


- **VLANIDs range:** 384 – 405

| Building | VLANID range |    
|:--------:|:------------:|
|    1     |  393 - 398   | 
|    2     |  399 - 403   |   
|    3     |  404 - 408   |


| Building |    Subnet    |     Mask      |
|:--------:|:------------:|:-------------:|
|    1     |  10.24.80.0  | 255.255.252.0 |
|    2     |  10.24.84.0  | 255.255.252.0 |
|    3     |  10.24.88.0  | 255.255.252.0 |


| Building | Vlan Id |   Name    | Nodes |       Ip        |       Mask        |
|:--------:|:-------:|:---------:|:-----:|:---------------:|:-----------------:|
|    1     |   393   | Backbone  |  220  |   10.24.80.0    |   255.255.255.0   |
|    1     |   394   |  B1-DMZ   |  110  |   10.24.81.0    |  255.255.255.128  |
|    1     |   395   |  B1-WIFI  |   95  |   10.24.81.128  |  255.255.255.128  | 
|    1     |   396   |  B1-VOIP  |   70  |   10.24.82.0    |  255.255.255.128  |
|    1     |   397   | B1-OUT-F0 |   40  |   10.24.82.128  |  255.255.255.192  |
|    1     |   398   | B1-OUT-F1 |   45  |   10.24.82.192  |  255.255.255.192  |
|    2     |   399   |  B2-WIFI  |  200  |   10.24.84.0    |   255.255.255.0   |
|    2     |   400   | B2-OUT-F1 |  110  |   10.24.85.0    |  255.255.255.128  | 
|    2     |   401   |  B2-VOIP  |  120  |   10.24.85.128  |  255.255.255.128  |
|    2     |   402   | B2-OUT-F0 |  100  |   10.24.86.0    |  255.255.255.128  |
|    2     |   403   |  B2-DMZ   |   60  |   10.24.86.128  |  255.255.255.192  |
|    3     |   404   |  B3-WIFI  |  220  |   10.24.88.0    |   255.255.255.0   |
|    3     |   405   |  B3-VOIP  |  170  |   10.24.89.0    |   255.255.255.0   |
|    3     |   406   | B3-OUT-F1 |  135  |   10.24.90.0    |   255.255.255.0   |
|    3     |   407   | B3-OUT-F0 |  115  |   10.24.91.0    |  255.255.255.128  |
|    3     |   408   |  B3-DMZ   |   50  |   10.24.91.128  |  255.255.255.192  |


#### 3.2.1 IPs for each router in Backbone VLAN ####

|   Routers  |      Ip      |     Mask      |
|:----------:|:------------:|:-------------:|
|  Backbone  |  10.24.80.1  | 255.255.255.0 |
| Building 1 |  10.24.80.2  | 255.255.255.0 |
| Building 2 |  10.24.80.3  | 255.255.255.0 |
| Building 3 |  10.24.80.4  | 255.255.255.0 |

#### 3.3. Device Models and Naming Convention ####
- **VTP domain name:** r2425dhg5


- **Access Point:**
  - **Model:** AccessPoint-PT
  - **Name:** AP*number*-B*nBuilding*-F*nFloor* (ex. AP1-B1-F1)

  
- **Laptop:**
  - **Model:** Laptop-PT
  - **Name:** Laptop*number*-B*nBuilding*-F*nFloor* (ex. Laptop1-B1-F1)
  

- **PC:**
  - **Model:** PC-PT
  - **Name:** PC-B*nBuilding*-F*nFloor* (ex. PC-B1-F1)
  

- **Router:**
  - **Model:** 2811
  - **Name:** Router-B*nBuilding* (ex. Router-B1)


- **Server:**
  - **Model:** Server-PT
  - **Name:** Server*number*-B*nBuilding*-F*nFloor* (ex. Server1-B1-F1)


- **Switch:**
  - **Model:** Switch-PT-Empty
  - **Name:** Switch-B*nBuilding*-F*nFloor*-*HCC* (ex. Switch-B1-F1-HCC) and
Switch-B*nBuilding*-*ICC/MCC* (ex. Switch-B1-F1-HCC)


- **VoIP Phone:**
  - **Model:** 7960
  - **Name:** VoIP*number*-B*nBuilding*-F*nFloor* (ex. Phone1-B1-F1)
  

### 4. IPv4 networks ###
#### 4.1. Backbone ####

    Backbone: 220 nodes


#### 4.2. Building 1 ####

    End user outlets on the ground floor: 40 nodes
    End user outlets on floor one: 45 nodes
    Wi-Fi network: 95 nodes
    DMZ (Servers, administration workstations, and network infrastructure devices): 110 nodes
    VoIP (IP-phones): 70 nodes

#### 4.3. Building 2 ####

    End user outlets on the ground floor: 100 nodes
    End user outlets on floor one: 110 nodes
    Wi-Fi network: 200 nodes
    DMZ (Servers, administration workstations, and network infrastructure devices): 60 nodes
    VoIP (IP-phones): 120 nodes

#### 4.4. Building 3 ####

    End user outlets on the ground floor: 115 nodes
    End user outlets on floor one: 135 nodes
    Wi-Fi network: 220 nodes
    DMZ (Servers, administration workstations, and network infrastructure devices): 50 nodes
    VoIP (IP-phones): 170 nodes

### 5. Technical decisions ###

Regarding the building connections in the backbone, changes were made from Sprint 1. In Sprint 1, the connections between buildings were a simple point-to-point configuration: Building 1 to Building 2, and Building 1 to Building 3. This created a single point of failure at Building 1. In Sprint 2, the team implemented a redundant loop topology, connecting Building 1 to Building 2, Building 2 to Building 3, and Building 3 back to Building 1, having Spanning Tree Protocol activated to prevent broadcast storms. This change significantly improves the reliability and availability of the backbone network.

Changes were made from Sprint 1 regarding Consolidation Points. In Building 1 there were 4 consolidation points (2 per floor) in Sprint 1 and there are none in this Sprint. In Building 2, there were no consolidation points and now there are two, one per each floor.