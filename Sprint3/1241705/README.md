# Building 2 - Configuration
___
# 1 - OSPF dynamic routing
___
```
router ospf 1
 router-id 10.24.80.3
 log-adjacency-changes
 network 10.24.84.0 0.0.0.255 area 2
 network 10.24.85.0 0.0.0.127 area 2
 network 10.24.85.128 0.0.0.127 area 2
 network 10.24.86.0 0.0.0.127 area 2
 network 10.24.86.128 0.0.0.63 area 2
 network 10.24.84.0 0.0.3.255 area 2
 network 10.24.80.3 0.0.0.0 area 0
 network 10.24.80.0 0.0.0.255 area 0
```
# 2 - HTTP servers
___
**IP Address**: 10.24.86.131/26

![Server Homepage](homepage_server.png)

# 3 - DHCPv4 service
___
## Excluded addresses
```
# Default gateways for each VLAN
ip dhcp excluded-address 10.24.84.1
ip dhcp excluded-address 10.24.85.1
ip dhcp excluded-address 10.24.85.129
ip dhcp excluded-address 10.24.86.1
ip dhcp excluded-address 10.24.86.129

```
## DHCP Pools

```
# WiFi
ip dhcp pool B2-WIFI
 network 10.24.84.0 255.255.255.0
 default-router 10.24.84.1
 dns-server 10.24.86.130
 domain-name building-2.rcomp-24-25-dh-g5

# Floor 1
ip dhcp pool B2-OUT-F1
 network 10.24.85.0 255.255.255.128
 default-router 10.24.85.1
 dns-server 10.24.86.130
 domain-name building-2.rcomp-24-25-dh-g5

# VoIP
ip dhcp pool B2-VOIP
 network 10.24.85.128 255.255.255.128
 default-router 10.24.85.129
 option 150 ip 10.24.85.129
 dns-server 10.24.86.130
 domain-name building-2.rcomp-24-25-dh-g5

# Floor 0
ip dhcp pool B2-OUT-F0
 network 10.24.86.0 255.255.255.128
 default-router 10.24.86.1
 dns-server 10.24.86.130
 domain-name building-2.rcomp-24-25-dh-g5
```

# 4 - VoIP service
___
```
telephony-service
 max-ephones 5
 max-dn 5
 ip source-address 10.24.85.129 port 2000
 auto assign 1 to 5

ephone-dn 2
 number 2002

ephone-dn 1
 number 2001

ephone 1
 device-security-mode none
 mac-address 00E0.8FBB.298A
 type 7960
 button 1:1

ephone 2
 device-security-mode none
 mac-address 0000.0C37.2451
 type 7960
 button 1:2
```
# 5 - DNS 
___
**DNS Domain Name**: rcomp-24-25-dh-g5

DNS records:

![DNS Config](dnsconfig.png)

# 6 - NAT
___
## Interface configuration
```
# Backbone interface
interface FastEthernet1/0.393
 encapsulation dot1Q 393
 ip address 10.24.80.3 255.255.255.0
 ip nat outside
    
# Building 3 interfaces
interface FastEthernet1/0.399
 encapsulation dot1Q 399
 ip address 10.24.84.1 255.255.255.0
 ip nat inside

interface FastEthernet1/0.400
 encapsulation dot1Q 400
 ip address 10.24.85.1 255.255.255.128
 ip nat inside

interface FastEthernet1/0.401
 encapsulation dot1Q 401
 ip address 10.24.85.129 255.255.255.128
 ip nat inside

interface FastEthernet1/0.402
 encapsulation dot1Q 402
 ip address 10.24.86.1 255.255.255.128
 ip nat inside

interface FastEthernet1/0.403
 encapsulation dot1Q 403
 ip address 10.24.86.129 255.255.255.192
 ip nat inside
```

## Redirection
```
# Redirect HTTP/HTTPS requests to our internal HTTPS server
ip nat inside source static tcp 10.24.86.130 80 10.24.80.3 80 
ip nat inside source static tcp 10.24.86.130 443 10.24.80.3 443 

# Redirect DNS requests to our internal DNS server
ip nat inside source static tcp 10.24.86.130 53 10.24.80.3 53
ip nat inside source static udp 10.24.86.130 53 10.24.80.3 53
```

# 7 - Static Firewall (ACLs)
___
Building 2 Router
___
## Sub-interfaces for VLANs (inwards facing)
```
! 1. Block internal spoofing (except DMZ)
access-list 100 deny ip 10.24.84.0 0.0.3.255 10.24.84.0 0.0.3.255

! 2. Allow ICMP (ping)
access-list 100 permit icmp any any echo
access-list 100 permit icmp any any echo-reply

! 3. Allow DNS, HTTP, and HTTPS to the DMZ (DNS server: 10.24.86.130)
access-list 100 permit tcp any host 10.24.86.130 eq 80
access-list 100 permit tcp any host 10.24.86.130 eq 443
access-list 100 permit udp any host 10.24.86.130 eq 53
access-list 100 permit tcp any host 10.24.86.130 eq 53       

! 4. Allow essential services to the router

! DHCP
access-list 100 permit udp any eq 68 any eq 67

! TFTP (VoIP phones)
access-list 100 permit udp any host 10.24.86.130 eq 69

! OSPF
access-list 100 permit ospf any any

! Redirected NAT (external IP is the router: 10.24.80.3)
access-list 100 permit tcp any host 10.24.80.3 eq 80
access-list 100 permit tcp any host 10.24.80.3 eq 443

! NAT redirected to HTTP/HTTPS of the 2nd server (10.24.86.131)
access-list 100 permit tcp any host 10.24.86.131 eq 80
access-list 100 permit tcp any host 10.24.86.131 eq 443

! 5. Allow all other traffic (default)
access-list 100 permit ip any any

```

## Sub-interfaces for Backbone VLAN (outwards facing)
```
interface FastEthernet1/0.393
    ip access-group 100 in

```