# Project 1 - Sprint 2 - Building 2 #

### 1. IPv4 addresses ###
#### 1.1 Building 2 ####

    End user outlets on the ground floor: 100 nodes
    End user outlets on floor one: 110 nodes
    Wi-Fi network: 200 nodes
    DMZ (Servers, administration workstations, and network infrastructure devices): 60 nodes
    VoIP (IP-phones): 120 nodes


### 2. VLANs ###

| Building |    Subnet    |     Mask      |
|:--------:|:------------:|:-------------:|
|    2     |  10.24.84.0  | 255.255.252.0 |

| Vlan Id  |   Name    | Nodes |         Ip          |      Mask       |
|:--------:|:---------:|:-----:|:-------------------:|:---------------:|
|   399    |  B2-WIFI  |  200  |   10.24.84.0 / 24   |  255.255.255.0  |
|   400    | B2-OUT-F1 |  110  |   10.24.85.0 / 25   | 255.255.255.128 | 
|   401    |  B2-VOIP  |  120  | 10.24.85.128 / 25   | 255.255.255.128 |
|   402    | B2-OUT-F0 |  100  |   10.24.86.0 / 25   | 255.255.255.128 |
|   403    |  B2-DMZ   |   60  | 10.24.86.128 / 26   | 255.255.255.192 |


### 3. Building 2 simulation ###

![buildinng2.png](./building2.png)