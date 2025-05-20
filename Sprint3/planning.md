# Project 1 - Sprint 3 planning #

### 1. Sprint Master: ###
**Duarte Machado (1240586).**

### 2. Backlog: ###

| Task  |                                                                                                                      Task description                                                                                                                      |          Assignee          |
|:-----:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:--------------------------:|
| T.3.1 |                                                  Update the building1.pkt layer three Packet Tracer simulation from the previous sprint, to include the described features in this sprint for building 1.                                                  |  Duarte Machado (1240586)  |
| T.3.2 | Update the building2.pkt layer three Packet Tracer simulation from the previous sprint, to include the described features in this sprint for building 2.Final integration of each member’s Packet Tracer simulation into a single simulation (campus.pkt). |   Luís Cruz (1241705)    |
| T.3.3 |                                                  Update the building3.pkt layer three Packet Tracer simulation from the previous sprint, to include the described features in this sprint for building 3.                                                  | Henrique Silva (1240588) |

### 3. Relevant Project Info ###


#### 3.2. OSPF dynamic routing ####

    Static routing will no longer be used, thus on every router, the existing static routing tables should be
    erased, the only exception is the default route established in the building 1 router.

    OSPF area ids to be used in each building must be settled on the planning meeting, each building is
    required to use a unique id.

    The team member in charge of building 1 must insert into the OSPF routing protocol the default route,
    pointing to the ISP router (default-information originate command).


#### 3.3. HTTP servers ####

    In addition to the already existing server, in each building, a new server must be added to the local DMZ 
    network, as the former, it will have a manually set IPv4 address. 

    On this server, the HTTP/HTTPS service is to be enabled, and a simple HTML page should be created, 
    the page should at least identify the building it belongs to.
    
#### 3.5. VoIP service ####

    For VoIP local testing, in each building there should be at least two connected IP phones (7960 model).
    Ports of switches connecting to Cisco IP phones 7960, must have the choice VLAN enabled (switchport
    voice vlan VLANID) and the access VLAN disabled (no switchport access vlan).


#### 3.7. NAT (Network Address Translation) ####
    HTTP and HTTPS requests received in the router’s backbone interface are redirected to the DNS server
    in the local DMZ. Both HTTP and HTTPS use TCP connections, assume the default service ports
    numbers are used, 80 and 443.

#### 3.8. Static Firewall (ACLs) ####

In higher-precedence-first order, traffic access policies to be enforced are:
* First 

      Block all spoofing, as far as possible. Internal spoofing from local networks, the DMZ may be
      excluded. External spoofing for traffic incoming from the backbone network.
* Second 

      All ICMP echo requests and echo replies are always allowed.

* Third
    
        All traffic to the DMZ is to be blocked, except for the DNS service and HTTP/HTTPS services
        to the corresponding servers. Every traffic incoming from the DMZ is allowed.
* Fourth 

      All traffic directed to the router itself (with a destination IPv4 node address belonging to the
      router) is to be blocked, except for the traffic required for the described features to work.
* Fifth
      
      Remaining traffic passing through the router should be allowed.


### 4. Technical Decisions ###

#### 1. OSPF Configuration

- **Backbone (between buildings):** Area ID `0` (predefined)
- **OSPF Area for Building 1:** Area ID `1`
- **OSPF Area for Building 2:** Area ID `2`
- **OSPF Area for Building 3:** Area ID `3`

---

#### 2. VoIP Numbering Plan

Each building uses a different prefix to allow call forwarding between buildings.

- **Prefix for Building 1:** `1XXX`
  - **Example Numbers:**
    - Phone 1: `1001`
    - Phone 2: `1002`

- **Prefix for Building 2:** `2XXX`
  - **Example Numbers:**
    - Phone 1: `2001`
    - Phone 2: `2002`
    
- **Prefix for Building 3:** `3XXX`
  - **Example Numbers:**
    - Phone 1: `3001`
    - Phone 2: `3002`
    
---

#### 3. DNS Domain Names

- **Root DNS Domain:** `rcomp-24-25-dh-g5`
- **Subdomains for Other Buildings:**
  - `building-2.rcomp-24-25-dh-g5`
  - `building-3.rcomp-24-25-dh-g5`
  - `building-4.rcomp-24-25-dh-g5`

---

#### 4. DNS Name Servers

All DNS servers must be named `ns` within their domain.  
Building 1 hosts the root DNS server for the team.

| Building     | DNS Domain                        | DNS Server Name                   | DNS Server IPv4 Address        |
|--------------|-----------------------------------|-----------------------------------|-------------------------------|
| Building 1   | rcomp-24-25-dh-g5                 | ns.rcomp-24-25-dh-g5              | `xxx.xxx.xxx.xxx` *(to define)* |
| Building 2   | building-2.rcomp-24-25-dh-g5      | ns.building-2.rcomp-24-25-dh-g5   | `xxx.xxx.xxx.xxx` *(to collect)* |
| Building 3   | building-3.rcomp-24-25-dh-g5      | ns.building-3.rcomp-24-25-dh-g5   | `xxx.xxx.xxx.xxx` *(to collect)* |
| Building 4   | building-4.rcomp-24-25-dh-g5      | ns.building-4.rcomp-24-25-dh-g5   | `xxx.xxx.xxx.xxx` *(to collect)* |
    