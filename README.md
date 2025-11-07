# ISP Router + IGW Router Lab

## Overview

This lab demonstrates **route redistribution** and **default route propagation** between RIP, OSPF, and EIGRP networks through an ISP router connected to an IGW (Internet Gateway) router.  

Topology:

```
 [Org1-RIP]    [Org2-OSPF]    [Org3-EIGRP]
       \           |              /
        \          |             /
         \         |            /
          \        |           /
            ----[ ISP Router ]----
                     |
                     |  (Default Route)
                     |
                 [ IGW Router ]
                     |
                 Internet 🌍
```

## Objectives

1. Configure RIP, OSPF, and EIGRP on ISP router.
2. Redistribute routes between all three routing protocols.
3. Configure default route from ISP router to IGW router.
4. Verify route propagation and Internet connectivity.

## Router Configurations

### ISP Router
ip route 0.0.0.0 0.0.0.0 192.168.100.2

router rip
 version 2
 redistribute ospf 1
 redistribute eigrp 100
 default-metric 2
exit

router ospf 1
 network 20.0.0.0 0.0.0.255 area 0
 redistribute rip subnets
 redistribute eigrp 100 subnets
exit

router eigrp 100
 default-metric 10000 100 255 1 1500
 redistribute rip
 redistribute ospf 1
exit

router ospf 1
 default-information originate
router eigrp 100
 redistribute static
router rip
 redistribute static

### IGW Router
ip route 10.0.0.0 255.0.0.0 192.168.100.1
ip route 20.0.0.0 255.255.255.0 192.168.100.1
ip route 30.0.0.0 255.255.255.0 192.168.100.1

## Verification Commands

### On ISP Router
show ip route
show ip route rip
show ip route ospf
show ip route eigrp
ping 8.8.8.8

### On IGW Router
show ip route
ping 10.0.0.1

## Notes
- Redistribution without route filtering can cause routing loops.
- Use route-maps or tagging in production.
- Default route propagation ensures all customer networks know how to reach the Internet.

## File Structure (for ZIP)

ISP-IGW-Lab/
├── README.md
├── ISP-Router-config.txt
├── IGW-Router-config.txt
└── ISP-IGW-Lab.pkt
