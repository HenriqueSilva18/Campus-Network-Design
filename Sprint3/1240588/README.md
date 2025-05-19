# Building 3 - Configuration
___
# 1 - OSPF dynamic routing
___
```
router ospf 1
 router-id 10.24.80.4
 network 10.24.80.0 0.0.0.255 area 0
 network 10.24.88.0 0.0.3.255 area 3
```
# 2 - HTTP servers
___
**IP Address**: 10.24.91.131/26

![Server Homepage](homepage_server.png)

# 3 - DHCPv4 service
___
## Excluded addresses
```
# Default gateways for each VLAN
ip dhcp excluded-address 10.24.88.1
ip dhcp excluded-address 10.24.89.1
ip dhcp excluded-address 10.24.90.1
ip dhcp excluded-address 10.24.91.1
ip dhcp excluded-address 10.24.91.129

# DMZ (including its default gateway)
ip dhcp excluded-address 10.24.91.129 10.24.91.190
```
## DHCP Pools

```
# WiFi
ip dhcp pool wifi
    network 10.24.88.0 255.255.255.0
    default-router 10.24.88.1
    dns-server 10.24.91.130
    domain-name building-3.rcomp-24-25-dh-g5


# VoIP
ip dhcp pool VoIP
    network 10.24.89.0 255.255.255.0
    default-router 10.24.89.1
    dns-server 10.24.91.130
    domain-name building-3.rcomp-24-25-dh-g5
    option 150 ip 10.24.89.1 # IP address of the TFTP server

# Floor 1
ip dhcp pool f1
    network 10.24.90.0 255.255.255.0
    default-router 10.24.90.1
    dns-server 10.24.91.130
    domain-name building-3.rcomp-24-25-dh-g5

# Floor 0
ip dhcp pool f0
    network 10.24.91.0 255.255.255.128
    default-router 10.24.91.1
    dns-server 10.24.91.130
    domain-name building-3.rcomp-24-25-dh-g5
```

# 4 - VoIP service
___
```
telephony-service
 max-ephones 35
 max-dn 35
 ip source-address 10.24.89.1 port 2000
 auto assign 1 to 35

ephone-dn 1
 number 3000

ephone-dn 2
 number 3001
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
    ip nat outside
    
# Building 3 interfaces
interface FastEthernet1/0.404
    ip nat inside
    
interface FastEthernet1/0.405
    ip nat inside

interface FastEthernet1/0.406
    ip nat inside
    
interface FastEthernet1/0.407
    ip nat inside
    
interface FastEthernet1/0.408
    ip nat inside 
```

## Redirection
```
# Redirect HTTP/HTTPS requests to our internal HTTPS server
ip nat inside source static tcp 10.24.91.131 80 10.24.80.4 80
ip nat inside source static tcp 10.24.91.131 443 10.24.80.4 443

# Redirect DNS requests to our internal DNS server
ip nat inside source static tcp 10.24.91.130 53 10.24.80.4 53
ip nat inside source static udp 10.24.91.130 53 10.24.80.4 53
```

# 7 - Static Firewall (ACLs)
___
Building 3 Router
___
## Sub-interfaces for VLANs (inwards facing)
```
! 1. Bloquear spoofing interno (exceto DMZ)
access-list 100 deny ip 10.24.88.0 0.0.3.255 10.24.88.0 0.0.3.255

! 2. Permitir ICMP (ping)
access-list 100 permit icmp any any echo
access-list 100 permit icmp any any echo-reply

! 3. Permitir DNS, HTTP e HTTPS para a DMZ (servidor DNS: 10.24.91.130)
access-list 100 permit tcp any host 10.24.91.130 eq 80
access-list 100 permit tcp any host 10.24.91.130 eq 443
access-list 100 permit udp any host 10.24.91.130 eq 53
access-list 100 permit tcp any host 10.24.91.130 eq 53

! 4. Permitir serviços para o router: DHCP, TFTP, OSPF, NAT

! DHCP (descoberta DHCP → 0.0.0.0 → 255.255.255.255)
access-list 100 permit udp any eq 68 any eq 67

! TFTP (para IP phones, assumindo que o TFTP está na router ou na VOIP VLAN)
access-list 100 permit udp any host 10.24.89.1 eq 69

! OSPF
access-list 100 permit ospf any any

! NAT redirecionado para HTTP/HTTPS do segundo servidor (10.24.91.131)
access-list 100 permit tcp any host 10.24.91.131 eq 80
access-list 100 permit tcp any host 10.24.91.131 eq 443

! 5. Permitir todo o resto
access-list 100 permit ip any any

```

## Sub-interfaces for Backbone VLAN (outwards facing)
```
interface FastEthernet1/0.393
    ip access-group 100 in

```