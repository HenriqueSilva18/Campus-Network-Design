# Project 1 - Sprint 2 - Building 1 #

### 1. IPv4 addresses ###
#### 1.1. Backbone ####
    Backbone: 220 nodes

#### 1.2. Building 1 ####
    End user outlets on the ground floor: 40 nodes
    End user outlets on floor one: 45 nodes
    Wi-Fi network: 95 nodes
    DMZ (Servers, administration workstations, and network infrastructure devices): 110 nodes
    VoIP (IP-phones): 70 nodes


### 2. VLANs ###

| Building | Vlan Id |   Name    | Nodes |       Ip        |       Mask        |
|:--------:|:-------:|:---------:|:-----:|:---------------:|:-----------------:|
|    1     |   393   | Backbone  |  220  |   10.24.80.0    |   255.255.255.0   |
|    1     |   394   |  B1-DMZ   |  110  |   10.24.81.0    |  255.255.255.128  |
|    1     |   395   |  B1-WIFI  |   95  |   10.24.81.128  |  255.255.255.128  | 
|    1     |   396   |  B1-VOIP  |   70  |   10.24.82.0    |  255.255.255.128  |
|    1     |   397   | B1-OUT-F0 |   40  |   10.24.82.128  |  255.255.255.192  |
|    1     |   398   | B1-OUT-F1 |   45  |   10.24.82.192  |  255.255.255.192  |


### 3. Building 1 simulation ###

![building1.png](./building1.png)