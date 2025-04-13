# Project 1 - Sprint 2 - Building 3 #

### 1. IPv4 addresses ###
#### 1.1 Building 3 ####

    End user outlets on the ground floor: 115 nodes
    End user outlets on floor one: 135 nodes
    Wi-Fi network: 220 nodes
    DMZ (Servers, administration workstations, and network infrastructure devices): 50 nodes
    VoIP (IP-phones): 170 nodes


| Building |    Subnet    |     Mask      | Ip in Backbone VLAN |
|:--------:|:------------:|:-------------:|:-------------------:|
|    3     |  10.24.88.0  | 255.255.252.0 |     10.24.80.4      |

### 2. VLANs ###

| Vlan Id  |   Name    | Nodes |       Ip       |      Mask       |
|:--------:|:---------:|:-----:|:--------------:|:---------------:|
|   404    |  B3-WIFI  |  220  |   10.24.88.0   |  255.255.255.0  |
|   405    |  B3-VOIP  |  170  |   10.24.89.0   |  255.255.255.0  | 
|   406    | B3-OUT-F1 |  135  |   10.24.90.0   |  255.255.255.0  |
|   407    | B3-OUT-F0 |  115  |   10.24.91.0   | 255.255.255.128 |
|   408    |   B3-DMZ  |   50  |  10.24.91.128  | 255.255.255.192 |

### 3. Building 3 simulation ###

![building3.png](./building3.png)