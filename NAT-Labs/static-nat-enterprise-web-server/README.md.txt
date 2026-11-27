
# Static NAT – Publishing an Internal Web Server

## Overview

This lab demonstrates the configuration and verification of Static Network Address Translation (Static NAT) using Cisco Packet Tracer.

The objective is to make an internal web server accessible to external clients through a public IP address while keeping its private IP address hidden from the external network.

The lab simulates a small enterprise network connected to an ISP, with an internal web server, an employee PC, and an external client.

## Network Topology

![Static NAT Network Topology](topology/static-nat-topology.png)

### Network Addressing

| Device | Interface | IP Address | Network |
|---|---|---|---|
| Web Server | Fa0 | 192.168.10.10/24 | Company LAN |
| Employee PC | Fa0 | 192.168.10.20/24 | Company LAN |
| Company Edge Router | G0/1 | 192.168.10.1/24 | Company LAN |
| Company Edge Router | G0/0 | 200.0.113.2/30 | ISP Link |
| ISP Router | G0/0 | 200.0.113.1/30 | ISP Link |
| ISP Router | G0/1 | 192.51.100.1/24 | External Network |
| External Client | Fa0 | 192.51.100.10/24 | External Network |

### Static NAT Mapping

| Inside Local | Inside Global |
|---|---|
| 192.168.10.10 | 203.0.113.10 |

The internal web server uses the private address 192.168.10.10, while external clients access it through the public NAT address 203.0.113.10.

## Objectives

- Configure Static NAT on the company edge router.
- Identify and configure NAT inside and outside interfaces.
- Configure a default route toward the ISP.
- Configure an ISP static host route toward the public NAT IP.
- Enable external access to an internal web server.
- Verify NAT translations and end-to-end connectivity.
- Understand packet forwarding and address translation in both directions.


## Configuration

The lab uses Static NAT to map the internal web server's private IP address to a public IP address.

The configuration includes:

- NAT inside/outside interface identification.
- One-to-one Static NAT mapping.
- Default routing toward the ISP.
- ISP static host route toward the public NAT address.

For the complete configurations, see:

- [Company Edge Router](configurations/edge-router.txt)
- [ISP Router](configurations/isp-router.txt)

### 1. Verify Static NAT Configuration

```cisco
show running-config
```

![Static NAT Configuration](screenshots/static-nat-configuration.png)

### 2. Verify NAT Translations

```cisco
show ip nat translations
```

Expected mapping:

- Inside local: 192.168.10.10
- Inside global: 203.0.113.10

![NAT Translation Table](screenshots/nat-translations.png)

### 3. Verify ISP Routing

```cisco
show ip route 203.0.113.10
```

The ISP routing table should contain a static route pointing to 200.0.113.2.

![ISP Routing Table](screenshots/isp-routing-table.png)

### 4. Test External Access

From the external client, access the internal web server using its public NAT address:

```text
http://203.0.113.10
```

The web server should be accessible without exposing its private IP address to the external client.

![External Client Access](screenshots/external-client-access.png)

### 5. Test Connectivity

Verify connectivity between the internal network and the external client using ICMP.

Both directions should work successfully.

## Packet Flow Explanation

### External-to-Internal Traffic

1. The external client sends a packet to 203.0.113.10.
2. The packet reaches the ISP router.
3. The ISP checks its routing table and forwards the packet to the company edge router.
4. The edge router translates the destination IP from 203.0.113.10 to 192.168.10.10.
5. The packet is forwarded to the internal web server.

### Internal-to-External Traffic

1. The web server sends a response to the external client.
2. The response reaches the company edge router.
3. The edge router translates the source IP from 192.168.10.10 to 203.0.113.10.
4. The packet is forwarded through the ISP to the external client.

## Key Concepts Learned

- Static Network Address Translation (Static NAT).
- Inside Local and Inside Global addresses.
- NAT inside and outside interface configuration.
- Default routing and static host routes.
- Public and private IP addressing.
- Bidirectional communication through Static NAT.
- The relationship between NAT and routing.
- Troubleshooting connectivity between enterprise and external networks.

## Lab Files

- [Download Packet Tracer Project](Static-NAT-Lab.pkt)
- [Company Edge Router Configuration](configurations/edge-router.txt)
- [ISP Router Configuration](configurations/isp-router.txt)

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

