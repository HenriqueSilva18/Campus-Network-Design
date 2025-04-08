# Project 1 - Sprint 2 planning #

### 1. Scrum Master: ###
**Duarte Machado (1240586).**

### 2. Backlog: ###

| Task  |                                                                                             Task description                                                                                             |          Assignee          |
|:-----:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:--------------------------:|
| T.2.1 | Development of a layer two and layer three Packet Tracer simulation for building 1 , encompassing the campus backbone.  Integration of every member’s Packet Tracer simulation into a single simulation. |  Duarte Machado (1240586)  |
| T.2.2 |                                          Development of a layer two and layer three Packet Tracer simulation for building 2, encompassing the campus backbone.                                           |   Luís Cruz (1241705)    |
| T.2.3 |                                          Development of a layer two and layer three Packet Tracer simulation for building 3, encompassing the campus backbone.                                           | Henrique Silva (1240588) |

### 3. Technical decisions ###
#### 3.1. Packet Tracer Version ####

tbd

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
|    1     |              |               |
|    2     |              |               |
|    3     |              |               |


| Building | Vlan Id |   Name    | Nodes |         Ip          |      Mask       |
|:--------:|:-------:|:---------:|:-----:|:-------------------:|:---------------:|
|    1     |   393   | Backbone  |  220  |                     |                 |
|    1     |   394   |  B1-DMZ   |  110  |                     |                 |
|    1     |   395   |  B1-WIFI  |  95   |                     |                 | 
|    1     |   396   |  B1-VOIP  |  70   |                     |                 |
|    1     |   397   | B1-OUT-F0 |  40   |                     |                 |
|    1     |   398   | B1-OUT-F1 |  45   |                     |                 |
|    2     |   399   |  B2-WIFI  |  200  |                     |                 |
|    2     |   400   | B2-OUT-F1 |  110  |                     |                 | 
|    2     |   401   |  B2-VOIP  |  120  |                     |                 |
|    2     |   402   | B2-OUT-F0 |  100  |                     |                 |
|    2     |   403   |  B2-DMZ   |  60   |                     |                 |
|    3     |   404   |  B3-WIFI  |  220  |                     |                 |
|    3     |   405   |  B3-VOIP  |  170  |                     |                 |
|    3     |   406   | B3-OUT-F1 |  135  |                     |                 |
|    3     |   407   | B3-OUT-F0 |  115  |                     |                 |
|    3     |   408   |  B3-DMZ   |  50   |                     |                 |

#### 3.3. Naming Convention ####
- **VTP domain name:** r2425dhg5


- **Access Point:**
  - **Model:** 
  - **Name:** 

  
- **Laptop:**
  - **Model:** 
  - **Name:** 
  

- **PC:**
  - **Model:** 
  - **Name:** 
  

- **Router:**
  - **Model:** 
  - **Name:** 


- **Server:**
  - **Model:** 
  - **Name:** 


- **Switch:**
  - **Model:** 
  - **Name:** 


- **VoIP Phone:**
  - **Model:** 
  - **Name:** 
  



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
