# CCNA Lab: Router-on-a-Stick to Layer 3 Switch

A Cisco Packet Tracer lab built in two phases on the same network. First, **R1 routes between VLANs** (ROAS). Then **routing moves to the Layer 3 switch** (SVIs). OSPF extensions follow at the end.

| Phase | Stages | Who owns the VLAN gateways |
|---|---|---|
| 1. Router-on-a-stick | 1 DHCP, ACL, Port security, EtherChannel | R1 (subinterfaces) |
| 2. Layer 3 switch | SVI migration | MLS1 (SVIs) |
| 3. OSPF extension | Multi-area OSPF or default route | MLS1 / R1 |

## Setup


| Network | Subnet | Gateway |
|---|---|---|
| VLAN 10 (Sales) | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 (IT) | 192.168.20.0/24 | 192.168.20.1 |
| R1-R2 link | 10.0.0.0/30 | R1 .1, R2 .2 |
| R1-MLS1 link (Phase 2) | 10.0.1.0/30 | R1 .1, MLS1 .2 |
| Remote LAN | 192.168.30.0/24 | R2 .1 |
| R2-R3 link | 10.0.2.0/30 | R2 .1, R3 .2 |



# Phase 1: Router-on-a-Stick(ROAS)

R1 holds the gateways on subinterfaces. SW1 (3560) is a Layer 2 switch with a trunk to R1.


![DHCP pools on R1](./images/roas.png)

* Separated users into VLANs, route between them, and share routes dynamically between routers.
* Let PCs in each VLAN receive addresses automatically using DHCP
* Block Sales users (PC1) from reaching the remote LAN (PC3) while allowing all other traffic.
* Replace ROAS with a Layer 3 switch that routes between VLANs using virtual interfaces.



# Phase 2: Layer 3 Switch (SVIs)

SW1 becomes **MLS1**. R1's subinterfaces and ACL are removed, the switch takes over the gateways, and a routed link connects the two. 

``` Never run subinterface gateways on Router and SVI gateways on the switch for the same VLAN at the same time.```

## What changed

| Changes | Phase 1 (ROAS) | Phase 2 (Layer 3 switch) |
|---|---|---|
| Gateway for VLANs 10/20 | R1 subinterfaces | MLS1 SVIs |
| Link SW1 to R1 | Trunk | Routed port, 10.0.1.0/30 |
| DHCP pools | R1 | R1 (unchanged) |
| DHCP delivery | Direct | Relay from each SVI |
| ACL | R1 subinterface | MLS1 VLAN 10 SVI |
| OSPF on switch | None | Yes |
| Inter-VLAN traffic | Goes to R1 and back | Stays on the switch |


![Connectivity after migration](./images/L3-SW.png)

---

# Phase 3: OSPF Extension and ISP(Simulation)

![Topology with R3](./images/ospf%20_extended.png)

* Multi-area OSPF
    * R3 added in area 1 connected to R2 G0/2 via G0/0.
    * PC4 also added and set as Remote LAN via G0/1
    * OSPF area 1 introduced to R2
    * Setup OSPF area 1 in R3 and make the interface connected to PC4 as passive

* Default route with default-information originate
    * Add an ISP router connected to R1 Gi0/2
    * Make a loopback
    * Static default on R1

 

## Skills Learned

> VLANs and trunking · router-on-a-stick · SVIs · DHCP relay · ACLs · port security · EtherChannel · OSPF · troubleshooting

---
