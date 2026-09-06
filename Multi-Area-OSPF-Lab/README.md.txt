# Multi-Area OSPF Lab

## Overview

A multi-area OSPF lab built in **GNS3** with 10 routers and a simulated ISP/Internet router.

The lab focuses on OSPF area types, virtual links, route propagation, and NAT-based Internet connectivity.

## Technologies

* OSPF Multi-Area
* Normal Area
* Totally Stubby Area
* NSSA
* OSPF Virtual Link
* NAT/PAT
* Default Routing
* OSPF Verification & Troubleshooting

## Topology

![Topology](topology.png)

## Key Configuration

* Multiple OSPF areas with different area types
* Virtual link used to provide logical connectivity to Area 0
* NSSA used to allow external route injection
* R1 configured as the NAT gateway toward the simulated ISP
* Internal networks advertised through OSPF

## Verification

Main commands used:

```text
show ip ospf neighbor
show ip ospf database
show ip ospf interface brief
show ip route
show ip route ospf
show ip ospf virtual-links
show ip nat translations
show ip nat statistics
```

## Files

* `lab` — GNS3 portable project
* `topology.png` — Network topology
* `configs/` — Router configurations
